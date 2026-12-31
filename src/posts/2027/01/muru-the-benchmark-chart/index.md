---
title: "Muru: the benchmark chart"
description: "Muru, gunicorn, uvicorn and Granian compared on requests per second, what happens to the differences once a request does some work, and what the chart can't tell you."
date: 2027-01-05
tags: ["python", "muru", "wsgi"]
draft: true
---

If you put a new Python web server out there, the first thing people want to see is a chart of how many requests per second it can handle compared to everything else. So here are the numbers for Muru, and it doesn't come out on top.

As I mentioned when writing about [where Muru is up to](/posts/2026/12/where-muru-is-up-to-at-the-end-of-2026/), I spent a good part of December benchmarking Muru against other servers, and ended up more interested in why the figures came out the way they did than in the figures themselves. This is the first in a series of posts about what I found. It is about how WSGI and ASGI servers behave under different sorts of traffic, whichever server you use, and it seems only right to start with the chart that everyone expects.

## The usual test

The usual way of benchmarking a server is to give it an application which does nothing, and throw requests at it as fast as it can take them. For WSGI the application amounts to this:

```python
def application(environ, start_response):
    headers = [("Content-Type", "text/plain"), ("Content-Length", "14")]
    start_response("200 OK", headers)
    return [b"Hello, World!\n"]
```

The ASGI version does the same thing. I ran it with gunicorn, uvicorn, Granian and Muru, each with a single worker process, and sent it requests over 64 connections, with each connection sending its next request as soon as it had the response to the last.

| One worker, WSGI | Muru | gunicorn | Granian |
| --- | --- | --- | --- |
| Requests per second | 32,200 | 6,200 | 76,300 |
| CPU cores used | 3.2 | 1.6 | 2.1 |

| One worker, ASGI | Muru | uvicorn | Granian |
| --- | --- | --- | --- |
| Requests per second | 56,800 | 27,600 | 75,800 |
| CPU cores used | 3.8 | 1.0 | 1.9 |

Granian wins both, and for WSGI it isn't close. If all you wanted was a winner, you can stop reading here.

The second row is one you don't often see in these charts, and it changes how the first one reads. For ASGI, Muru handled twice as many requests as uvicorn, which would look good on a web site. It also used nearly four times as much CPU to do it. Everything had been given 5 cores to use, and with only the one worker, Muru was already using most of them.

## Why one worker isn't one core

To make sense of that you need to know a bit about how each server is put together, as they are four quite different designs.

With uvicorn, a worker is a single process where one thread does everything. That thread runs the event loop, which accepts connections, reads requests, runs your application and writes the responses. One thread can only ever keep one core busy, and that is exactly what the table shows.

For gunicorn I used the `gthread` worker type, which has a main thread in each worker to accept connections, and a pool of threads which run the application. Those threads all run Python code though, so they have to take turns holding the GIL.

Granian is written in Rust and only uses Python for running your application. A worker is still one process, but the networking is done by threads which don't need the GIL, so it can be reading the next request on one core while your Python code runs on another.

Muru also does its networking in Rust, but in a separate process. As described in [how it fits together](/posts/2026/11/muru-how-it-fits-together/), the edge accepts all the connections, decides which worker should get each request, and passes it across over a Unix socket. The response comes back the same way. So for Muru, "one worker" is really two processes, and every request has to make that extra hop between them. That is where a lot of the CPU goes, and it is also why Muru isn't going to beat Granian at this test. What you get in return for it is something I will come back to in later posts.

## When a request does some work

No one deploys an application which does nothing. So here is the same test again, still with one worker each, but where the handler spends 5 milliseconds running Python code before it returns a response. That is still pretty quick for a page in a real web application.

| One worker, 5 ms of Python | Muru | gunicorn | uvicorn | Granian |
| --- | --- | --- | --- | --- |
| WSGI requests per second | 189 | 182 | | 192 |
| ASGI requests per second | 193 | | 188 | 194 |

What was a difference of twelve times between the fastest and slowest is now about 7 percent.

There isn't anything clever going on here. If a request needs 5 milliseconds of Python, and only one thread in a process can run Python at a time, then the best any worker could ever do is 200 requests per second. All of the servers get close to that. How quickly a server can hand over a request hardly matters, when the time it takes is lost in the time spent running your code.

If you want to handle more of these requests you need more workers, and that works for all of them. With four workers, every one of the servers handled about four times as many.

## As you would really deploy them

There is another problem with the first chart, which is that it doesn't compare the servers as you would use them. A real site needs HTTPS, and something has to hold on to the connections of slow clients. The documentation for gunicorn strongly recommends putting a proxy in front of it, and uvicorn's recommends nginx as well. Muru and Granian can both face the internet themselves.

So this time Muru and Granian are handling HTTPS themselves, and gunicorn and uvicorn have nginx in front of them to do it. Each has four workers, and nginx has to share the same 5 cores. There are two rows where nginx is used, as it can either open a new connection to the server for every request, or keep a pool of them open and reuse them. The connections from the clients were kept open in all cases.

| Four workers, HTTPS | "Hello world" requests per second | 5 ms of Python, requests per second |
| --- | --- | --- |
| Muru, WSGI | 42,500 | 771 |
| Granian, WSGI | 178,500 | 712 |
| gunicorn, new nginx connections | 13,300 | 708 |
| gunicorn, pool of nginx connections | 20,100 | 709 |
| Muru, ASGI | 55,200 | 764 |
| Granian, ASGI | 136,400 | 752 |
| uvicorn, new nginx connections | 33,600 | 757 |
| uvicorn, pool of nginx connections | 73,200 | 758 |

Granian is even further ahead for "hello world". The one to look at though is uvicorn. When I ran it with four workers and nothing in front of it, it handled 108,000 requests per second, nearly twice what Muru did. Put nginx in front of it, and it either drops to well behind Muru, or is about a third ahead, and which of those you get comes down to one setting in the nginx configuration.

So who is faster, Muru or uvicorn? From these numbers I could give you whichever answer I liked, and have a chart to back it up. Meanwhile the last column, which is the one that looks most like a real application, still says it makes very little difference.

## What the chart doesn't tell you

If your application really does need to return tens of thousands of tiny responses every second, then these numbers matter, and Granian is the first one of these I would look at. That said, if you need response times of less than a millisecond while also doing real work in each request, you have to question why you are using Python in the first place. Something like Go or Rust would probably be a better choice, and no Python web server is going to change that.

For most web applications, I don't think these numbers should have much of a say in which server you choose.

What the chart does do is leave you with questions. With one worker, Muru handled 56,800 ASGI requests per second. When I gave it four workers, without HTTPS, it handled 58,500. Does that mean Muru can't scale? The chart would certainly let you think so.

It also only tells you what happens when a server is being pushed as hard as it will go, by requests which are all exactly the same. Real sites aren't run like that. Some requests are slow, and most of the time a server has capacity to spare, so what a visitor notices is whether their request got stuck behind someone else's. Then there are the times when more requests turn up than can be handled, and a chart like this says nothing about what happens to the ones that miss out.

## How this was measured

All of this was run on the one machine, which has a Ryzen 7 5800H processor with 8 cores. The server had 5 of the cores and the program generating the load had the other 3. It is not a powerful machine and is running out of CPU in a number of these tests, so don't take the numbers as what you would see on your own hardware. On a different machine even the order can change.

The versions used were Muru 0.1.0a50, gunicorn 27.0.1, uvicorn 0.56.0 and Granian 2.8.10, on Python 3.15.3, with nginx 1.28.3. The WSGI servers had 4 threads in each worker, and all the ASGI servers used uvloop. More detail is in the [performance](https://docs.muruhq.dev/en/latest/performance.html) section of the Muru documentation, including [how the measurements were done](https://docs.muruhq.dev/en/latest/performance/benchmarking.html). I am the author of one of these servers, so if you think I have been unfair to any of the others, let me know.

Version 3.0 of Granian was released on 29 December, by which time I had already done most of the testing for this series. I have stayed with version 2.8, and only used 3.0 where I think that what changed in it matters, and will say so when I do. I did run the tests with a single worker in this post on both of them, and there was nothing between the two.

## What's next

In the next post I will look at that question of why four Muru workers could hardly do any better than one. The answer has more to do with the machine than with Muru, and once you know what to look for, you will find the same thing in plenty of other benchmarks.
