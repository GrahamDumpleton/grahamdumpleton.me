---
title: "Muru: running out of cores"
description: "Why four Muru workers handled hardly any more requests than one, how to tell when a benchmark is measuring the machine and not the server, and what you can still compare."
date: 2027-01-07
tags: ["python", "muru", "wsgi"]
draft: true
---

I finished up the post on [the benchmark chart](/posts/2027/01/muru-the-benchmark-chart/) with a result that doesn't look good for Muru. With one worker it handled 56,800 ASGI "hello world" requests per second. With four workers it handled 58,500. If you saw that in someone else's benchmark, you would likely conclude that Muru doesn't scale, and move on.

There is a reason for it though, and it is one which affects many of the benchmarks you will come across, not just this one.

## Adding more workers

Here are the full results for the three ASGI servers as I went from one worker to four. As before, the application does nothing except return a 14 byte response, and each server had 5 CPU cores to use.

| Requests per second | Muru | uvicorn | Granian |
| --- | --- | --- | --- |
| 1 worker | 56,800 | 27,600 | 75,800 |
| 2 workers | 60,200 | 55,800 | 131,300 |
| 3 workers | 60,200 | 81,900 | 143,200 |
| 4 workers | 58,500 | 108,000 | 144,800 |

Going by this, uvicorn is the one that scales. Four workers handled 3.9 times as many requests as one, which is about as good as you could hope for. Granian did well with a second worker, but not much better after that. Muru went nowhere.

Now look at how many of the 5 cores each of them was using while that was going on.

| CPU cores used, of 5 | Muru | uvicorn | Granian |
| --- | --- | --- | --- |
| 1 worker | 3.8 | 1.0 | 1.9 |
| 2 workers | 4.3 | 2.0 | 3.3 |
| 3 workers | 4.5 | 3.0 | 3.9 |
| 4 workers | 4.6 | 4.0 | 4.3 |

With just the one worker, Muru was already using 3.8 of the 5 cores. When I added three more workers, there was only a bit over one core left for all of them to share. They had next to nothing to run on. (Muru never gets to use quite all of the 5 cores, as there are always moments where the edge is waiting on a worker, or the other way around.)

A uvicorn worker is one thread, so it can only use one core. Four workers used four cores, and there was still one spare at the end. It scaled so well because each worker takes so little of the machine, and I stopped at four workers before it had a chance to run out.

Granian is in between. It ran into the same limit as Muru did, but because it needs less CPU for each request, it had handled a lot more of them by the time it got there.

## Giving it more cores

If it really is the machine holding Muru back, then giving the same four workers more cores should help. So I kept the number of workers at four, and changed how many cores the server was allowed to use.

| Four workers, requests per second | Muru | uvicorn |
| --- | --- | --- |
| 3 cores | 35,800 | 79,900 |
| 4 cores | 48,900 | 107,200 |
| 5 cores | 58,600 | 107,700 |
| 6 cores | 65,000 | 106,700 |

This time it is Muru which keeps going up, and uvicorn which stops. Once each of the uvicorn workers has a core to itself, any more are of no use to it.

These are the same servers, with the same application, on the same machine. From the first table you could write a post on how Muru doesn't scale, and from this one a post on how uvicorn doesn't. Neither would be true. A server gets faster for as long as it has both the workers and the cores to make use of, and stops when it runs out of either.

## More cores can make things worse

You would at least expect that giving a server more cores can't hurt. That turns out to be wrong as well. This is gunicorn doing the same test, with four workers of four threads each.

| Four workers, requests per second | gunicorn |
| --- | --- |
| 3 cores | 19,700 |
| 4 cores | 25,300 |
| 5 cores | 17,600 |
| 6 cores | 17,800 |

When I gave it a fifth core, it lost nearly a third of its throughput, and the CPU time needed for each request went up by over half.

I think this comes down to the GIL. The threads in a gunicorn worker have to take turns at running Python code. When there is a core for each worker, the threads of a worker tend to stay where they are. When there are cores to spare, they get spread out, and the GIL has to be handed from one core to another each time a different thread wants it. I haven't proven that is the cause, so take it as my best guess.

It does mean the gunicorn figures in my last post, which were all with 5 cores, may not be the best it can do. Had I happened to pick 4 cores instead of 5, it could have come out looking quite a bit better.

## What you can still compare

Once a server has used up most of the CPU, the number of requests per second is telling you about the machine as much as the server. What you can still compare is how much each server got done with the CPU it had.

With 6 cores, Muru handled about 12,000 requests per second for each core it was using. For uvicorn it was about 27,000. That is a real difference between them, and one I am not going to try and explain away. Muru uses more CPU to handle a request, and on a small machine being asked to handle a lot of very small requests, that is what will limit you. Where all that CPU goes, and what you get in return for it, is a post of its own.

It is also only a problem when requests do next to nothing. Using the handler which runs 5 milliseconds of Python code, going from one Muru ASGI worker to four took it from 193 requests per second to 768, which is four times as many. The edge process in front of the workers used less than a tenth of a core doing it. When it is your own code using the CPU, the workers are what matter, and adding more of them works the same way it does for any other server.

## Keeping everything apart

To be able to say any of this, you need to know which cores everything was running on. If you start up a server and a load generator on the same machine and leave it to the operating system, they will be fighting over the same CPU, and what you end up measuring is how well they share.

On Linux you can use `taskset` to restrict a process, and anything it starts, to specific CPUs.

```
$ taskset -c 0,2,4,6,8 uvicorn --workers 4 --loop uvloop app:application
```

The reason I skip every second one is that they aren't all real cores. This is part of what `lscpu` says about my machine.

```
$ lscpu -e=CPU,CORE
CPU CORE
  0    0
  1    0
  2    1
  3    1
  4    2
  5    2
```

CPUs 0 and 1 are the same core, which is able to run two threads at once by sharing its hardware between them. That can get you a bit more out of the core, but nothing like twice as much. Linux will tell you this machine has 16 CPUs, when there are only 8 cores. If you gave a server CPUs 0 to 3, you might think you had given it four cores, when it was really two.

You also need to keep an eye on the load generator, as it can run out of CPU just as easily as the server. When I ran Granian with four WSGI workers on 5 cores it handled 194,400 requests per second. On 6 cores it dropped to 170,100. Granian hadn't got slower. The machine only has 8 cores, so giving Granian another one meant taking it from the load generator, which then couldn't send requests fast enough to keep it busy. That second figure is a measurement of the load generator, and nothing in the result itself tells you so.

The easiest check is to have `top` running at the same time. If either the server or the load generator is using close to all the CPU it was given, you know which one you are measuring.

## Not all cores are the same

Even when you are careful, the result still belongs to the machine you ran it on. Before I moved to this machine I was running the benchmarks in a Linux virtual machine on a Mac mini with an M4 processor. With four workers, uvicorn handled 277,100 requests per second there, and Granian 223,800. On my Linux machine it is uvicorn with 108,000 and Granian with around 145,000. They have swapped places.

The two setups weren't identical, as the server had 6 CPUs on the Mac and 5 here, so I wouldn't read too much into the exact figures. My guess is that uvicorn gains more from having a really fast core, since it does everything in one thread. Either way, if two servers can change places by moving to a different computer, a chart from someone else's computer isn't going to tell you which will be faster on yours.

The M4 also has a mix of fast performance cores and slower efficiency cores, as do a lot of newer Intel processors. Which kind a process lands on will change the result, and macOS doesn't let you choose. That is one of the reasons I now use an older machine where all the cores are the same, and with the clock speed locked so that it doesn't vary with how hot it gets. It isn't fast, but it does give the same answer twice.

## Next time you see a chart

When you are looking at someone's benchmark, or running your own, the thing to ask is what ran out first. If the results stop improving as workers are added, that might be a problem with the server, or there may just not be any CPU left. The chart alone can't tell you which. If it doesn't say how many cores there were, and how many of them were being used, there isn't a lot you can safely conclude from it.

Running out of cores is only one of the ways a benchmark can mislead you. In the next post I will go through some of the others, all of which I know about because I got them wrong myself.
