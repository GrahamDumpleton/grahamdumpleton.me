---
title: "Muru: letting the kernel choose"
description: "How Linux decides which gunicorn or uvicorn worker gets the next connection, why the last one to start can end up with half of them, and what to do about it."
date: 2027-01-19
tags: ["python", "muru", "wsgi", "asgi"]
draft: true
---

If you start gunicorn with four workers, you have four processes which are all accepting connections on the one port. Something has to decide which of them gets the next one. There is no code in gunicorn which does that, and there is none in uvicorn either. They leave it up to the Linux kernel.

In [the last post](/posts/2027/01/muru-two-slow-requests-in-a-hundred/) that worked out quite well for requests which use the CPU, and very badly for requests which spend their time waiting. I wanted to understand how the same mechanism could do both.

## One socket which everyone shares

When gunicorn starts, the parent process opens a listening socket and then forks the workers, so they all end up with the same socket. The kernel completes each new connection and puts it in a queue belonging to that socket. Each worker watches the socket, and when it is told that something has arrived, it tries to take it. Stripped down, the code in each worker is something like this:

```python
selector = selectors.DefaultSelector()
selector.register(listener, selectors.EVENT_READ)

while True:
    selector.select()

    try:
        connection, address = listener.accept()
    except BlockingIOError:
        continue

    handle(connection)
```

The reason for the `except` is that when a connection arrives, the kernel tells every worker that is waiting in `select()`. They all wake up and call `accept()`, one of them gets the connection, and the rest find there is nothing there and go back to sleep.

So the kernel isn't really choosing at all. It is a race, and whoever gets to `accept()` first wins.

## Who wins the race

To see who that is without a web server getting in the way, I wrote a small script which does what the code above does. It has four processes on one socket. In one test each request runs 2 milliseconds of Python code, on the same thread that accepts connections. In the other, each request is passed to one of four threads, where it sleeps for 20 milliseconds. In both cases I sent it half of what it could handle. I also started the processes a fraction of a second apart, so that I knew what order they started in.

| Share of the requests | 1st to start | 2nd | 3rd | 4th | 9 out of 10 within (p90) |
| --- | --- | --- | --- | --- | --- |
| Using the CPU | 21% | 24% | 26% | 29% | 3.4 ms |
| Waiting | 3% | 12% | 33% | 52% | 176 ms |

When the requests wait, the last process to start gets half of all the requests, and the first one gets almost nothing. A request should take 20 milliseconds, but because so many are being sent to the one process, they are queueing up behind its four threads while the threads in the other processes sit there idle.

That isn't something peculiar to my script. These are the real servers, also with requests that sleep for 20 milliseconds, and with the workers in order of their process ID.

| Share of the requests | 1st to start | 2nd | 3rd | 4th |
| --- | --- | --- | --- | --- |
| gunicorn | 5% | 14% | 28% | 52% |
| uvicorn | 12% | 20% | 28% | 40% |

I restarted each of them three times, and it came out much the same every time.

The reason for the order is in the kernel source code. It keeps a list of who is watching the socket, and a process which starts watching is added to the front of the list. When a connection arrives, it goes through the list from the front waking everyone up. They are all woken, but the last one to join gets a head start on the others, and it gets that same head start every time.

## Being busy is what makes it work

The head start is there when requests use the CPU as well. You can see it in the first table, where the shares go up slightly from left to right. It just doesn't matter as much.

The difference is that a process which is running your code can't be in the race. It is off doing something else, and won't be back to call `accept()` until it is finished. That means the only processes which are trying to get the connection are the ones with nothing to do, and it doesn't make much difference which of those wins.

If you remember the supermarket and the bank from the last post, this is the bank. The connections wait in one queue, and the next teller who is free takes the one at the front. No one designed it to be that way. It works because being busy happens to stop a worker from asking for more.

With uvicorn, that is pretty much how it is, since everything runs on the one event loop. With gunicorn the connections are accepted by one thread and your code runs in others, but they all need the GIL, so a worker which is busy running Python code is slower at getting to `accept()`.

When a request is waiting on a database, none of that applies. The thread that is waiting has let go of the GIL, or the event loop has moved on, and the worker is right back in the race for the next connection. It could have a hundred requests waiting and it would be as quick to ask for another as a worker which has none. The kernel has no idea there is any difference between them, because nothing has told it.

## Giving each worker its own socket

There is another way of doing it. Since version 3.9 in 2013, Linux has had [a socket option called `SO_REUSEPORT`](https://lwn.net/Articles/542629/), which allows each process to open its own listening socket on the same port. Each one gets its own queue. When a connection arrives, the kernel picks a queue from the addresses and port numbers of the connection, which in practice spreads them evenly.

This is what Granian does. In gunicorn you can turn it on with the `--reuse-port` option, although [the documentation](https://gunicorn.org/reference/settings/) only says that it sets the flag, and not what will happen when you do. With uvicorn there isn't an option for it, but it can be done with a short script that starts each of the processes itself.

I ran the tests from the last post again with gunicorn set up this way. As a reminder, in these most of the requests are quick, 2 in every 100 are slow, and the figures are for the quick ones.

| gunicorn, 9 out of 10 quick requests within (p90) | One socket | A socket each |
| --- | --- | --- |
| Using the CPU, half load | 2.7 ms | 27 ms |
| Using the CPU, three quarters load | 13 ms | 62 ms |
| Waiting, half load | 75 ms | 48 ms |
| Waiting, three quarters load | 1,268 ms | 188 ms |

For requests which wait it is a big improvement. No worker is getting half of the requests any more. For requests which use the CPU though, it is ten times worse at half load.

What has happened is that we are back at the supermarket. The kernel puts your connection in a queue without knowing whether that worker is busy, and once it is there, no other worker can take it. At half load, about 40% of the quick requests waited more than a millisecond while there was another worker with nothing to do. With one socket it was 9%.

It is the same with uvicorn.

| uvicorn, 9 out of 10 within (p90) | One socket | A socket each |
| --- | --- | --- |
| Using the CPU, half load | 1.5 ms | 32 ms |
| Using the CPU, three quarters load | 13 ms | 78 ms |
| Blocking in a thread, three quarters load | 93 ms | 25 ms |

The last row is a different test, where every request blocks for 20 milliseconds in a pool of eight threads. That is what happens if you use FastAPI and write your handler with `def` rather than `async def`. If your handlers are properly async and mostly wait, it doesn't matter a lot which worker they end up in, so I didn't test that one again.

So neither of them is the right answer. Sharing a socket is good when requests use the CPU and bad when they wait, and having a socket each is the reverse. Most applications do some of both.

## Only ask when you are free

What you really want is for a worker to only be in the race when it is able to do something with what it wins.

This is what the `--worker-connections` setting for gunicorn did in the last post. When a worker has as many connections as you allow, it stops watching the socket until it has finished with one. With one shared socket and a limit of 5, the 1,268 milliseconds came down to 54, and the requests which use the CPU were no worse for it. It is better than a socket each, and don't be tempted to use the two together. When I tried that it was 130 milliseconds, as a connection which is in the queue for a full worker has to stay there.

With uvicorn there isn't an equivalent. It has `--limit-concurrency`, but when a worker reaches that limit it answers with a 503 error, rather than leaving the connection for one of the other workers.

The funny thing is that the daemon mode of mod_wsgi, which is older than either gunicorn or uvicorn, doesn't have the problem. It has a lock which is shared between all of the processes, and you have to be holding it to accept a connection. In each process, only one thread at a time will try to get the lock. When that thread has accepted a connection, it lets go of the lock, passes the job of listening on to another thread which is free, and then handles the request itself. If there are no free threads, no one from that process is trying to get the lock until one of them finishes. So a process which is full can't ask for more, no matter whether its threads are using the CPU or waiting on a database.

I added that to my script, so it could be compared with the others.

| Requests which wait, half load | Busiest process | 9 out of 10 within (p90) |
| --- | --- | --- |
| One thread accepts for the others | 52% | 176 ms |
| A socket for each process | 25% | 24 ms |
| The way mod_wsgi does it | 25% | 21 ms |

As a request has to take at least 20 milliseconds, you can't do much better than that.

You could make it simpler and have every free thread try to accept a connection, without the lock. For requests which wait, that turned out to be just as good. For requests which use the CPU it wasn't, with a p90 of 7 milliseconds rather than 4. By only having one thread from each process in line, a process which has just been given a request has to go to the back, behind all of the other processes, before it can get a second one. That is better than ending up with two requests in the one process fighting over the GIL.

There is one more part to it, which is that the thread that gets to listen next is always the one which finished most recently. The theory was that as it had only just been running, the memory for its stack was more likely to still be resident. That was a guess on my part, and I never tested it properly, so it may not help at all. It has no effect on which process gets a request, so it doesn't matter for any of this.

The catch is that a thread is tied up for as long as it has a connection, including when a browser is holding it open and not sending anything. That isn't a problem for mod_wsgi, because the Apache child processes are the ones dealing with the browsers. A server which talks to browsers directly needs something to look after all of the idle connections, and that is how you end up with a thread or event loop which is always free to accept more.

## Waking everyone up

Something else in all this which might bother you is waking up every process when only one of them can have the connection. In my script, for requests which wait, there were almost three wasted wake ups for every request. This is known as the thundering herd, and it is an old problem. It is [one of the reasons that Apache has an accept mutex](https://httpd.apache.org/docs/2.4/misc/perf-tuning.html), and the lock in mod_wsgi avoids it as well. If only one thread is waiting for a connection, there is only one to wake up.

Linux has a newer answer for programs written like the one above, a flag called `EPOLLEXCLUSIVE`, which asks it to avoid waking up everyone. I tried that too. The wasted wake ups went away, and one process got between 91% and 99% of the requests. With everyone being woken there was at least a race. Now the kernel wakes the first one in the list that is asleep, and when requests wait, that is nearly always the same one.

Cloudflare wrote about [one nginx worker taking most of the load](https://blog.cloudflare.com/the-sad-state-of-linux-socket-balancing/) back in 2017, and it covers a lot of the same ground. They also found that giving each worker its own socket evened things out, but made the slowest responses slower.

## What to do about it

If you use gunicorn with threads, leave `--reuse-port` off and set `--worker-connections` to about the number of threads. Read the part about keep-alive connections in the last post first though, as there is a cost to it. For uvicorn, if your handlers are async there is probably nothing you need to do. If they block in threads, then a socket for each process may help, but only if they don't use much CPU.

You can check whether you have this problem without running any benchmarks. Log the process ID with each request, and count how many each worker handled. If one has half of them and another has hardly any, you know why.

## Why Muru doesn't have this problem

I have been picking on the other servers for most of this post, so I should say how Muru avoids it. The workers in Muru don't compete with each other for connections. There is normally just the one edge process, and it accepts all of them. It then decides for itself which worker each request goes to, and it does that knowing how many requests every worker already has. A worker with a lot of requests waiting on a database looks completely different to one which is idle, where to the kernel they look the same. If all of the workers are full, the request stays in the edge until one of them isn't.

This is how that compares to gunicorn at three quarters load, for the main ways of setting it up.

| 9 out of 10 quick requests within (p90) | Using the CPU | Waiting |
| --- | --- | --- |
| gunicorn, one socket | 13 ms | 1,268 ms |
| gunicorn, a socket each | 62 ms | 188 ms |
| gunicorn, one socket and a limit of 5 | 15 ms | 54 ms |
| Muru, WSGI | 6.3 ms | 50 ms |

Muru has the best result in both columns, and that is without having to know what sort of requests your application gets, or that there is a setting you should have changed. With the limit set, gunicorn does get close for requests which wait, but for the ones which use the CPU it still takes more than twice as long.

In the post on [what a request costs](/posts/2027/01/muru-what-a-request-costs/) I had to admit that Muru uses more CPU for each request than uvicorn or Granian, and that about half of what it uses is the edge. This is what you are getting for it. The edge costs about 50 microseconds a request, which no one is ever going to notice. Being given to the wrong worker can cost a request tens of milliseconds, or with gunicorn's default settings, over a second. I will take that trade any day.

It isn't magic. The edge doesn't know ahead of time which requests are going to be slow, so when all of the workers have something to do, a quick one can still end up behind a slow one. It just happens a lot less often when something is actually making the decision.

## How this was measured

It is the same machine as in the previous posts, running version 7.0 of the Linux kernel. The figures from my script are from two or three runs of 4 seconds each, and the ones for the servers from three runs of 20 seconds, using the middle one. The exception is where uvicorn is blocking in threads, which is the average of two. The version of gunicorn was 27.0.1, using its threaded worker, and for uvicorn it was 0.56.0 with uvloop.

The order that processes get woken in is a detail of how Linux works at the moment. It isn't something which is documented or that you should rely on, and it will be different on other operating systems.

## What's next

uvicorn does well with a shared socket when requests use the CPU, because a worker that is busy can't ask for more. When Granian is run behind nginx in the way that is usually recommended, its workers share a socket as well. It should therefore do about as well as uvicorn. It doesn't come anywhere near it, and in the next post I will look at why.
