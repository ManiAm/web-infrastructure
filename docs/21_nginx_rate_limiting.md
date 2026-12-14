# Nginx Rate Limiting

Rate limiting controls how many requests a client can make in a given period of time. It is one of the most important defenses a reverse proxy can provide — particularly against denial-of-service (DoS) attacks, brute-force login attempts, and misbehaving clients that flood your server with requests.

This guide focuses on **IP-based rate limiting**, which is the most common starting point. With IP-based rate limiting, Nginx tracks each client IP address independently. Every unique IP gets its own counter and its own rate allowance. If one IP exceeds the limit, **only that IP is affected** — all other clients continue to be served normally.

Nginx implements rate limiting using the [leaky bucket](https://en.wikipedia.org/wiki/Leaky_bucket) algorithm. Imagine a bucket with a small hole at the bottom: water (requests) pours in from the top, and leaks out at a fixed rate. If water comes in faster than it leaks out, the bucket fills up — and once it overflows, additional water (requests) is discarded. This model smooths out traffic bursts while enforcing an average rate.


## How It Works

Rate limiting in Nginx requires two directives that work together:

1. **`limit_req_zone`** — defines the rules (who to track, how much memory to use, what rate to allow).
2. **`limit_req`** — applies those rules to a specific location.

Think of it this way: `limit_req_zone` creates the speed limit sign, and `limit_req` decides which road to put it on.

### Step 1: Define the Rules with limit_req_zone

This directive goes in the top-level `http` block of your Nginx configuration. It tells Nginx **who** to track, **where** to store the counters, and **how fast** requests are allowed:

```nginx
limit_req_zone $binary_remote_addr zone=my_limit:10m rate=1r/s;
```

Here is what each part means:

| Part | What it does |
|---|---|
| `$binary_remote_addr` | Tracks each client by their IP address. Every unique IP gets its own counter. (The "binary" form is just a compact way to store the IP — it uses less memory than the text form `$remote_addr`.) |
| `zone=my_limit:10m` | Creates a named storage area called `my_limit` with 10 MB of memory. This is where Nginx keeps the counters. 10 MB is enough to track roughly 160,000 IP addresses. |
| `rate=1r/s` | Allows 1 request per second per IP. You can also use `r/m` for requests per minute — for example, `rate=30r/m` allows 30 requests per minute (which works out to 1 request every 2 seconds). |

> **Important — millisecond granularity:** A rate of `1r/s` does **not** mean "allow 1 request in each one-second window." Internally, Nginx tracks time in milliseconds, so `1r/s` really means "allow 1 request every 1,000 ms." If a client sends 2 requests 10 ms apart, the second one is excess — even though both fall within the same calendar second.

<img src="../pics/rate-limit.png" alt="Rate limiting with millisecond granularity" width="700">

By itself, `limit_req_zone` does nothing visible. It only defines the rules and allocates storage. You need `limit_req` to actually start enforcing those rules.

### Step 2: Apply the Rules with limit_req

Add this directive inside a `server` or `location` block to activate rate limiting for that path:

```nginx
location / {
    limit_req zone=my_limit;
}
```

Now every request to `/` is checked against the rate defined in the `my_limit` zone. If a client exceeds the limit, Nginx rejects the excess request.

**Default error code:** By default, rejected requests receive HTTP `503 Service Temporarily Unavailable`. This is misleading — it suggests the server is broken, not that the client sent too many requests. You can change it to the more accurate `429 Too Many Requests` by adding:

```nginx
limit_req_status 429;
```


## Handling Bursts

With the basic `limit_req zone=my_limit;`, **any** request that exceeds the rate is immediately rejected. This is very strict — in practice, short bursts of requests are completely normal (for example, a browser loading a page sends multiple requests at once for HTML, CSS, images, etc.).

Nginx provides two parameters to handle this more gracefully: `burst` and `nodelay`.

### burst — Queue Extra Requests Instead of Rejecting Them

The `burst` parameter gives clients a small buffer. Instead of rejecting excess requests outright, Nginx puts them in a queue and processes them one at a time at the configured rate:

```nginx
limit_req zone=my_limit burst=5;
```

Here is what happens when a client sends 10 requests at once with `rate=1r/s` and `burst=5`:

| Request | What happens |
|---|---|
| Request 1 | ✅ Processed immediately |
| Requests 2–6 | ⏳ Placed in the queue (5 burst slots) — processed one per second |
| Requests 7–10 | ❌ Rejected (queue is full) |

The queued requests all eventually succeed, but each one waits its turn. Request 2 waits ~1 second, request 3 waits ~2 seconds, and so on. Request 6 waits approximately 5 seconds before being processed. This smooths out traffic spikes, but clients experience **added latency** on the queued requests.

### nodelay — Process Burst Requests Immediately

If the added latency from queueing is unacceptable, add `nodelay`. This tells Nginx to forward all burst requests **immediately** — but they still consume burst slots:

```nginx
limit_req zone=my_limit burst=5 nodelay;
```

With the same 10 requests at once:

| Request | What happens |
|---|---|
| Requests 1–6 | ✅ All processed **immediately** (1 normal + 5 burst) |
| Requests 7–10 | ❌ Rejected (all burst slots occupied) |

The difference from plain `burst` is that requests 2–6 are served right away with no delay. However, the burst slots are now "spent" — they refill at the configured rate (1 per second). So after this burst, the client must wait about 5 seconds before all 5 burst slots are available again.

**This is the most common configuration in practice** — it absorbs short bursts at full speed while still enforcing the rate limit over time.

### Comparison

| Configuration | Excess requests | Added latency | Best for |
|---|---|---|---|
| `limit_req zone=my_limit;` | Rejected immediately | None (rejected, not queued) | Strict enforcement |
| `limit_req zone=my_limit burst=5;` | Queued, processed one per second | Yes (up to ~5 s) | Smoothing traffic spikes |
| `limit_req zone=my_limit burst=5 nodelay;` | Processed immediately | None (served right away) | Absorbing short bursts (most common) |


## Example

This example sets up Nginx with rate limiting so you can observe request rejection, burst queueing, and nodelay behavior.

### Project Setup

Create a directory for your project:

```bash
mkdir nginx-rate-limit
cd nginx-rate-limit
```

Inside this directory, create the following files:

```text
nginx-rate-limit/
├── nginx.conf
└── index.html
```

### HTML File

```html
<!-- index.html -->

<html>
<head>
    <title>Hello world!</title>
</head>
<body>
    <h1>Welcome to my website.</h1>
</body>
</html>
```

### Nginx Configuration

```nginx
# nginx.conf

limit_req_zone $binary_remote_addr zone=my_limit:10m rate=1r/s;

server {
    listen 80;
    server_name localhost;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        limit_req zone=my_limit burst=5 nodelay;
        limit_req_status 429;
    }
}
```

### Running the Example

Start the Nginx container:

```bash
docker run --name nginx-rate-limit \
    -v $(pwd)/index.html:/usr/share/nginx/html/index.html:ro \
    -v $(pwd)/nginx.conf:/etc/nginx/conf.d/default.conf:ro \
    -d -p 8080:80 \
    nginx:1.30.8
```

Verify Nginx is running:

```bash
curl -s http://localhost:8080
```

```html
<html>
...
<h1>Welcome to my website.</h1>
...
```

### Observing Rate Limiting

Send 10 rapid requests and observe the HTTP status codes:

    $ for i in {1..10}; do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080; done

    200
    200
    200
    200
    200
    200
    429
    429
    429
    429

The first 6 requests succeed (1 at the normal rate + 5 burst). The remaining 4 are rejected with `429 Too Many Requests` because all burst slots are occupied. With `nodelay`, the successful requests are processed immediately — no queueing delay.

**Wait and retry** — after a few seconds, burst slots replenish at the configured rate (1 per second):

    $ sleep 6
    $ for i in {1..6}; do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080; done

    200
    200
    200
    200
    200
    200

After waiting 6 seconds, all 5 burst slots have refilled, so 6 requests succeed again (1 at the normal rate + 5 burst).

### Trying Different Configurations

To experiment with the other modes, edit `nginx.conf` and restart the container:

    $ docker restart nginx-rate-limit

**Strict mode** (no burst) — change the `limit_req` line to:

```nginx
limit_req zone=my_limit;
limit_req_status 429;
```

    $ for i in {1..10}; do curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080; done

    200
    429
    429
    429
    429
    429
    429
    429
    429
    429

Only the first request succeeds. Every subsequent request is rejected immediately because there is no burst allowance.

### Cleanup

Stop and remove the container:

    $ docker stop nginx-rate-limit && docker rm nginx-rate-limit

## Beyond IP-Based Rate Limiting

IP-based rate limiting works well as a **first line of defense** — it sits at the front door and blocks abusive traffic before it ever reaches your application. However, it has no concept of *who* is making the request. It cannot distinguish between a free user and a paying customer, or between a valid API key and an expired one.

For that, production systems add a **second layer** of rate limiting closer to the application. This second layer can live in:

- **The application itself** — using a rate-limiting library within the web framework (e.g. [Flask-Limiter](https://github.com/ManiAm/web-applications/blob/master/docs/23_flask_limiter.md) or [FastAPI rate limiting](https://github.com/ManiAm/web-services/blob/master/docs/25_rate_limiting_fastapi.md)).
- **An API gateway** — a specialized proxy (such as Kong) that manages API traffic, commonly used in [microservice architectures](https://github.com/ManiAm/microservices).

At this layer, rate limits can be tied to:

- **API keys** — each developer or client app gets its own quota (e.g., Stripe, OpenAI, Google Maps)
- **User accounts** — each authenticated user gets a per-user limit (e.g., GitHub's 5,000 requests/hour per user)
- **Organizations** — all users within a company share a combined quota
- **Subscription plans** — free users get lower limits, paid users get higher limits

This application-level rate limiting typically uses a shared data store like [Redis](https://redis.io/) (an in-memory database) to track counters across multiple server instances. It also returns HTTP headers like `X-RateLimit-Remaining` and `Retry-After` to help clients know when they can send more requests.

In practice, most production APIs use **both layers** together:

| Layer                     | Where            | Tracks by           | Purpose |
|---------------------------|------------------|---------------------|---|
| Reverse proxy (Nginx)     | Front door       | IP address          | Block abuse before it reaches the app |
| API gateway / application | Behind the proxy | API key, user, plan | Enforce business rules and per-customer quotas |

> **Note:** Application-level and API gateway rate limiting are beyond the scope of this guide. The overview below is included so you understand where Nginx's IP-based limiting fits in the bigger picture.

---

[← Previous: Nginx Session Persistence](20_nginx_session_persistence.md) | [Next: SSL/TLS Termination →](22_ssl_termination.md)
