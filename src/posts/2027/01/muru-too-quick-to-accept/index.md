---
title: "Muru: too quick to accept"
description: "Why Granian behind nginx on a Unix socket can take half a second over a 1 millisecond request, when uvicorn on the same socket doesn't, and two ways to fix it."
date: 2027-01-21
tags: ["python", "muru", "wsgi", "asgi", "nginx"]
draft: true
---

On the [benchmark chart](/posts/2027/01/muru-the-benchmark-chart/) at the start of this series, Granian was the fastest of all the servers by a long way. When it was run behind nginx though, it had some of the worst response times I have seen from any of them.

The setup was nothing unusual. It was nginx and the server on the same machine, talking to each other over a Unix socket. That is what the [uvicorn documentation](https://uvicorn.dev/deployment/) recommends, and it is in the example nginx configuration that [gunicorn](https://gunicorn.org/deploy/) gives you.

## The same socket, the same nginx

This uses the same tests as the last couple of posts. Most of the requests are quick, 2 in every 100 are slow, and the figures are for the quick ones. The server has four workers, and nginx is opening a new connection to it for each request, which is what it does by default in the version I was using.

| 9 out of 10 quick requests within (p90) | Using the CPU, half load | Using the CPU, three quarters load | Waiting, three quarters load |
| --- | --- | --- | --- |
| uvicorn | 2.5 ms | 15 ms | 32 ms |
| Granian, ASGI | 502 ms | 625 ms | 54 ms |
| Granian, WSGI | 178 ms | 622 ms | 2,574 ms |

The quick requests which use the CPU have 1 millisecond of work to do. With the server only half busy, 1 in 10 of them took more than half a second with Granian. It wasn't only the unlucky ones either. The typical response (p50) for ASGI was 98 milliseconds, where for uvicorn it was 1.3.

Without nginx, and with clients connecting to it directly, the p90 for Granian in that first column was 34 milliseconds for ASGI, and 6.4 for WSGI. So something about how it is being run makes it a lot worse.

## Everyone is sharing again

In [the last post](/posts/2027/01/muru-letting-the-kernel-choose/) I went through the two ways that workers can share a port. They can all accept connections from one socket, or they can each have a socket of their own, using the `SO_REUSEPORT` option. Granian does the second of those, so the kernel gives each worker about a quarter of the connections.

That option doesn't spread connections out in the same way for a Unix socket. When you tell Granian to use one of those, its workers instead all share the one socket, which is [mentioned in its documentation](https://github.com/emmett-framework/granian#sockets-and-backlog). That makes it the same as uvicorn.

When workers share a socket, it is a race to see who gets each connection, and the last worker to start watching the socket has a head start. We saw that for uvicorn this is fine when requests use the CPU. The worker which keeps winning is soon busy running your code, and while it is busy it isn't in the race.

With Granian, one of the four workers was getting 56% of all the requests at half load. At the same time, about three quarters of the quick requests were waiting while there was another worker with nothing to do. Being busy wasn't keeping that worker out of the race.

## A thread which is never busy

The reason goes back to what makes Granian so fast in the first place.

In uvicorn there is one thread doing everything. It accepts the connections, reads the requests, and runs your code. Granian is written in Rust, and has a thread which does the networking and doesn't need the GIL to do it. While your Python code is running on one core, that thread can be accepting the next connection on another. For a "hello world" benchmark that is a big part of why it wins.

It also means there is always someone free to accept a connection. Your code could be in the middle of a request which takes 50 milliseconds, with another ten queued up behind it, and the networking thread will be back at the socket straight away asking for more. It is very quick at it too. So the worker with the head start wins, and wins again, no matter how far behind it gets.

That was the theory. As there are a lot of other differences between Granian and uvicorn, I wanted to be sure. I went back to the small script from the last post, which has four processes on one socket and no web server. Each request does 2 milliseconds of work which uses the CPU but doesn't hold the GIL. The only thing I changed was which thread the work is done on.

| Half load | Busiest process | 9 out of 10 within (p90) |
| --- | --- | --- |
| Work done by the thread which accepts | 30% | 3.1 ms |
| Work done by a second thread | 59% | 250 to 480 ms |

It is the same work and the same socket, with the same number of requests. Moving the work off to another thread, which is what you would normally do to make a server faster, made it about a hundred times slower for some of the people using it.

So uvicorn doesn't do well here because it is clever. It does well because it can't do two things at once.

## Asking for less

As with gunicorn, the way to fix it is to stop a worker from accepting connections it can't do anything with yet. Granian does have a setting for that, called `--backpressure`. In version 2.8, which is what I have been using, it limits how many connections a worker will accept at a time, and once it reaches the limit it leaves the rest in the queue for someone else. If you don't set it, then with four workers it is 256 for each of them, which is much too high to help.

| 9 out of 10 quick requests within (p90) | Using the CPU, half load | Using the CPU, three quarters load | Waiting, three quarters load |
| --- | --- | --- | --- |
| ASGI, default | 502 ms | 625 ms | 54 ms |
| ASGI, limit of 4 | 4.4 ms | 19 ms | 44 ms |
| ASGI, limit of 1 | 2.5 ms | 17 ms | not tested |
| WSGI, default | 178 ms | 622 ms | 2,574 ms |
| WSGI, limit of 4 | 8.4 ms | 10 ms | 37 ms |

For one setting, that is quite a difference. With a limit of 1 it does about the same as uvicorn, which makes sense, as a worker which will only take one request at a time is what uvicorn is when requests use the CPU.

For WSGI it is easy enough to choose a number. Each worker had four threads, so I set it to 4. For ASGI it is harder. The whole point of using async is that a worker can have hundreds of requests in progress which are all waiting on something. If you set the limit to 1 you have thrown that away, and if you set it to 200 you are back to where you started for requests which use the CPU. I don't know of a number that is right for both.

There is also a warning about this setting [in the documentation for that version](https://github.com/emmett-framework/granian/blob/v2.8.10/README.md#backpressure). The limit is on connections and not requests. If you have nginx keep a pool of connections open to the server, all of the idle ones count as well, and you could end up with a worker which won't accept anything new. All of these tests had a new connection for each request, so that wasn't a problem.

## Granian 3.0 changes this

[Version 3.0 of Granian](https://github.com/emmett-framework/granian/releases/tag/v3.0.0) was released on 29 December, after I had done those tests, and `--backpressure` doesn't mean the same thing any more. It now limits how many requests can be waiting for Python, and not how many connections a worker will accept. That is a better thing to be counting, and it gets rid of the problem with idle connections. It also means that a worker which is already behind will keep on accepting more, so I ran the tests again.

| Granian 3.0, 9 out of 10 quick requests within (p90) | Using the CPU, half load | Using the CPU, three quarters load | Waiting, three quarters load |
| --- | --- | --- | --- |
| ASGI, default | 570 ms | 4,663 ms | 56 ms |
| ASGI, limit of 4 | 384 ms | 4,216 ms | 57 ms |
| WSGI, default | 208 ms | 744 ms | 3,034 ms |
| WSGI, limit of 4 | 68 ms | 368 ms | 637 ms |

The problem is still there with the default settings, and the limit doesn't fix it now. For ASGI it makes next to no difference, as an event loop will take every request it is given, and so there are never any waiting for the limit to count. For WSGI it helps, but nowhere near as much as it did.

There is something else to watch for with WSGI. Once a worker has reached the limit, a request which is held back for more than a second is answered with a 503. At three quarters load, that was about 6% of all the requests with the default settings, and between 9% and 15% with the limit set to 4. In each case there were other workers with nothing to do. If you upgrade to 3.0 and have this set to a low number, I would take it out.

## Letting nginx choose

The other way to fix it, and this one works for either version, is to not have the workers share a socket. You can run four copies of Granian with one worker each, give each one its own Unix socket, and then tell nginx about all of them.

```nginx
upstream app {
    zone app 256k;
    least_conn;
    server unix:/run/app/0.sock max_fails=0;
    server unix:/run/app/1.sock max_fails=0;
    server unix:/run/app/2.sock max_fails=0;
    server unix:/run/app/3.sock max_fails=0;
}
```

The important part is [`least_conn`](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#least_conn), which has nginx send each request to whichever of them has the fewest connections. As there is a connection for each request, that is the one with the fewest requests. The `zone` is needed because nginx has a number of worker processes as well, and without it each of them would only be counting its own connections.

| 9 out of 10 quick requests within (p90) | Using the CPU, half load | Using the CPU, three quarters load | Waiting, three quarters load |
| --- | --- | --- | --- |
| Granian 2.8, ASGI, a socket each | 2.3 ms | 13 ms | 34 ms |
| Granian 3.0, ASGI, a socket each | 2.3 ms | 12 ms | 34 ms |
| Muru, ASGI | 2.3 ms | 11 ms | 33 ms |
| Granian 2.8, WSGI, a socket each | 1.6 ms | 6.3 ms | 36 ms |
| Granian 3.0, WSGI, a socket each | 1.5 ms | 6.3 ms | 37 ms |
| Muru, WSGI | 1.6 ms | 6.4 ms | 38 ms |

That is as good as Muru, and any differences between them are smaller than what I see from one run to the next. It makes sense that it would be, because it is now doing the same thing. Something which knows how many requests each worker has is deciding who gets the next one, rather than leaving it to a race.

It is more work for you, as you have four of everything to start, stop and monitor. It would also work for gunicorn and uvicorn, and in fact the uvicorn documentation does mention giving each process its own socket.

## Watch out for max_fails

The `max_fails=0` is there because I left it out to begin with. The results from the first run after starting everything up were dreadful, with a p90 of over 2 seconds in one case, and then the second and third runs were fine. Using the middle result of the three would have hidden it, but that is no reason to ignore it.

It turned out that nginx was sometimes ready before all of the copies of Granian were. When it can't connect to one of the servers in the list, nginx by default assumes that it is down and doesn't try it again for 10 seconds. So for the first 10 seconds, all of the requests were going to the ones which had started in time. When I made two of the four start late on purpose, I got the same thing, and with `max_fails=0` it went away.

If you restart your application servers separately from nginx, the same thing could happen to you each time you deploy.

## If you use Granian

Granian doesn't need to have nginx in front of it. It can handle HTTPS and clients connecting directly, and if that is how you are running it, none of this applies. You still have the problem from the last post, where connections are given to workers without knowing if they are busy, but that isn't nearly as bad as this.

If you do want nginx, don't use a Unix socket with the default settings and more than one worker. Using a TCP port instead means the workers go back to having a socket each, and took the 502 milliseconds down to 45. With 3.0 it was much the same, going from 570 to 47. If you are still on 2.8, setting `--backpressure` does better than that for not much effort, so long as you aren't also using a pool of connections. Giving nginx a socket for each worker was the best of them, and is the only one which gets rid of the problem in both versions.

## Muru could have had the same problem

I can't be too smug about any of this. The part of Muru which runs in each worker is also written in Rust, and it reads requests without needing the GIL, for the same reasons as Granian. If I had made the workers in Muru share a socket, they would have been too quick to accept as well.

The reason it isn't a problem is that they never get to ask. Each Muru worker has its own Unix socket, and the edge decides what gets sent to it. That is more or less what you get from nginx with the configuration above, except that there is nothing to set up, and when every worker is full, the edge will hold on to a request until one of them isn't.

What I take from it is that making one part of a server faster can make the whole thing worse. Being slow to accept a connection was the only thing keeping a busy worker from being given more to do, and that was never part of anyone's plan.

## How this was measured

It was the same machine as for the previous posts, with nginx and the server sharing six cores. The results are the middle one of three runs of 12 seconds each. The ones for my script are from two runs of 4 seconds, and I have given both because they were so far apart. The figures for Granian without nginx are from the earlier post on [slow requests](/posts/2027/01/muru-two-slow-requests-in-a-hundred/). The versions were Granian 2.8.10, and 3.0.0 where I have said so, uvicorn 0.56.0, nginx 1.28.3 and Muru 0.1.0a50, on version 7.0 of the Linux kernel.

## What's next

In all of these tests nginx was making a new connection for every request. The usual advice is to have it keep a pool of connections open instead, as it is faster. It is, but it also changes which worker gets each request, and not for the better. That is what the next post is about.
