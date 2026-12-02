# CDN Basics

## What is CDN?

CDN stands for Content Delivery Network.

A CDN is a distributed network of servers that delivers website content to users from locations closer to them.

## Why Use CDN?

When users access a website, content may need to travel long distances from the origin server.

A CDN stores cached copies of content at geographically distributed locations.

This reduces latency and improves performance.

## How CDN Works

1. A user requests a website resource.
2. The request is directed to a suitable CDN edge server.
3. The edge server checks whether the requested content is cached.
4. If available, it delivers the cached content.
5. If unavailable, it retrieves the content from the origin server.
6. The content may be cached for future requests.

## CDN Components

| Component | Description |
|---|---|
| Origin Server | Original content source |
| Edge Server | Server close to users |
| Cache | Stores frequently requested content |
| PoP | Point of Presence |

## Advantages

- Faster content delivery.
- Reduced server load.
- Improved website availability.
- Better performance for global users.
- Protection against certain traffic attacks when combined with security services.

## Popular CDN Providers

- Cloudflare
- Amazon CloudFront
- Akamai
- Fastly
- Google Cloud CDN

## CDN Use Cases

- Video streaming.
- E-commerce websites.
- Static website hosting.
- Software downloads.
- Image delivery.

## Key Points
- CDN improves content delivery speed.
- It reduces latency.
- It reduces requests reaching the origin server.
