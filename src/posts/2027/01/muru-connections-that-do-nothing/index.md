---
title: "Muru: connections that do nothing"
description: "A web server can be full while it has almost nothing to do. What idle browsers, connections which never send a request, and event streams do to each server."
date: 2027-01-30
tags: ["python", "muru", "wsgi", "asgi"]
draft: true
---

When you load a web page and sit there reading it, your browser doesn't close the connection to the server. It keeps it open in case you click on something, as making a new one takes time. Chrome will hold on to a connection it isn't using for [up to 5 minutes](https://chromium.googlesource.com/chromium/src/+/main/net/socket/client_socket_pool.cc), unless the server closes it first.

So a busy site has a lot of connections open where nothing is happening. You would think that these don't matter, as there is no work to be done for them. Whether that is true depends on what the server is counting.

## How many are there?

Most servers get tired of waiting eventually. I made a connection to each of them, sent it one request, and then waited to see how long it was before the server hung up. I also tried connecting and never sending anything at all, which will matter later on.

| Closes the connection after | Idle since the last request | Never sent anything |
| --- | --- | --- |
| gunicorn | 2 seconds | 7 seconds |
| uvicorn | 5 seconds | still open after 100 |
| Muru | 20 seconds | 20 seconds |
| Granian 2.8 | 30 seconds | still open after 100 |
| Granian 3.0 | 30 seconds | 30 seconds |

These are all defaults, and there is nothing wrong with any of them. Being quick about it means fewer connections to look after, and being slow means that more people get to use the one they already have.

That is for HTTP/1.1. Browsers will use HTTP/2 over HTTPS if the server can do it, and there Muru and Granian don't hang up at all. Both still had an idle connection open after 90 seconds, when I stopped waiting. How long it lasts is then up to the browser, and when I tried it with Chrome, it closed the connection itself after about a minute. All of the tests in this post use HTTP/1.1.

To know how many will be open, it is the same sum as for threads in [the last post](/posts/2027/01/muru-threads-that-wait-loops-that-compute/). Multiply how many people arrive each second by how many seconds each connection stays open. With 60 people arriving each second, gunicorn has 120 idle connections and Granian has 1,800.

## Full, with nothing to do

I tried exactly that. For a minute, 60 people arrived each second, and each made a single request which needed 1 millisecond of work. They then left their connection open, as a browser would. Each server had four workers, and this used about 2% of the CPU available to it.

| 60 people per second, for a minute | Typical response (p50) | 9 out of 10 were within (p90) | Gave up after 30 seconds |
| --- | --- | --- | --- |
| Muru, WSGI | 2.2 ms | 2.5 ms | none |
| Muru, ASGI | 2.4 ms | 2.6 ms | none |
| gunicorn | 2.4 ms | 2.6 ms | none |
| uvicorn | 2.2 ms | 2.3 ms | none |
| Granian 2.8, WSGI | 12,705 ms | 26,074 ms | 528 of 3,600 |
| Granian 2.8, ASGI | 12,972 ms | 26,410 ms | 528 of 3,600 |
| Granian 3.0, WSGI | 2.1 ms | 2.3 ms | none |
| Granian 3.0, ASGI | 2.3 ms | 2.4 ms | none |

The times are only for the people who did get an answer. The two versions of Granian are there because they could hardly be more different.

Granian 2.8 has a limit on how many connections each worker will take, which with four workers is 256 each unless you change it. That is 1,024 in total, and an idle connection counts the same as a busy one. As each is kept for 30 seconds, only about 34 new people can be let in each second. It doesn't matter how fast your code is, or how many cores you have. Everyone else waits outside, for a server which is doing nothing.

When I started writing this series that was going to be the main point of this post. Then on 29 December, [version 3.0 of Granian](https://github.com/emmett-framework/granian/releases/tag/v3.0.0) was released, and the limit now counts requests rather than connections. As the table shows, that is all it took. It had about 1,800 connections open by the end and took no notice of them. So if browsers connect directly to Granian, with nothing in front of it, this is a good reason to upgrade.

If you can't upgrade yet, set `--backpressure` to more than the number of connections you expect each worker to have. Setting it to 1,024 was enough to fix it in another test, where there were about 2,000 idle connections. What you must not do is follow my advice from [the post on Granian and nginx](/posts/2027/01/muru-too-quick-to-accept/), where I set it to 4. With nginx making a new connection for each request, that was a good thing to do. With browsers connecting directly, it leaves you with room for 16 people, and when I tried it, 9 out of 10 requests were never answered. In version 3.0 the same setting limits something else, so the advice doesn't apply there at all.

## Browsers which say nothing

Everyone in that test at least asked for something before going idle. It turns out that browsers don't always do that.

I wrote a small server that does nothing but log what connects to it, and visited it with Chrome. The page was a single line of text with no images, style sheets or scripts. This is what the server saw, with the time in seconds.

```
1.37 connection 1 opened
1.37 connection 1 asked for /
1.38 connection 2 opened
1.41 connection 1 asked for /favicon.ico
```

There is a second connection there, opened about a hundredth of a second after the first and before the page had been returned. Chrome is guessing that it will need another one for whatever is on the page. When the page did have images and a style sheet, it was right, and the connection was used straight away. This time there was nothing else to fetch, so it was left there. It was still open, with nothing ever having been sent on it, when I closed the browser 40 seconds later.

For most servers that is just one more idle connection. For gunicorn it isn't. When a gunicorn worker which uses threads accepts a connection, it hands it to one of the threads straight away, on the assumption that a request is about to arrive. The thread waits up to 5 seconds for one. Only then does it give up, and leave the connection for the main thread to watch.

So a browser which says nothing takes one of your threads for 5 seconds. I started gunicorn with one worker and four threads, and had four copies of Chrome open that one line page at the same time. They all got their page within 17 milliseconds. Then I asked for the page once more, as the next visitor would.

```
next visitor: 4.972702s
```

It was nearly 5 seconds before anything answered. With three copies of Chrome instead of four, it was less than a millisecond.

This is what it looks like for four workers, so 16 threads. There were 100 quick requests per second, which is nothing much, and beside them a few connections which never sent anything.

| gunicorn, silent connections per second | Typical response (p50) | 9 out of 10 were within (p90) |
| --- | --- | --- |
| None | 1.5 ms | 1.8 ms |
| 2 | 1.8 ms | 1,495 ms |
| 4 | 1,663 ms | 6,020 ms |
| 8 | 4,911 ms | 9,959 ms |

At 4 per second, and 5 seconds for each, you need 20 threads just to wait for people who have nothing to say. There were only 16. None of the other servers were affected, with p90 staying at around 2 milliseconds even at 8 per second. They all wait for something to arrive before finding anyone to deal with it.

It isn't a new problem, and it has been worse. Someone [reported it to the gunicorn project](https://github.com/benoitc/gunicorn/issues/2917) in January 2023, having seen threads stuck like this for hours. It was fixed, then it came back when that code was rewritten for version 24, and the 5 second limit was [added in February](https://github.com/benoitc/gunicorn/pull/3519) of last year. If you are using a version of 24 or 25 from before that, there is no limit.

To be fair, gunicorn has always told people to run it behind a proxy like nginx, and this is a good example of why. I ran the same test that way, and there was no sign of the problem. nginx doesn't connect to gunicorn until it has a request to give it.

## Muru counts them too

The reason Muru did well in all of this isn't anything special. The connections are all held by the edge process, and none of the workers know that they exist. A worker only finds out about someone when there is a request to be handled.

The edge does have a limit on connections though, and it counts the idle ones, the same as Granian used to. The difference is that the limit is 65,536. With each kept open for 20 seconds, you would need over 3,000 new people arriving every second to reach it. With HTTP/2, and browsers which hold on for a minute, it is more like 1,000.

I wanted to know what would happen if you did, so I turned it down to 1,024, and ran a test which leaves around 2,200 connections idle. Muru refused 44% of the requests with a 503. It was at least quick about it, and the requests which did get in were as fast as ever, but it was turning people away to protect connections that no one was using. What it should do is close the one which has been idle the longest and give the place to someone new. That was in the design from the beginning, and is [still on my list](https://github.com/muruhq/muru/issues/154), along with [closing idle HTTP/2 connections](https://github.com/muruhq/muru/issues/156). Until then, don't set `max_connections` low thinking that it limits how much work gets done.

## Requests which never end

There is another kind of connection where not much happens, and this one does have a request on it. With an event stream, the browser makes a request and the server never finishes answering it. It sends a bit more each time there is something new to say. A WebSocket is much the same. It could be open for hours and have one message each minute.

For WSGI, that is a thread gone for as long as it is open. I gave each server four workers with four threads, opened 12 streams, and sent quick requests beside them.

| 12 streams open, 16 threads | Typical response (p50) | 9 out of 10 were within (p90) |
| --- | --- | --- |
| Muru, WSGI | 1.6 ms | 1.9 ms |
| gunicorn | 1.9 ms | 6,870 ms |
| Granian 2.8, WSGI | 1.9 ms | 5,585 ms |
| Granian 3.0, WSGI | 1.8 ms | 5,614 ms |

There were still four threads free, so it should have been fine. For gunicorn and Granian, the streams weren't spread out evenly, and some of the workers had all of their threads taken. The kernel kept on giving them new connections, as it has no way of knowing. Those requests waited until a stream finished, and it was only seconds because my streams ended after 12 of them.

Muru knows which workers have a thread free, so it did better. That only goes so far. With 16 streams it had no threads left either, and most of the requests waited for seconds, with 4 out of 10 of them getting a 503. No server can save you from having 16 threads and 16 people who never leave.

This is what ASGI is for. With 1,200 streams open, uvicorn and Granian 3.0 were still answering quick requests in 1.4 milliseconds, as neither of them has a limit by default which the streams could use up. (Granian 2.8 does, and the typical response took nearly 5 seconds.)

Muru does have one. It counts requests, and a stream is a request, so each one takes a place until it ends. The setting is `concurrency`, and the default for ASGI is 1,000 for each worker. When I lowered it to 256, which is 1,024 places in all, 1,200 streams took every one of them. The streams which didn't fit were refused, and the ordinary requests waited for 5 seconds and were then refused as well.

You could raise the limit for everything, but then it no longer means much for the ordinary requests, which only ever need a few places each. It is better not to have the two sharing a limit. In Muru you can give the streams a worker group, with a `concurrency` of its own.

```toml
[tool.muru]
entrypoint = "shop.asgi:application"
processes = 4
concurrency = 256

[tool.muru.groups.streams]
paths = ["/events"]
processes = 1
concurrency = 5000
```

Now the number of people who can be connected is one setting, and how many short requests a worker takes on at once is another. I ran it like this with 4,000 streams open, all of them in the one extra process. None of the streams were refused, and 9 out of 10 quick requests were within 1.5 milliseconds (p90). The same works for WebSockets, so long as they have a path of their own.

## Giving the thread back

That is for when the whole application is ASGI. If it is mostly WSGI, what I would do in Muru is to hand the streams over to the event loop.

```python
async def events(scope, receive, send):
    await send({"type": "http.response.start", "status": 200,
                "headers": [(b"content-type", b"text/event-stream")]})
    while True:
        message = await next_message()
        await send({"type": "http.response.body",
                    "body": f"data: {message}\n\n".encode(),
                    "more_body": True})

def application(environ, start_response):
    if environ["PATH_INFO"] == "/events":
        return environ["muru.wsgi_to_asgi"].handoff(events)
    return site(environ, start_response)
```

You need to set `handoff = "asgi"` for this to be allowed, and there is more about how it works in the post on [using WSGI and ASGI together](/posts/2026/11/muru-wsgi-and-asgi-together/). The thread is only needed for as long as it takes to hand the request over. It also means that the streams are no longer being counted against the threads.

With the same 16 threads, I opened 2,000 streams this way, and 9 out of 10 quick requests beside them were within 1.4 milliseconds (p90).

## Events which arrive late

There is one more thing to watch for. A stream might do nearly nothing, but when it does have something to send, you want it sent straight away.

Here there were 2,000 streams, each being sent an event once a second. The same workers were also handling ordinary requests at three quarters load, where each uses the CPU for a millisecond and 2 in every 100 take 50 milliseconds more. For the ASGI servers, those were being run in threads so that they wouldn't block the event loop.

| | 99 out of 100 events were no later than (p99) |
| --- | --- |
| uvicorn | 61 ms |
| Muru, ASGI | 70 ms |
| Granian 3.0, ASGI | 133 ms |
| Granian 2.8, ASGI | 136 ms |
| Muru, WSGI, streams handed over | 95 ms |
| Muru, WSGI, streams in their own worker group | 1.7 ms |

It is the GIL again. Even with the requests using threads, the event loop needs a turn before it can send anything, and it has to wait behind them to get one. Handing over the streams doesn't help with that, as the event loop is in the same process.

The last row is where a worker group helps for a second time. This one was for the WSGI application, with the streams still being handed over, but in a process which never sees any of the requests which use the CPU.

One process was enough to hold all 2,000 of them. It is one more process than the others had, but since it was hardly doing anything, I think that is a good use of it. A tenth of a second might not matter to you for a notification. For someone typing in a shared document, or anything with a cursor moving around, it would.

## What each one costs

If a connection isn't taking a thread or a place, then all it costs you is memory. This is how much each server grew by for every connection it was holding.

| Memory per connection | Idle | Event stream |
| --- | --- | --- |
| gunicorn | 4 KB | needs a thread |
| uvicorn | 8 KB | 10 KB |
| Granian 3.0 | 9 KB | 17 KB |
| Granian 2.8 | 20 KB | 27 KB |
| Muru | 16 KB | 64 KB |

Muru is the most expensive for streams by some way. The reason is that there are two of everything. The edge has a connection to the browser and another to the worker, with buffers for each, and then the worker has its end of it as well. For 10,000 streams that is about 640MB, where uvicorn needs 100MB.

It does keep working. In an earlier test I went up to 40,000 streams with four workers, and events were still arriving within 1.6 milliseconds (p99), when the workers had nothing else to do. If all you want is to hold as many streams as you can on a small machine, though, uvicorn does it for a lot less.

## What a proxy hides

Most people have nginx or a load balancer in front, and may never see the first half of this post. The proxy holds all the idle connections, and the server only sees the ones which have a request on them. When I put nginx in front of Granian 2.8 and sent it those same 60 people per second, everything was back to about 2 milliseconds.

The connections haven't gone away, they are just someone else's to count. For nginx the setting is [`worker_connections`](https://nginx.org/en/docs/ngx_core_module.html#worker_connections), which is 512 for each worker process unless your configuration says otherwise, and it includes the ones to your application as well as those from browsers. Something in front of your application has to be good at doing nothing for thousands of people at once. It is only a matter of knowing which part it is.

A proxy doesn't help with streams. Each of those is a request, so it goes all the way through, and takes a thread or a place at the other end just as before.

So if you use gunicorn, put something in front of it. If you use Granian directly, upgrade to 3.0. If you have streams, don't let them near a WSGI thread, and with Muru, give them a worker group. And if your server is slow while the CPU is idle, count the connections before you go looking at your code.

## How this was measured

It is the same machine as for the previous posts, with the server having six of the eight cores and four workers. The results with 60 people per second are from one run of a minute. The silent connections are also one run each, of 10 seconds, as are the quick requests beside open streams, which were for 6 seconds. The ones for late events are the middle one of three runs of 12 seconds, and Granian moved around the most in those, from 98 to 153 milliseconds for version 2.8. Memory was measured with 3,000 idle connections and 10,000 streams, with the limits and timeouts raised where a server needed it.

The versions were Muru 0.1.0a50, gunicorn 27.0.1, uvicorn 0.56.0 and Granian 2.8.10 and 3.0.0, on Python 3.15.3. The browser was Chrome 128. It only opened the extra connection when using an ordinary profile, and not in a private window.

## What's next

In all of these the server had hardly any work to do. The next few posts are about the opposite, which is what happens when there is more of it than the server can manage. It starts with how a server can be flat out, with every worker busy, and not be answering anyone.
