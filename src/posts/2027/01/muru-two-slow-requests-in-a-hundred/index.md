---
title: "Muru: two slow requests in a hundred"
description: "How two slow requests in every hundred hold up the other 98, even when other workers have nothing to do, and the gunicorn setting which can fix most of it."
date: 2027-01-16
tags: ["python", "muru", "wsgi", "asgi"]
draft: true
---

Up until now in this series, what limited a server has mostly been running out of CPU. This post is about something I find a lot more interesting. It is where the machine has CPU to spare, there is a worker sitting there with nothing to do, and your request is still stuck waiting for someone else's to finish.

All it takes is for some requests to be slower than others, which is to say, any real web site.

## The test

I used two different applications. In the first, a request runs 1 millisecond of Python code, except that 2 in every 100 of them run for 51 milliseconds instead. In the second, a request takes 30 milliseconds, but only 3 of those are spent running Python code. The rest is spent waiting, as it would be if you were querying a database. Again 2 in every 100 are slow, this time taking half a second.

There were four workers, with four threads in each for WSGI, and six cores for them to run on. Visitors arrived at random moments and made two requests each. I ran it at about half and then three quarters of what the slowest server could handle, and every server was sent the same requests at the same moments. At no point was any of them using more than about half of the CPU it had been given.

The slow requests are going to be slow no matter what you do, so I have left them out. All of the response times in this post are for the other 98. If everything is working well, those shouldn't notice that the slow ones are there.

## Requests which use the CPU

These are the results for the first application, where a quick request has 1 millisecond of work to do.

| 9 out of 10 quick requests were within (p90) | Half load | Three quarters load |
| --- | --- | --- |
| Muru, WSGI | 1.6 ms | 6.3 ms |
| gunicorn | 2.7 ms | 13 ms |
| Granian, WSGI | 6.4 ms | 19 ms |
| Muru, ASGI | 2.1 ms | 8.9 ms |
| uvicorn | 1.5 ms | 13 ms |
| Granian, ASGI | 34 ms | 76 ms |

At half load, Muru, gunicorn and uvicorn all do a reasonable job of it. Granian doesn't, and with ASGI, 1 in 10 of the quick requests took 34 milliseconds or more. This is the same Granian which came out on top of [the benchmark chart](/posts/2027/01/muru-the-benchmark-chart/) by such a wide margin.

At three quarters load no one is getting away with it completely, Muru included. When more of the workers are busy, there is less often a free one to send a request to. The figures for gunicorn and uvicorn also moved around a fair bit from one run to the next, so I wouldn't try to rank those two.

## An even share isn't a fair one

What is going wrong isn't that Granian has some workers doing more than the others. It is actually the best of all of them at sharing the requests out, with each worker getting almost exactly a quarter. The problem is that it does this without any regard for what each worker is already doing.

As the test application says in each response which worker handled it, I could go back through all the requests and work out how many were in progress in each worker at any moment. That lets you ask how often a request was given to a worker when there was another one which had less to do.

| Requests given to a busier worker | Half load | Three quarters load |
| --- | --- | --- |
| Muru, WSGI | 0.4% | 1.1% |
| gunicorn | 7% | 24% |
| Granian, WSGI | 42% | 58% |
| Muru, ASGI | 0.5% | 1.3% |
| uvicorn | 8% | 30% |
| Granian, ASGI | 47% | 64% |

If you picked a worker for each request by rolling dice, you would get about the same as Granian does.

It is easier to see what that means if you only count the requests which waited more than a millisecond when there was a worker with nothing at all to do. At half load that was about 3 in 100 with Muru and uvicorn, and 9 in 100 with gunicorn. For Granian it was over a third of them. Those people were waiting for no reason.

## One queue or four

You will have seen the same thing at the shops. At a supermarket each checkout has its own queue. You pick one, and if the person in front of you has a problem with their credit card, you are stuck there watching the other queues move. At a bank there is one queue, and whoever is at the front goes to the next teller who is free. Someone at the bank can still take forever, but they only hold up one teller, and not the people behind them.

Granian, gunicorn and uvicorn are all like the supermarket. Once a worker has accepted your connection, that is the queue you are in, and there is no way to move to another. Where they differ is in how you end up in a queue to begin with, which I will leave for the next post.

Muru is like the bank. The edge knows how many requests each worker has, and gives yours to the one with the least. If they are all full, it holds on to the request until one of them isn't. This is what I was getting at when I wrote about [what a request costs](/posts/2027/01/muru-what-a-request-costs/), and said that the edge uses some extra CPU in return for knowing what every worker is up to.

It isn't perfect. The edge only counts how many requests a worker has, and it doesn't know that one of them is going to be slow. If every worker already has something to do, it can still put you behind the wrong one.

## Being stuck behind something

How bad it is to be behind a slow request depends on how the worker runs your code.

With WSGI each worker has a number of threads. If a slow request is running on one of them, a quick one can run on another, and the two take turns at holding the GIL. The quick one takes several times longer than it should, but it doesn't have to wait for the slow one to finish.

With ASGI there is one event loop, and it does one thing at a time. If a slow request is running Python code without ever awaiting anything, then nothing else in that worker is going to run until it is done. For a request with 1 millisecond of work to do, that can be another 50 milliseconds. This is why Granian was so much worse with ASGI than it was with WSGI, when it was making much the same choices in both.

## Requests which wait

The second application is closer to what most web applications do, which is to spend a lot of their time waiting on something else. With nothing in the way, a quick request takes about 31 milliseconds.

| 9 out of 10 quick requests were within (p90) | Half load | Three quarters load |
| --- | --- | --- |
| Muru, WSGI | 32 ms | 50 ms |
| gunicorn | 75 ms | 1,268 ms |
| Granian, WSGI | 44 ms | 142 ms |
| Muru, ASGI | 32 ms | 34 ms |
| uvicorn | 33 ms | 35 ms |
| Granian, ASGI | 34 ms | 39 ms |

This time it is ASGI which has it easy. An event loop can have any number of requests which are all waiting, so it doesn't matter a lot which worker you end up with.

For WSGI, a request holds on to a thread for the whole time, even when it isn't doing anything. With four threads in a worker, the fifth request has to wait. The machine was using less than two of its six cores, so the CPU had nothing to do with it.

Then there is gunicorn, where 1 in 10 of the quick requests took well over a second. That looks awful, and if I had stopped there I would have been doing gunicorn a disservice.

## Changing one setting

By default, a gunicorn worker will accept up to 1,000 connections at once, no matter how many threads it has to handle them. So with four threads, a worker can be holding on to a lot more requests than it can do anything with, while the worker next to it has threads free.

The setting for this is `--worker-connections`. I ran the same tests again with it set to a few different values.

| 9 out of 10 quick requests were within (p90) | Using the CPU | Waiting |
| --- | --- | --- |
| Default of 1,000 | 13 ms | 1,268 ms |
| 16 | 13 ms | 119 ms |
| 8 | 13 ms | 71 ms |
| 5 | 15 ms | 54 ms |
| 4 | 17 ms | 59 ms |
| Muru, WSGI | 6.3 ms | 50 ms |

These are all at three quarters load. For requests which wait, setting it to the same as the number of threads, or one more, took gunicorn from 1,268 milliseconds down to under 60. That is about as good as Muru.

What the setting is doing is steering gunicorn away from being a supermarket, and towards being a bank. When a worker has as many connections as it can handle, it stops accepting new ones. They have to wait somewhere, so they wait in the kernel, in the one queue which all of the workers take from. The next worker with a free thread gets the next connection.

It made no real difference for the requests which use the CPU. A worker with only two requests is still allowed to take more, even if one of them is slow and the worker next to it is free. The differences you see in that column are no larger than what I got from one run to the next.

It also worked when nginx was in front, which is how gunicorn is supposed to be run. With nginx making a new connection for each request, it went from 346 milliseconds to 55.

There is a catch. A connection which is being kept open for the next request also counts towards the limit. When you set it to the number of threads, gunicorn stops keeping connections open at all, and every request needs a new one. If nginx is on the same machine that costs very little. If browsers are connecting directly to gunicorn over HTTPS, it means a handshake for every request, and I didn't measure what that would do.

If you are using gunicorn with threads, and your requests spend most of their time waiting on a database, I think this is worth trying.

## You won't see it in the average

None of this shows up in the figures that people usually look at. This is the first application at three quarters load again, but with the typical response (p50) next to the p90.

| Quick requests | Typical response (p50) | 9 out of 10 (p90) |
| --- | --- | --- |
| Muru, WSGI | 1.3 ms | 6.3 ms |
| gunicorn | 1.6 ms | 13 ms |
| Granian, WSGI | 2.1 ms | 19 ms |

Going by the typical response, there is less than a millisecond between them. They were also all handling exactly the same number of requests per second, because that is how many they were sent. It is only when you look at the slower end that you find out some people are having a much worse time than others. Someone who looks at a number of pages will be making quite a few requests, so it doesn't take long before most of your visitors have been one of the 1 in 10.

So if you are measuring your own application, look at the p90 or higher, with a mix of quick and slow requests, and at the sort of load you really run at. If you know which of your pages are the slow ones, the best thing you can do is give them some workers of their own, so there is nothing for the quick ones to get stuck behind. In Muru that is a [worker group](https://docs.muruhq.dev/en/latest/howto/worker-groups.html). With the other servers you can run a second copy of the application, and have nginx send the slow URLs to it.

## How this was measured

This was all run on the same machine as the previous posts, with each figure being the middle one of three runs of 20 seconds, other than the ones for gunicorn behind nginx, which are the average of two. The figures for the WSGI servers are from a new set of tests which I did for this post, so that gunicorn with its settings changed could be compared fairly. The ones for ASGI are from the same tests in the [Muru documentation](https://docs.muruhq.dev/en/latest/performance/load-balancing.html).

If you compare these with the table in the post on [getting the benchmarks wrong](/posts/2027/01/muru-getting-the-benchmarks-wrong/), some are a bit different. In those tests the visitors turned up at regular intervals, and the slow requests were included.

## What's next

I have said that Granian picks a worker without knowing if it is busy, and that gunicorn and uvicorn do better than that when requests use the CPU. Neither of them has any code to do it though. They leave it to the Linux kernel, which knows nothing about Python or how busy a worker is. In the next post I will look at how that works at all, and why it goes so wrong when requests are waiting.
