---
title: "Muru: what a request costs"
description: "Muru uses more CPU for a small request than Granian or uvicorn. Where that CPU time goes, what you get in return for it, and when it is worth caring about."
date: 2027-01-12
tags: ["python", "muru", "wsgi"]
draft: true
---

Twice now in this series I have said that Muru uses more CPU to handle a request than some of the other servers, and that I would explain it later. The first time was with [the benchmark chart](/posts/2027/01/muru-the-benchmark-chart/), and the second was when [running out of cores](/posts/2027/01/muru-running-out-of-cores/). So this is me paying up.

The figure I will be using is how much CPU time a server uses for each request, added up over all of its processes. I find it a lot more useful than requests per second, as for most of the servers it doesn't change much with how many workers you have, or how many cores they can use. These are for the same "hello world" application as before, with four workers, and each server being sent as many requests as it could handle. A microsecond is a thousandth of a millisecond.

| "Hello world", four workers | CPU time for each request |
| --- | --- |
| Muru, WSGI | 100 microseconds |
| gunicorn | 259 microseconds |
| Granian, WSGI | 25 microseconds |
| Muru, ASGI | 79 microseconds |
| uvicorn | 37 microseconds |
| Granian, ASGI | 29 microseconds |

Muru is a long way ahead of gunicorn, but it needs twice what uvicorn does, and up to four times as much as Granian.

## Half of it is the edge

When a request comes in to Muru, it goes through two processes. The edge accepts the connection and reads the request, picks a worker, and passes the request across to it. The worker runs your application and passes the response back. Here is the same CPU time, split between the two.

| CPU time for each request | Edge | Workers |
| --- | --- | --- |
| Muru, WSGI | 50 microseconds | 50 microseconds |
| Muru, ASGI | 41 microseconds | 37 microseconds |

For ASGI, a Muru worker costs the same as a uvicorn worker. It isn't quite a fair comparison, as the uvicorn worker is also looking after the connections from the clients, which Muru leaves to the edge. Still, it does show where the difference is. It isn't in how Muru runs your Python code, it is in having a second process in front of it.

As to what the edge is doing with that time, I ran a profiler over it to find out, in case there was one big thing I could fix. There wasn't. About 40 percent of it was in the Linux kernel, reading and writing to sockets and waking up threads, with just the writing of the response back to the client being nearly a fifth of the total. Allocating and copying memory was about 14 percent. The rest was spread out over so many small things that no one part of it stood out. (That was before the improvements I describe further down, so the exact split will have changed a bit since.)

## What a second process gets you

If you run gunicorn, its documentation will tell you to put a proxy such as nginx in front of it. The uvicorn documentation recommends it as well. Once you do that, you also have two processes that every request has to go through, so you should really be adding in the CPU time used by nginx.

| CPU time for each request | nginx | Workers | Total |
| --- | --- | --- | --- |
| gunicorn, new nginx connections | 78 microseconds | 332 microseconds | 409 microseconds |
| gunicorn, pool of nginx connections | 51 microseconds | 251 microseconds | 302 microseconds |
| uvicorn, new nginx connections | 47 microseconds | 80 microseconds | 127 microseconds |
| uvicorn, pool of nginx connections | 27 microseconds | 29 microseconds | 56 microseconds |

This is without HTTPS, and with nginx on the same machine using a Unix socket to talk to the server. As in the first post, what you get depends on whether nginx makes a new connection to the server for every request, or keeps a pool of them. At 79 microseconds, Muru's ASGI figure is somewhere in between the two for uvicorn.

So the edge costs a bit more than nginx does when nginx is set up well, and less than when it isn't. That is about what I would have expected, since it is doing much the same job. It holds on to the connections for slow clients so they don't tie up a worker, and it looks after HTTPS, compression, static files, redirects and virtual hosts, all without going near Python.

There are a couple of things it does which nginx doesn't, at least in the way it is usually set up. When nginx passes a request to gunicorn or uvicorn, all it can see is the one server. It has no idea that there are four processes behind it, or that three of them are busy. The edge knows what every worker is up to, so it can give the request to the one with the least to do, and if they are all busy, hold on to it until one is free. It is also how Muru can start up a new release of your application alongside the old one, and move requests over to it when it is ready.

You may not need any of that. If you only want HTTPS and not much else, Granian can do that by itself in a single process, and it will use a lot less CPU for it.

## It was worse

I did find some things to fix when I went looking. Before I started on them, one Muru worker could handle 33,200 ASGI "hello world" requests per second, and it is now 56,800. For WSGI it went from 26,100 to 32,200.

The largest improvement for ASGI was in the worker and not the edge. Each new request was being handed to one of a group of about 25 threads, just to get it started. Every one of them had to be woken up and wait for its turn with the GIL. Worse, none of them held on to the bit of state which Python needs for each thread, so it was being created and thrown away again for every single request. Now there is one thread which stays around and starts up all the requests which are waiting at once.

In the edge it was more a matter of finding lots of little things. It was trying to read from the socket one more time than it had to for every request, and being woken up when there was nothing for it to do. It was also making copies of things like host names, only to compare them with something and throw them away.

The last one didn't need any changes to the code at all. The edge is written in Rust, and the compiler can build a program, watch which parts of it get used when it is run, and then build it again using what it learnt. Doing that gave 17 percent more "hello world" requests per second, for no more effort on my part than a slower release process.

So far I have only done that for the edge. The part of Muru which runs inside of the worker is also written in Rust, and when I tried the same thing there, it was good for another 2 to 5 percent. It would mean doing it separately for every version of Python on every platform though, which is 42 builds instead of 6, so I have left it for now. If I ever want to eke out everything I can, it is there waiting.

Beyond that, I doubt there is another really large improvement to be found. What is left is mostly the cost of passing a request between two processes, and that comes with the design.

## A quiet server costs more

All of the figures so far are for a server being pushed as hard as it will go, and most servers never are. So I also sent each of them requests at a fixed rate, to see what a request costs when things are quieter.

| CPU time for each request, in microseconds | Muru, WSGI | gunicorn | Granian, WSGI | Muru, ASGI | uvicorn | Granian, ASGI |
| --- | --- | --- | --- | --- | --- | --- |
| 300 per second | 423 | 500 | 250 | 498 | 262 | 335 |
| 1,000 per second | 187 | 307 | 123 | 202 | 114 | 146 |
| 10,000 per second | 118 | 316 | 65 | 122 | 56 | 58 |
| As many as possible | 100 | 259 | 25 | 79 | 37 | 29 |

You might expect a request to cost about the same no matter how busy the server is. It isn't even close. At 300 requests per second, Muru uses 4 to 6 times as much CPU for each one as it does when it is flat out. For uvicorn and Granian it is 7 times or more.

The reason is that a server with nothing to do goes to sleep. When a request arrives, the operating system has to wake it up, it handles the one request, and then goes back to sleep again. All of that takes CPU time. When the server is busy it never gets to sleep, and each time it looks for something to do there will be a number of requests waiting, so the cost gets shared between them.

It does mean the servers are closer together than the first table makes out. When running flat out, Muru needs four times the CPU of Granian for a WSGI request. At 300 requests per second it is less than twice as much.

It also helps to turn it into something you might notice. At 1,000 requests per second, which is more than a lot of web sites will ever see, Muru uses about a fifth of one core. Granian and uvicorn use somewhere around an eighth. There is a difference, but you would have a hard time finding it on your hosting bill.

## Adding some work

That was all with an application that does nothing. With the one which runs 5 milliseconds of Python code for each request, this is what the CPU time looks like, again with four workers and as many requests as they can take.

| 5 ms of Python, four workers | CPU time for each request |
| --- | --- |
| Muru, WSGI | 5.30 ms |
| gunicorn | 5.61 ms |
| Granian, WSGI | 5.28 ms |
| Muru, ASGI | 5.39 ms |
| uvicorn | 5.25 ms |
| Granian, ASGI | 5.28 ms |

You have to go to the second decimal place to tell most of them apart. Muru is still paying for its second process, but at worst it comes to a bit over a tenth of a millisecond on top of five.

What a visitor would care about is time rather than CPU, so I also looked at how much of the response time was down to Muru, and not the application. For this the server was running at about half of what it could handle.

| Python code in each request | Added by Muru, WSGI | Share of the response time |
| --- | --- | --- |
| None | 0.21 ms | 34% |
| 1 ms | 0.09 ms | 6.8% |
| 5 ms | 0.14 ms | 2.6% |
| 20 ms | 0.17 ms | 0.8% |

The figures for ASGI are much the same, except for the application which does nothing, where it is 0.30 milliseconds and nearly half of the response time.

A single database query can easily take longer than what Muru adds. If your pages take 20 milliseconds, you could switch to a server which added nothing at all, and no one would be able to tell.

## When it matters

There are applications where it does matter. If you have a service which gets tens of thousands of requests per second and does next to nothing for each of them, you will be paying for most of that CPU time, and something like Granian will do the same job with a lot less hardware. The same goes if you are counting response times in microseconds. As I said in the first post though, if that is where you are, I would be asking whether it should be written in Python at all.

For everything else, I am comfortable with the trade. Muru spends some extra CPU on every request, so that it always knows what each worker is doing and can make better use of them. Whether that is worth it depends on it making a difference to how long people end up waiting, and all I have shown you of that so far is one table in [the last post](/posts/2027/01/muru-getting-the-benchmarks-wrong/). There is a lot more to come on it later in the series.

There is one situation where I am less comfortable, which is when there isn't much CPU to go around in the first place. A lot of applications these days are run in containers which have been limited to a single CPU, or even less, and having more than one process wanting to use it can have some odd effects. That is what I will look at next.
