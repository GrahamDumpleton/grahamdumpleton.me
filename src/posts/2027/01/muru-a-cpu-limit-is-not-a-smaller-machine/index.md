---
title: "Muru: a CPU limit is not a smaller machine"
description: "What a container's CPU limit really does to a Python web server, why the average CPU usage hides it, and how many workers to run when you only have one CPU."
date: 2027-01-14
tags: ["python", "muru", "wsgi", "kubernetes"]
draft: true
---

I finished [the last post](/posts/2027/01/muru-what-a-request-costs/) saying I was less comfortable with how much CPU Muru uses when there isn't much of it to go around. The place you are most likely to run into that is in a container, where someone has set a CPU limit of 1, and everyone involved thinks of it as being a machine with one core.

It isn't one, and the difference matters. I went into this expecting that a limit would make everything worse, and that running more workers than you have CPUs would be asking for trouble. Neither turned out to be that simple.

## What the limit does

When you use `--cpus 1` with Docker, or set `resources.limits.cpu` to 1 in Kubernetes, the container still gets to see and use all of the cores on the machine. What it is given is an allowance of CPU time.

```
$ podman run --rm --cpus 1 alpine cat /sys/fs/cgroup/cpu.max
100000 100000
```

Those are in microseconds. For every 100 milliseconds which go by, the processes in the container can use 100 milliseconds of CPU time between them. If they use it up early, the kernel stops every one of them until the next period starts.

If only one thread is ever busy, it can't run out, as it takes 100 milliseconds to use 100 milliseconds. If you have four workers and all of them are running Python code at the same time, they are using up the allowance four times as fast. It will be gone after 25 milliseconds, and then nothing in the container runs for the next 75.

So a request which needs 5 milliseconds could take 80, if it was unlucky enough to be part way through when everything stopped. The question is how often that happens.

## Quick requests

To find out, I ran each server with a limit of 1 CPU, but with six cores available for it to use. I then ran it again with no limit, but only allowed to run on a single core, which is what most people think they are getting. In both cases the requests arrived at random moments, and there were enough of them to use about two thirds of a CPU.

This is with 5 milliseconds of Python code for each request. The figure is how long it took for 9 out of 10 responses (p90).

| 5 ms of Python (p90) | Muru, WSGI | gunicorn | uvicorn |
| --- | --- | --- | --- |
| One core, one worker | 20 ms | 36 ms | 18 ms |
| One core, four workers | 31 ms | 38 ms | 27 ms |
| Limit of 1 CPU, one worker | 17 ms | 23 ms | 18 ms |
| Limit of 1 CPU, four workers | 6.1 ms | 6.2 ms | 5.9 ms |

That is not what I was expecting. With four workers and a limit, the responses came back in little more than the 5 milliseconds they needed. That is about three times better than with one worker, and better than anything I could get out of a real core.

It makes sense once you think about it. When requests arrive at random, there will be times when three or four of them turn up together. On one core they have to take turns. With a limit they can all run at once on different cores, and are finished before the allowance runs out. The container was still being stopped in 3 to 8 percent of the periods, but not often enough to show up here.

## Slower requests

It is a different story if each request needs more CPU. This time it is 50 milliseconds of Python code, with fewer requests, so that it still adds up to about two thirds of a CPU.

| 50 ms of Python, limit of 1 CPU | Muru, WSGI | gunicorn | uvicorn |
| --- | --- | --- | --- |
| Typical response (p50), one worker | 99 ms | 96 ms | 78 ms |
| Typical response (p50), four workers | 62 ms | 57 ms | 57 ms |
| 99 out of 100 responses (p99), one worker | 476 ms | 416 ms | 313 ms |
| 99 out of 100 responses (p99), four workers | 459 ms | 472 ms | 352 ms |

Having four workers still helped with the typical response, but it did nothing for the slowest ones. It only takes two of these requests at the same time to use up the whole allowance. With four workers, the container was being stopped in over a third of all the periods.

What you really want to know though is what happens to everyone else. So the last test was 1 millisecond requests, with 2 out of every 100 of them needing 50 milliseconds instead. These figures are for the quick requests only, with four workers.

| Quick requests, four workers | Muru, WSGI | gunicorn | uvicorn |
| --- | --- | --- | --- |
| Typical response (p50), one core | 2.4 ms | 2.2 ms | 1.8 ms |
| Typical response (p50), limit of 1 CPU | 1.4 ms | 1.4 ms | 1.3 ms |
| 19 out of 20 responses (p95), one core | 11 ms | 16 ms | 36 ms |
| 19 out of 20 responses (p95), limit of 1 CPU | 25 ms | 73 ms | 26 ms |

The typical request is quicker with the limit, the same as before. For Muru and gunicorn though, the slower ones got a lot worse. These are requests which need 1 millisecond, and with Muru, 1 in 20 of them took 25 milliseconds or more.

With a real core, a slow request and a quick one share it, and the quick one still gets its turn. With a limit, once the slow requests have used up the allowance, it doesn't matter that the quick one only wanted a millisecond. Everything has been stopped, and it waits along with the rest. Muru can't do anything clever here either. The edge knows which workers are free, but the edge is in the container as well, so it has been stopped too.

I don't have a good explanation for why uvicorn went the other way. It only did this test twice, and whether you get caught depends a lot on when the slow requests happen to arrive, so I wouldn't make too much of it.

## The average doesn't show it

In all of these tests the container was using somewhere around two thirds of its limit. If you were looking at that on a graph, you would say it had plenty of room to spare. Meanwhile, in the last two of them, it was being stopped several times a second.

The kernel does keep count. This is from the `cpu.stat` file, which is next to `cpu.max`, after 30 seconds of the 50 millisecond requests with four gunicorn workers.

```
$ grep nr_ /sys/fs/cgroup/cpu.stat
nr_periods 298
nr_throttled 128
nr_bursts 0
```

There were 298 periods, and in 128 of them, or 43 percent, the allowance ran out. The average CPU usage over the same time was 68 percent.

If you have an application running with a CPU limit and there are slow responses which you can't explain, this is the first place I would look. It works for any server, as it has nothing to do with the server. Muru also reads the file for you, and will show how often the container has been stopped in the output of `muructl status` and in its metrics, as described in [the documentation](https://docs.muruhq.dev/en/latest/howto/containers.html#a-cpu-quota-that-stops-the-container).

## Running flat out

When there are more requests than the container can handle, the allowance runs out in nearly every period. This is what each server could do for the "hello world" application with a limit of 1 CPU.

| Limit of 1 CPU, requests per second | One worker | Four workers |
| --- | --- | --- |
| Muru, WSGI | 13,400 | 11,800 |
| gunicorn | 3,900 | 3,500 |
| Granian, WSGI | 34,400 | 30,400 |
| Muru, ASGI | 12,300 | 9,400 |
| uvicorn | 28,200 | 26,100 |
| Granian, ASGI | 39,500 | 30,500 |

This is where the CPU that Muru spends on having an edge process does hurt. With only the one CPU to work with, uvicorn and Granian could handle two to three times as many requests. If you are running lots of small containers which each do very little for every request, that is a real cost. Once a request runs 5 milliseconds of Python code it goes away again, with all of the servers handling somewhere between 175 and 195 requests per second.

It is also the one case where having more workers was worse for everyone. There isn't any more CPU to be had, so all the extra workers do is get in each other's way.

The one that surprised me was gunicorn. With no limit, but kept to a single core, one gunicorn worker handled 7,100 requests per second, which is nearly twice what it could do with a limit of 1 CPU. In the post on [running out of cores](/posts/2027/01/muru-running-out-of-cores/) I guessed that gunicorn does worse when its threads are spread over more cores, because of the GIL being handed from one to another. This doesn't prove it, but it does fit. A container with a limit of 1 CPU has the threads spread out, with none of the benefit of extra cores.

## One process or more

A common recommendation for Kubernetes is to run a single process in each container, and have more containers if you need them. For uvicorn there is a good reason for that. One uvicorn process has one busy thread, so with a limit of 1 CPU it is next to impossible for it to be stopped. In these tests it hardly ever was.

You can see from the first table what you give up for it though. For quick requests, one uvicorn process took three times as long as four of them did under the same limit, since all it can do is work through them one at a time. In the test with the mix of quick and slow requests, having four workers was better as well, for all three servers.

So for a limit of 1 CPU, I would be trying more than one worker, provided that you have the memory for them. I only tested one and four, so the best number for you may well be something in between. Muru will actually warn you if you have more workers than the limit allows CPUs for. After seeing these results, I think that warning is a bit too blunt. It is right when the container is flat out, but you shouldn't be running it that way to start with.

There is a catch, which is that all of this relies on there being idle cores on the machine for the container to borrow. I had six of them with nothing else running. On a busy node in a cluster, you would be sharing them with everyone else, and there may not be anything spare at the moment you want it.

## Do you need a limit?

It is also worth asking what the limit is there for. In Kubernetes, the CPU [request and the limit](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) do different things. The request is used to decide which node has room for the container, and how to share out the CPU when there isn't enough of it. It never stops a container from using CPU that no one else wants. Only the limit does that.

Because of this, some people set the request and leave out the limit for CPU. You then don't get stopped for no good reason, but how fast your application runs can change with what else is on the same node, and a badly behaved container can use up everything that is spare. If you really do want something like a smaller machine, Kubernetes can be set up to [give a container whole cores of its own](https://kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/), but that has to be done by whoever runs the cluster.

I am not going to tell you which one is right, as that depends on who you are sharing the cluster with. If you do have a limit, keep an eye on `nr_throttled`, and not just the average.

## How this was measured

This was done on the same machine as the rest of the series, with the limit being set directly through the same `cpu.max` setting that a container uses, rather than by running everything in Kubernetes. Muru was run using `muructl serve`, which is what you would use in a container. The response times for the 5 and 50 millisecond requests are each from a single run of between 30 and 80 seconds. The ones for the mix of requests are the average of two runs, and the "hello world" figures are the median of three. Every server was sent the same requests at the same moments.

## What's next

That is the last of the posts about what the numbers mean. So far I have mostly treated a server as something which either has CPU left or it doesn't. The more interesting problem is when there are workers sitting around with nothing to do, and your request is still stuck waiting behind someone else's. In the next post I will look at how that comes about, and all it takes is for two requests in every hundred to be slow.
