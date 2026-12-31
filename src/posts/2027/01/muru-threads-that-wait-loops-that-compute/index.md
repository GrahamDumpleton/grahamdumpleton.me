---
title: "Muru: threads that wait, loops that compute"
description: "WSGI workers run out of threads and ASGI workers get stuck behind one busy request. How to work out which you have, how many threads you need, and what helps."
date: 2027-01-28
tags: ["python", "muru", "wsgi", "asgi"]
draft: true
---

A question that comes up a lot is whether you should be using WSGI or ASGI, and the answer people often give is that ASGI is faster. The posts in this series so far have mostly been about how the different servers compare. For this one the server hardly matters. WSGI and ASGI each have something they are bad at, and swapping one server for another doesn't make it go away.

For WSGI it is requests which wait. For ASGI it is requests which don't.

## Requests which wait

Most web applications spend a lot of their time waiting for a database, or for some other service to answer. To imitate that I used a request which takes 30 milliseconds, where only 3 of those are spent running Python code. I then sent a single worker as many of them as it could handle, with each of the WSGI servers having four threads.

| One worker | Requests per second |
| --- | --- |
| Muru, WSGI | 123 |
| gunicorn | 128 |
| Granian, WSGI | 130 |
| Muru, ASGI | 317 |
| uvicorn | 309 |
| Granian, ASGI | 321 |

There is next to nothing between the servers. What made the difference is which interface was being used.

A WSGI worker gives each request a thread, and that thread belongs to the request until it is finished, even if it is only sitting there waiting. If a request takes 30 milliseconds, then one thread can get through 33 of them in a second, and four threads can get through 133. That is as far as it will ever go. More than half of the CPU core was idle, and there was no way of using it.

With ASGI, a request that is waiting lets go of the event loop, and something else can run. The worker can have as many requests waiting as it likes, so it keeps going until it runs out of CPU instead. At 3 milliseconds each, that is a bit over 300 per second.

If I were trying to sell you on ASGI I would stop there. It is more than twice as fast after all.

## Just add some threads

Four threads isn't some law of nature though. It is only a setting, so this is what happens when you change it.

| Requests per second, one worker | 4 threads | 8 threads | 16 threads | 32 threads |
| --- | --- | --- | --- | --- |
| Muru, WSGI | 123 | 244 | 315 | 317 |
| gunicorn | 128 | 259 | 289 | 295 |
| Granian, WSGI | 130 | 262 | 319 | 316 |

With 16 threads, WSGI has caught up. The extra threads didn't cost much either. Going from 4 of them to 32 added no more than 4MB of memory for any of the servers, although in a real application each thread might also end up with its own database connection, and that can cost you a lot more than the thread does.

You don't have to guess at how many you need. The number of requests in progress at any moment is how many arrive each second, multiplied by how many seconds each of them takes. Here the CPU was good for about 315 requests per second, and each takes 0.03 seconds. Multiply those together and you get 9.5. So 8 threads isn't quite enough, and with 16 there are some to spare.

The same sum tells you when threads are the wrong answer. If each of those requests was waiting a whole second for some slow service, you would need over 300 threads in each worker to keep up. If it is a WebSocket which stays open for an hour, a thread is gone for an hour. That is what ASGI is really for. It isn't that it runs your code any faster, it is that waiting costs next to nothing.

There is one way to throw all of that away. If you call something in an `async` handler which waits without using `await`, such as an ordinary database driver, or `requests`, then the event loop has to wait as well. I tried that with the same 30 millisecond request, and the ASGI worker went from 317 requests per second down to 33. That is much worse than WSGI with four threads. It is the same as WSGI with one.

## Requests which don't wait

Now for the opposite. Say that someone is running a report, which takes half a second of solid Python code, and as soon as it finishes they run it again. While that is going on, other people are making quick requests to the same worker, which need 1 millisecond each.

```python
@app.get("/report")
async def report():
    return build_report()
```

There is no `await` in there, so once it starts, nothing else in that worker can run until it is done. The usual advice is to run it in a thread. With FastAPI or Starlette all you have to do is take away the `async`, and they will do that for you. Otherwise there is `asyncio.to_thread()`.

This is how long the quick requests took. For the ones using threads, both the report and the quick requests were being run in them.

| Quick requests, with a report running | Typical response (p50) | 9 out of 10 were within (p90) |
| --- | --- | --- |
| Muru, ASGI, on the event loop | 265 ms | 469 ms |
| Granian, ASGI, on the event loop | 271 ms | 479 ms |
| uvicorn, on the event loop | 519 ms | 1,038 ms |
| Muru, uvicorn or Granian, ASGI, using threads | 17 ms | 22 to 27 ms |
| gunicorn | 17 ms | 27 ms |
| Muru, WSGI | 7 ms | 7 ms |
| Granian, WSGI | 7 ms | 7 ms |

On the event loop it is as bad as you would expect. A quick request turns up part of the way through a report, and has to wait for the rest of it. (For uvicorn, it looks like the next report was often getting in first, so you had to wait for that one as well.)

Using threads is a huge improvement. It is still 17 milliseconds for something that should take 2 though, and with WSGI on Muru or Granian it was only 7. Where those numbers come from is kind of interesting.

## Waiting your turn for the GIL

Only one thread in a process can be running Python code at a time, and it needs to be holding the GIL to do so. If another thread wants it, Python will let the first one keep going for up to 5 milliseconds before making it give the GIL up. A thread which is waiting on a database has let go of it already, so normally you would never notice. A thread which is building a report never lets go until it is made to. Every time you want the GIL, you wait 5 milliseconds.

The question then is how many times a request has to ask for it. For an ASGI application using threads, the event loop needs it to read the request and pass it to a thread. The thread needs it to run your code. Then the event loop needs it again to send the response. That is three turns at 5 milliseconds each, plus the time to do the work, and there are your 17 milliseconds.

It is much the same for gunicorn. It has one thread which looks after the connections and hands requests to the others, and that is Python code as well.

With Muru and Granian, reading the request and sending the response is done by code which isn't Python and doesn't need the GIL. For WSGI your code asks for it once, when it is ready to run, and it is 5 milliseconds plus the work. So this is one place where not having the server written in Python makes a difference to something you would notice.

To be sure of this, I changed how long a thread is allowed to keep the GIL, using `sys.setswitchinterval()`, to half a millisecond. The typical quick request went from 17 milliseconds to 3.7 for uvicorn, and to 4.4 for gunicorn. I wouldn't rush off and add that to your application, as I haven't looked at what else it does, but it does show where the time was going.

## When threads make it worse

Going by that, you would think anything which uses the CPU should be run in a thread. This is the application from the post on [slow requests](/posts/2027/01/muru-two-slow-requests-in-a-hundred/) again, where requests need 1 millisecond, except for 2 in every 100 which need 51. There are four workers, at three quarters load, and the figures are for the quick ones.

| Quick requests | Typical response (p50) | 9 out of 10 (p90) | 99 out of 100 (p99) |
| --- | --- | --- | --- |
| Muru, ASGI, on the event loop | 1.4 ms | 12 ms | 61 ms |
| Muru, ASGI, using threads | 1.7 ms | 19 ms | 50 ms |
| uvicorn, on the event loop | 1.3 ms | 12 ms | 57 ms |
| uvicorn, using threads | 2.6 ms | 26 ms | 64 ms |
| Muru, WSGI | 1.3 ms | 8.4 ms | 24 ms |

This time moving everything into threads made it worse for most people. For Muru it did seem to help the unluckiest 1 in 100 a little, but for uvicorn it didn't even do that.

The slow requests here are 50 milliseconds and not 500, so there is less to be gained by not having to wait for the whole of one. Meanwhile, every quick request now needs its three turns at the GIL. The slow request is also having to share, so it takes longer to finish, and there are more people who turn up while it is still running.

What a thread can't do is give you any more CPU. The work still has to be done, and it still has to be done by one thread at a time. The most that one worker could handle of this mix was 485 requests per second on the event loop, and 469 using threads.

So a thread is the right thing for code which waits and can't be awaited. For code which computes, it stops one very slow request from freezing everything, but it isn't a fix. (This is all for the normal version of Python. There is now one without a GIL, where the answer is quite different, and I will get to that later in the series.)

## The thread pool you didn't know about

If you are using FastAPI and have written your handlers with `def` rather than `async def`, then every request is being run in one of those threads. That is a perfectly reasonable thing to do. What you have then is a WSGI style application with an event loop in front of it, and it runs out of the same thing a WSGI one does.

The [default size of the pool](https://www.starlette.io/threadpool/) is 40 threads for each worker, and it is shared with a few other things, like sending files. The sum from earlier works just as well for it. The difference is that with WSGI you had to choose how many threads to have, and with this you might not know there was a number to choose.

It is also harder to tell when it is full. The server hands over every request to the application straight away, and as far as it knows they are all being worked on. From the outside you see an application which has got slow, with the CPU mostly idle, and no sign of a queue anywhere. Muru will at least show you how many of the threads are in use, and it is a setting there, called `sync_threads`. The default is 8, not 40, so if you are moving a FastAPI application to Muru, that is one to check.

## Keeping them apart

If a thread isn't a proper fix for requests which use a lot of CPU, then what is? As with most things in this series, it is to not have the quick requests end up in the same place as the slow ones.

When the slow ones have a URL of their own, that is easy to do. In Muru you can give some paths their own group of worker processes.

```toml
[tool.muru]
entrypoint = "shop.wsgi:application"
processes = 2
threads = 4

[tool.muru.groups.reports]
paths = ["/reports"]
processes = 2
```

That is still four workers. It is only that two of them now do nothing but the slow requests, and the other two never see one.

| | Quick requests (p90) | Quick requests (p99) | Slow requests (p50) |
| --- | --- | --- | --- |
| ASGI, all together | 12 ms | 61 ms | 53 ms |
| ASGI, slow ones kept apart | 3.7 ms | 5.9 ms | 73 ms |
| WSGI, all together | 8.4 ms | 24 ms | 65 ms |
| WSGI, slow ones kept apart | 3.5 ms | 5.9 ms | 88 ms |

For 99 out of 100 quick requests to be within about 6 milliseconds, where it had been 61, is a better result than I got from anything else I tried. It also made no difference any more whether it was WSGI or ASGI.

It isn't free. The slow requests have only two workers to choose from, so they queue up behind each other and take longer. That is usually a good trade, since someone who asked for a report is expecting to wait. You also have to get the split right. I knew exactly how much of each there was going to be, and you will have to measure it.

You can do this with any server. Run two copies of gunicorn or uvicorn, and have nginx send `/reports` to one of them. What Muru does is save you from having to look after two of everything.

## You can use both

Where I think people go wrong is in treating this as one decision for the whole application. Someone needs a WebSocket for one page, or to make a few slow calls to another service, and so everything gets rewritten to be async. All of the ordinary code, which was quite happy with a few threads, now has to be careful to never block the event loop.

I wrote about [using WSGI and ASGI together](/posts/2026/11/muru-wsgi-and-asgi-together/) in Muru back in November, but that was more about how it worked than why you would want to. This is why. A WSGI application can hand over a single request to the event loop and get its thread back straight away. The requests which wait for a long time go where waiting is cheap, and everything else stays where one slow request can't freeze the rest.

As to which to start with, if your code is ordinary Django or Flask, with a normal database driver, then WSGI is still a good choice, and you should work out how many threads you need rather than leaving it at the default. If nearly everything you do is waiting, and all the libraries you use are async, then ASGI will handle more with less to think about. If you have requests which use a lot of CPU, keep them away from the others no matter which one you choose.

What I wouldn't do is choose ASGI because it is faster. It is better at waiting.

## How this was measured

It is the same machine as in the previous posts, with the server having six of the eight cores. The requests per second for a single worker are from one run of 5 seconds each, with 64 connections. The exception is the 485 and 469, which are the middle one of three runs of 10 seconds. For the report, there were 20 quick requests per second for 12 seconds, so about 240 of them each time. The ones for four workers are the middle one of three runs of 12 seconds, and those did move around, with the 12 milliseconds for Muru being anywhere from 6 to 21. In all three though, using threads was worse at p90 than the event loop. Where threads were used with ASGI for those, and for the report, each worker had four of them, the same as for WSGI.

The versions were Muru 0.1.0a50, gunicorn 27.0.1, uvicorn 0.56.0 and Granian 2.8.10, on Python 3.15.3, with uvloop for ASGI.

## What's next

I said that a request which is waiting costs next to nothing with ASGI. That is true for the event loop, but not every server sees it that way. Next I will look at what happens when people leave connections open and don't use them, which is something that web browsers do all the time.
