---
title: "Muru: what a proxy changes"
description: "Newer versions of nginx keep connections to your server open by default. It more than doubles the benchmark figure for uvicorn, and makes slow responses slower."
date: 2027-01-23
tags: ["python", "muru", "wsgi", "asgi", "nginx"]
draft: true
---

If you upgrade nginx to version 1.30, the response times of your Python web application may get worse, without you having changed a single line of configuration.

That is because of a change in what nginx does by default. It is one which most people would call an improvement, and for some things it is. It just also changes which of your workers gets each request.

## Keeping connections open

When nginx passes a request on to your server, it needs a connection to send it over. For most of its history, unless you told it otherwise, nginx would open a new connection for each request and close it afterwards. To have it keep connections open and use them again, you had to add this to your configuration:

```nginx
upstream app {
    server unix:/run/app.sock;
    keepalive 32;
}

server {
    location / {
        proxy_pass http://app;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

It is easy to miss, as it takes all three settings before it does anything. The example nginx configurations in the documentation for [gunicorn](https://gunicorn.org/deploy/) and [uvicorn](https://uvicorn.dev/deployment/) don't do it.

From version 1.29.7, which came out in March of 2026, [keeping connections open is the default](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#keepalive). The first stable release to have it was 1.30.

Whether you will notice depends on what else is in your configuration. If you started from the gunicorn example, then upgrading nginx will turn it on for you. If you started from the uvicorn one it won't, as that sets the `Connection` header itself in order to support WebSockets, and for any other request it tells the server to close the connection. I tried both and that is what happens.

It is easy to see why they would change it. I ran the "hello world" benchmark against nginx 1.30.9, using a Unix socket to talk to the server, both with the new default and with it turned off.

| Requests per second | New connection each time | Connections kept open |
| --- | --- | --- |
| uvicorn | 41,300 | 103,600 |
| gunicorn | 11,000 | 18,300 |

That is two and a half times as many for uvicorn, from one setting. If you were tuning your setup with a benchmark, you would turn it on and be very pleased with yourself.

## The other half of it

Here are the same two arrangements, but using the test from the last few posts. Most requests are quick, 2 in every 100 are slow, and these are the response times for the quick ones. There are four workers.

| 9 out of 10 quick requests within (p90) | Using the CPU, half load | Using the CPU, three quarters load | Waiting, three quarters load |
| --- | --- | --- | --- |
| uvicorn, new connection each time | 2.6 ms | 16 ms | 32 ms |
| uvicorn, connections kept open | 7.6 ms | 51 ms | 37 ms |
| gunicorn, new connection each time | 2.8 ms | 15 ms | 356 ms |
| gunicorn, connections kept open | 9.8 ms | 40 ms | 179 ms |

For requests which use the CPU, keeping the connections open made the p90 about three times worse for both of them. The one place it helped was gunicorn with requests that wait, and that was starting from a very bad place.

If all you had was the first table, you wouldn't know that any of this had happened.

## An idle connection isn't an idle worker

I have written about [how the kernel shares out connections](/posts/2027/01/muru-letting-the-kernel-choose/) already. When requests use the CPU, uvicorn does quite well, because a worker which is busy running your code can't accept another connection. The connection goes to a worker which is free.

That only works if there is a new connection for each request. A connection belongs to whichever worker accepted it, for as long as it stays open. When nginx uses it again for another request, that request goes to the same worker, and no one gets to have a say in whether it is a good idea.

What nginx does is take the connection which was most recently put back in the pool. All it knows about that connection is that there isn't a request on it right now. It doesn't know that there is a worker on the other end of it, or that the worker has a lot of other connections, one of which it could be busy with.

There were a lot of them too. At three quarters load, each uvicorn worker had somewhere between 20 and 30 connections open. As it can only run one piece of Python code at a time, when it is busy with a request from one of them, the others all still look like they are free to nginx.

It doesn't help that nginx has a number of worker processes of its own (six in this case), and each has a separate pool. So even if nginx did try to keep track of which connections went to the same place, each one would only know about its own.

The result is that for uvicorn at half load, about half of the requests were given to a worker which had more to do than another one. When there was a new connection each time, it was 1 in 10.

## Why it helped gunicorn

When requests are waiting on something, the race to accept a connection doesn't work very well. The same worker keeps winning, no matter how much it already has to do. With gunicorn that means requests pile up in one worker, waiting for a thread.

If connections are kept open then most requests aren't part of that race. They go to whichever worker the connection happens to belong to, and since those are spread around a bit more, so are the requests. It is still a poor way of doing it. It is just that picking a worker more or less at random is better than picking the wrong one every time.

It isn't always better though. For Granian with ASGI, which I covered in [the last post](/posts/2027/01/muru-too-quick-to-accept/), the same test went from 54 milliseconds with new connections to 344 with them kept open.

## Getting both

You don't have to choose between the two. Also from the last post, you can run a separate copy of the server for each worker, each with its own socket, and tell nginx to use the one with the fewest requests.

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

What makes this work is that nginx picks the server first, and only then looks for a connection to it which it can use. In deciding which has the fewest connections, it only counts those which have a request on them. So keeping connections open no longer has any influence on which worker gets the request.

| 9 out of 10 quick requests within (p90) | Using the CPU, half load | Using the CPU, three quarters load | Waiting, three quarters load |
| --- | --- | --- | --- |
| uvicorn, one socket | 7.6 ms | 51 ms | 37 ms |
| uvicorn, a socket each | 2.2 ms | 15 ms | 34 ms |
| gunicorn, one socket | 9.8 ms | 40 ms | 179 ms |
| gunicorn, a socket each | 2.0 ms | 12 ms | 42 ms |

These are all with connections being kept open. For gunicorn especially, it is a big improvement on every other way I have tried of running it, and there were no settings to work out.

If that is more than you want to take on, there are a couple of simpler things you can do. One is to go back to how it was, which since version 1.29.7 you can do by adding `keepalive 0` to the `upstream` section. (Older versions will refuse to start if you use that, but they don't need it.) You give up some requests per second, but if your requests do any real work, you are unlikely to ever see the difference. In [the first post](/posts/2027/01/muru-the-benchmark-chart/), once each request had 5 milliseconds of Python code to run, uvicorn handled the same number of requests either way.

The other is only for gunicorn, and is to set `--worker-connections` to the number of threads, as I described in [the one on slow requests](/posts/2027/01/muru-two-slow-requests-in-a-hundred/). When you do that gunicorn closes each connection after one request, so there is nothing for nginx to keep. With nginx set to keep connections open, that gave me 18 milliseconds for requests which use the CPU and 55 for those which wait, both at three quarters load.

## It isn't only nginx

I have used nginx for this because it is what most people would use, but nothing about it is special. Anything which sits in front of a server with more than one worker, and keeps connections to it open, can have the same problem. That could be another proxy, a load balancer from a cloud provider, or the ingress for a Kubernetes cluster. They all see one address, and have no way to tell that there are a number of workers behind it.

If you are using Kubernetes, that is one argument for having a single worker in each pod, and more pods. The thing doing the balancing can then see all of them. It still has to be something which looks at how many requests each one has, rather than taking turns.

## When Muru is behind nginx

You can put Muru behind nginx as well, and there are good reasons that you might have to. These are the results for Muru with nginx 1.30 and its new default, alongside those from the last post, where there was a new connection for every request.

| 9 out of 10 quick requests within (p90) | Using the CPU, half load | Using the CPU, three quarters load | Waiting, three quarters load |
| --- | --- | --- | --- |
| Muru ASGI, new connection each time | 2.3 ms | 11 ms | 33 ms |
| Muru ASGI, connections kept open | 2.2 ms | 9.5 ms | 34 ms |
| Muru WSGI, new connection each time | 1.6 ms | 6.4 ms | 38 ms |
| Muru WSGI, connections kept open | 1.5 ms | 6.3 ms | 37 ms |

It makes no difference. The connections from nginx go to the edge and not to a worker, and the edge decides where each request goes when it arrives. It doesn't care which connection it came in on. You can use whichever nginx settings are the fastest, and an upgrade to nginx isn't going to change how your requests are shared out.

That does mean every request is going through two proxies, which isn't free. If the only reason you have nginx is because your server needed something in front of it, then with Muru you can leave it out.

## How this was measured

This is the same machine as for the other posts, with nginx and the server sharing six cores. The response times are the middle one of three runs of 12 seconds each. The exception is gunicorn with `--worker-connections` set, which is the average of two runs of 20 seconds, and was with nginx 1.28.3 configured to keep connections open. Everything else in this post was using nginx 1.30.9, except for the results which came from the last post, where it was also 1.28.3. The requests per second are from two runs of 4 seconds, using 64 connections.

To be sure that it was the default which mattered, and not something else that had changed in nginx, I also ran gunicorn on both versions with a new connection for each request. The results were about the same for requests which use the CPU. For requests which wait they varied a lot from one run to the next on both of them, from 198 to 392 milliseconds.

## What's next

Everything so far has been about which worker gets a request. The next post is about something which happens before there is a request at all, which is the cost of setting up an HTTPS connection, and what it does to all of those "hello world" numbers.
