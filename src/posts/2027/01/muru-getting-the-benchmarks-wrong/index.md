---
title: "Muru: getting the benchmarks wrong"
description: "The mistakes I made while benchmarking Python web servers, each of which gave a believable number, and what it took to notice that the number was wrong."
date: 2027-01-09
tags: ["python", "muru", "wsgi"]
draft: true
---

When a program has a bug you will often find out about it, as it crashes or gives you an answer which is obviously nonsense. When a benchmark has a bug, you get a number. It will look much the same as the number you would have got if you had done it properly, and you can put it in a chart and publish it.

I know this because I did it repeatedly. In the last post I covered [running out of cores](/posts/2027/01/muru-running-out-of-cores/), which is something that every benchmark run on a single machine has to deal with. This one is about the mistakes that were all my own. Some made Muru look better than it should and some made it look worse, and a few of them made it into the Muru documentation before I noticed.

## Counting requests that were never answered

The most basic thing a benchmark does is count how many requests were handled. I got that wrong.

One of the tests used an ASGI handler which takes 51 milliseconds, most of it waiting, with Muru told to give each worker no more than 8 requests at a time. The load generator reported 681 requests per second, so that is what I wrote down.

You can work out for yourself that it can't be right. With four workers taking 8 requests each, there can only be 32 being handled at any one time. If each of them takes 51 milliseconds, the most you could ever get through is about 627 per second.

The load generator had 2,048 connections open, and the server couldn't keep up with what it was being sent. When the 15 seconds were up, there were around two thousand requests still waiting for a response. The tool gave up on them, and then included them in the total. When I counted only the requests which had been answered, it was 546 per second.

It also counted an error response the same as a successful one. That didn't matter here, but it would have if the server had been turning away the requests it couldn't handle. For that same test it would have reported 3,432 requests per second, with a typical response time (p50) of 0.1 milliseconds. That looks fantastic, until you realise that only 547 of them were served, and the 0.1 milliseconds is how long it takes to say no.

The tool wasn't hiding any of this. The number of requests it had cut off, and the count for each status code, were both there in its report. I had just taken the figure labelled as requests per second and not looked at the rest.

## Visitors who never leave

Most load generators open a fixed number of connections when they start, and send every request over those same connections until the end. It is what you get by default from `oha`, `wrk` and `hey`, and it is how I did it as well.

Real visitors don't do that. They turn up, make a few requests, and go away again. To see if it made any difference, I sent each server the same requests at the same rate in two ways. In one, every visitor opened a connection, made two requests and closed it. In the other there were 256 connections, kept open for the whole test. In both cases 2 out of every 100 requests were slow ones, and the servers were at about three quarters of what they could handle.

| 9 out of 10 responses were within (p90) | Visitors come and go | Connections kept open |
| --- | --- | --- |
| Muru, WSGI | 6.3 ms | 6.3 ms |
| gunicorn | 8.2 ms | 97 ms |
| Granian, WSGI | 19 ms | 43 ms |
| Muru, ASGI | 5.5 ms | 16 ms |
| uvicorn | 8.7 ms | 117 ms |
| Granian, ASGI | 73 ms | 92 ms |

If I had only done the second one, I could have told you that Muru was fifteen times better than gunicorn. For visitors who come and go it is still ahead, but not by anything you would write home about.

The reason is that with the other servers, a connection belongs to whichever process accepted it. If that process is busy with a slow request, everything else on its connections has to wait, even if the other processes have nothing to do. When connections keep coming and going, there is a new chance to land on a process which isn't busy. Muru picks a worker for each request rather than each connection, so it shouldn't matter to it. For WSGI it made no difference. For ASGI the figure did go up, and I can only partly explain it. When a visitor makes two requests, the second isn't sent until the first has been answered, which helps to even out the load. When I had each visitor make just the one request, Muru's figure went up to 11 ms, without any connections being kept open.

So the usual way of running a benchmark favours Muru, and it would have been very easy to say nothing about it. How requests get shared between processes turned out to be one of the more interesting parts of all this, and I will be coming back to it later in the series.

## Not comparing the same thing

The first figures I put in the documentation for Muru were for `muructl run`. That is the command you use for development, and it keeps a record of every request so that you can look at them in the dashboard. No one should be using it in production. Running the "hello world" test on the current version, `muructl run` handles 23,000 WSGI requests per second. Deployed the way it is meant to be, the same application handles 45,600. I had gone to all that effort, and was underselling my own server.

Then there was the event loop. For ASGI there is a choice between the one which comes with Python and [uvloop](https://github.com/MagicStack/uvloop), which is faster. Both uvicorn and Granian will use uvloop if they find it is installed. It was installed, so they did. Muru only uses it when you tell it to, and I hadn't. The charts had Muru on one event loop and everyone else on another, and nothing said so.

When I first measured what that was costing Muru, uvloop gave it 38 percent more "hello world" requests per second. After a lot of other changes to Muru it is now only 4 percent, and for a handler which does some real work there is next to nothing in it. I could have saved myself the trouble by telling every server exactly what to use, instead of leaving it to whatever happened to be installed.

## The test program can be wrong too

To get visitors who come and go the way I wanted, I ended up with a load generator written just for these tests. That gave me a whole new program to have bugs in.

When it made an HTTPS connection, it was choosing a different method for exchanging keys than a web browser would. The one it chose takes a lot more CPU, and it added about 2 milliseconds to every new connection. It showed up the most with Muru and Granian, and no real visitor would ever have seen it.

It also had no way of telling me when it was running late. If a load generator is supposed to send a request at a particular moment, but is too busy and sends it 5 milliseconds afterwards, those 5 milliseconds have to go somewhere. In my case they were added to the response time, and the server got the blame. Now it reports how late it was, so I know when not to believe it.

Even the application was wrong. Many of the tests use a handler which runs 1 millisecond of Python code, which is really a loop that has been timed beforehand to work out how many times it needs to go around. The loop was adding up numbers, and Python gets slower at that as the numbers get bigger. I had timed it with a long run and used it for a short one, so my 1 millisecond was really only about 0.75.

## The wrong clock

This is the one I would never have guessed. After getting everything set up on my Linux machine, I left the full set of benchmarks running overnight. In the morning I had a complete set of results, every one of them looked sensible, and I had to throw them all away.

Programs ask what the time is a lot more often than you might think, and a web server will usually do it several times for every request. Normally that costs next to nothing, as Linux can read a counter in the processor. On some machines using this generation of Ryzen processor there is [a firmware bug](https://bugzilla.kernel.org/show_bug.cgi?id=216146) where that counter gets measured incorrectly after a restart. Linux notices that something is wrong with it, stops trusting it, and quietly switches over to a much slower clock.

The fix is to turn the machine off and leave it for a bit before turning it on again. Restarting it doesn't help, and a restart is what causes it. This is what it did to the "hello world" test.

| Requests per second | After a restart | After turning it off and on |
| --- | --- | --- |
| Muru, WSGI | 22,400 | 34,900 |
| Muru, ASGI | 20,400 | 27,900 |
| Granian, WSGI | 122,500 | 170,200 |
| Granian, ASGI | 91,800 | 121,300 |

These are from an earlier version of Muru, so they won't match what was in the previous posts. The point is that Muru lost over a third of its throughput because I had rebooted the computer instead of turning it off.

What makes it worse is that I had tried to be careful. Before starting the overnight run I rebooted the machine and repeated a set of tests, to be sure that it would give the same answers. It did, with the peaks all within a few percent of what they were before. They were just all wrong by the same amount, as it had been using the slow clock both times.

If you are benchmarking on Linux, it is worth a look at which clock you have.

```
$ cat /sys/devices/system/clocksource/clocksource0/current_clocksource
tsc
```

On a typical Intel or AMD machine you want that to say `tsc`. If it says `hpet`, don't bother with the benchmark until you have fixed it. The script I use to get the machine ready now prints a very large warning, in red.

## One slow process in a hundred

The standard advice is to run a benchmark a few times and see if you get the same answer. That is good advice, but it isn't enough.

About one in every hundred of the Python processes I started was slow. It ran exactly the same code as the others, but took up to twice as long to do it, and it stayed that way until it was shut down. I don't know what causes it. In one run it happened to one of the four uvicorn workers, and it would have made uvicorn look terrible for something that had nothing to do with uvicorn.

If you repeat the test without restarting the server, you are still using the same slow process. You will get the same wrong answer each time, and be all the more confident in it. So you need to restart the server between some of the runs as well. My scripts now compare the workers with each other, and tell me when one is a lot slower than the rest.

## Doing it on a Mac

The very first figures I had came from running everything on a Mac. Of all of these, it is probably the mistake that other people are most likely to make, since that is the computer a lot of us have in front of us.

When a number of processes are all waiting to accept connections, macOS tends to give most of them to the same process. With Granian running four workers and 256 connections, one worker ended up with over 200 of them. It was flat out while the other three sat there with very little to do, and the typical response time (p50) was a hundred times what I got for the same test on Linux, where each worker had around 60.

You could easily look at that and decide there is something badly wrong with Granian. There isn't, and no one is going to be deploying it on macOS anyway.

## Would you have noticed?

What bothers me about these is how few of them looked wrong. I found the wrong clock while I was looking into something else. The counting mistake was there from the start, and I only came across it when I began testing what happens when a server is sent more than it can handle. For 681 requests per second, all it needed was a bit of arithmetic, and I hadn't done it.

That is the one habit I would suggest to anyone doing this. Before you run the test, work out roughly what the answer should be. If you know how long a request takes and how many can be handled at once, you know the most that is possible. When the result is higher than that, or a lot lower, find out why before you do anything else with it. Be just as suspicious when the result is one you like.

I don't expect that I have found all of the mistakes either. The scripts I use are in the [Muru repository](https://github.com/muruhq/muru/tree/develop/bench/pages), and the documentation has a page on [benchmarking your own application](https://docs.muruhq.dev/en/latest/performance/benchmarking.html) with what I have learnt so far. If you can see something else I have got wrong, please tell me.

In the next post I will get back to Muru itself. It uses more CPU for each request than the other servers do when an application does nothing, and I want to go through where that goes, and when it is worth caring about.
