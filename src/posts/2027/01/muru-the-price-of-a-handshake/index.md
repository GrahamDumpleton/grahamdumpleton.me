---
title: "Muru: the price of a handshake"
description: "When every visitor arrives on a new HTTPS connection, the gaps between Python web servers mostly go away. What costs so much, and why your certificate matters."
date: 2027-01-26
tags: ["python", "muru", "wsgi", "asgi", "nginx"]
draft: true
---

Most benchmarks of web servers don't use HTTPS. When they do, they usually open a small number of connections at the start, and then send all of their requests over those.

I am as guilty of this as anyone. In [the first post](/posts/2027/01/muru-the-benchmark-chart/) in this series, one of the tables was for servers handling HTTPS, but there were only ever 64 connections. People visiting your web site don't behave like that. Each one of them has to make a connection of their own, and before they can send a request, there is a handshake to get through.

## What is left of the lead

This is the same "hello world" application as in the first post, with four workers and the server having 5 cores. On the left, there is no HTTPS and nothing in front of any of them, and 64 connections are being used over and over again. On the right is HTTPS, with a new connection being made for every request. There gunicorn and uvicorn have nginx in front of them to look after HTTPS, as that is how they are meant to be run.

| Requests per second | No HTTPS, connections kept open | HTTPS, new connection each time |
| --- | --- | --- |
| Granian, WSGI | 194,900 | 14,000 or more |
| Granian, ASGI | 147,100 | 13,600 or more |
| uvicorn | 108,100 | 8,800 |
| Muru, ASGI | 58,600 | 12,700 |
| Muru, WSGI | 45,600 | 13,600 |
| gunicorn | 17,700 | 6,400 |

I say "or more" for Granian as it still had some CPU to spare. It was the program sending the requests which couldn't keep up, since it has to do its half of each handshake as well.

In the first column, the fastest is 11 times the slowest, and Granian handles more than four times as many WSGI requests as Muru does. In the second, most of that has gone. Muru ended up ahead of uvicorn, when it was well behind it to begin with.

None of them got faster of course. They were all given the same large amount of extra work to do, and compared to that, the differences between them no longer amount to much.

## It isn't the encryption

It is easy to assume that what makes HTTPS slow is having to encrypt everything. That was true a long time ago, but processors now have special instructions for doing it. With the 64 connections being kept open, so there was only encryption and hardly any handshakes, turning on HTTPS took about 5 percent off the requests per second for Muru, and 7 percent for Granian. (It was more like 30 percent for uvicorn when it did its own, but that was from 108,000 requests per second, where every little bit extra shows.)

What costs so much is the handshake at the start. The two sides have to agree on keys, and the server has to prove that it is who it says it is, by signing something with the private key for its certificate. This is how much CPU it took, over and above what a new connection takes without HTTPS.

| Doing the handshake | CPU time for each handshake |
| --- | --- |
| Granian | 0.18 milliseconds |
| Muru | 0.21 to 0.25 milliseconds |
| nginx | 0.45 to 0.50 milliseconds |
| uvicorn | 0.53 milliseconds |
| gunicorn | 0.95 milliseconds |

In the post on [what a request costs](/posts/2027/01/muru-what-a-request-costs/), the figure for handling a small request with Muru was between 79 and 100 microseconds, depending on whether it was ASGI or WSGI. The handshake costs more than twice as much again. For Granian it is more than six times as much.

Granian and Muru both use the same library for this, which is [rustls](https://github.com/rustls/rustls), where the others use OpenSSL. As for why gunicorn is so much worse than uvicorn, when both of them are using OpenSSL from Python, it is because gunicorn loads the certificate and private key from disk again for each connection. The others do it once when they start. It normally wouldn't matter, since hardly anyone runs gunicorn without something in front of it.

## Where the handshake is done

The amount of CPU isn't the only thing to think about. It also matters who is doing it.

For this I went back to the application from the post on [slow requests](/posts/2027/01/muru-two-slow-requests-in-a-hundred/), where most requests are quick but 2 in every 100 take 50 milliseconds. Each visitor makes two requests over one connection. This is how long it took them just to connect, before they had sent anything, at three quarters load.

| 9 out of 10 visitors had connected within (p90) | No HTTPS | HTTPS |
| --- | --- | --- |
| Muru | 0.17 ms | 0.5 ms |
| Granian | 0.17 ms | 0.5 ms |
| uvicorn | 0.17 ms | 19 ms |
| gunicorn | 0.17 ms | 17 ms |
| uvicorn or gunicorn, HTTPS done by nginx | | 0.6 ms |

Without HTTPS, connecting to any of them takes no time at all. It is the kernel which does that, and it will do it even if the server is busy.

A handshake is different, because it needs the server to take part. In uvicorn it runs on the event loop, the same as everything else. If that is busy with a slow request, the handshake has to wait for it to finish. With gunicorn it is done by one of the threads that run your code, and it has to compete with the others for the GIL. So a new visitor can be held up by someone else's slow request before they have even been able to ask for anything.

In Granian the handshake is done by Rust code which doesn't need the GIL. In Muru it is done in the edge, which is a different process to your application. With nginx it is a different process as well. None of them care what your Python code is doing at the time.

So if you are using uvicorn or gunicorn, this is a good reason to leave HTTPS to nginx, even if it does mean using more CPU in total.

## Coming back for another visit

There is a way of making the handshake shorter. After the first one, the server gives the browser a ticket, and the next time it connects, it can hand over the ticket and skip part of the handshake. This is called resuming a session.

The catch is that the ticket has to be given to someone who can read it. In my tests the client always tried to use the last ticket it was given. This is how often it worked, at half load.

| | Sessions resumed |
| --- | --- |
| Muru | 100% |
| nginx | 100% |
| Granian | 25% |
| uvicorn | 5% |
| gunicorn | none |

The problem is a familiar one. Granian and uvicorn have four worker processes, and each can only read the tickets that it handed out itself. For Granian, the kernel is giving connections evenly to each of the workers, so there is a 1 in 4 chance that you get the same one again. With more workers it would be even less. It is worse again for uvicorn, and my guess is that whichever worker gave you the last ticket is more likely to be busy, so a different one accepts the next connection. For gunicorn there is no chance at all, as it starts from scratch for every connection. Muru has the one edge process, and nginx was set up so that all of its processes share what they know.

That sounds like it should be a big win for Muru, so I measured how much CPU was being saved. It was 0.03 milliseconds for each handshake. After all of that, it hardly made a difference.

That changes when you use a different certificate.

## Not all certificates are the same

All of the results so far used a certificate with an ECDSA key, and a particular type of those called P-256. A lot of work has gone into making those fast. They aren't the only type that you might have though. This is the CPU used for one "hello world" request on a new connection, with each type of key.

| Type of key | Muru | nginx and uvicorn |
| --- | --- | --- |
| ECDSA, P-256 | 0.44 ms | 0.56 ms |
| ECDSA, P-384 | 0.91 ms | 0.82 ms |
| RSA, 2048 bits | 1.08 ms | 1.24 ms |
| RSA, 2048 bits, session resumed | 0.41 ms | 0.50 ms |

(These are a little higher than you would get from the other tables, as the server wasn't as busy when I measured them.)

An RSA key more than doubles the cost of the whole request, and that is with everything included, not just the handshake. It is a much bigger difference than there is between any of the servers. When a session is resumed the server doesn't have to sign anything, so it costs the same no matter what type of key you have. That is where being able to read the ticket pays off.

This matters more than it did until recently. If you get your certificates from Let's Encrypt using [Certbot](https://eff-certbot.readthedocs.io/en/stable/using.html#rsa-and-ecdsa-keys), it has been giving you P-256 keys by default for years. As of version 5.11.0, which came out in December of 2026, the default is P-384. The next time that your certificate is renewed, you will most likely be switched over to it.

I am not suggesting that you change it back. It was [done because of security advice](https://github.com/certbot/certbot/blob/main/certbot/CHANGELOG.md), and that is a better reason for choosing a type of key than how fast it is. It is only that if you see the CPU usage of your proxy go up after a certificate is renewed, and nothing else has changed, this could be why. If you still have an RSA key from a long time ago, then moving to P-384 will be an improvement, although not by as much as it would have been.

## Does any of it matter

A handshake which takes half a millisecond of CPU is a lot next to "hello world". It isn't a lot next to a request which has 20 milliseconds of Python code to run and a few database queries to make. For most sites, no one would notice if the handshake took twice as long.

Browsers also don't make a new connection for every request. They will use the same one for as long as you are looking around a site. The connections which are always new are things like webhooks, monitoring checks, scripts, and clients of an API which weren't written with much care. If you have a lot of those, handshakes could well be a good part of what your server is doing all day.

For anyone comparing web servers, I think there is a bit more to it. If you see one being ten times faster than another in a chart, ask how the requests got there. Real traffic would be somewhere between the two columns of the table I started with. The closer you are to the second one, the less it matters which server you choose.

Muru does come out of this one looking good. It has the advantage of using rustls, it does handshakes away from your Python code, and any visitor who has a ticket can use it. Granian was cheaper though, and if all you were after was the lowest cost for a handshake, it would be the one to pick.

## How this was measured

This was all on the same machine as the previous posts, with the server having 5 of the 8 cores. The certificates were self-signed, which makes no difference to the server. A real one would have more to send to the client, as it comes with the certificate of whoever issued it.

The results for requests per second, and the cost of a handshake, were the middle one of three runs of 10 seconds. The exceptions were gunicorn and uvicorn with nginx in the first table, which are the average of two runs of 8 seconds. The times for connecting were from three runs, and the ones with different types of keys from two runs of 6 seconds, at 2,500 requests per second. The versions were Muru 0.1.0a50, gunicorn 27.0.1, uvicorn 0.56.0, Granian 2.8.10 and nginx 1.28.3, on Python 3.15.3.

## What's next

That is the last of the posts about how a request gets to a worker. Next I will look at what happens when it is there, and at what WSGI and ASGI each run out of first, no matter which server you are using.
