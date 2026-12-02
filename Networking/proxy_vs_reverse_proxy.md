# Proxy vs Reverse Proxy

## What is a Proxy Server?

A forward proxy acts as an intermediary between a client and the internet.

It forwards client requests to external servers.

## What is a Reverse Proxy?

A reverse proxy acts as an intermediary between clients and backend servers.

It receives client requests and forwards them to appropriate backend servers.

## Forward Proxy Working

1. Client sends a request to the proxy.
2. Proxy forwards the request to the destination server.
3. Destination server responds to the proxy.
4. Proxy returns the response to the client.

## Reverse Proxy Working

1. Client sends a request to the reverse proxy.
2. Reverse proxy receives the request.
3. It forwards the request to a backend server.
4. Backend server processes the request.
5. Reverse proxy returns the response to the client.

## Differences

| Feature | Forward Proxy | Reverse Proxy |
|---|---|---|
| Represents | Clients | Servers |
| Position | Client side | Server side |
| Main Purpose | Client privacy and access control | Backend protection and traffic management |
| Hides | Client identity from destination | Backend server details |
| Example | Corporate web proxy | Nginx |

## Popular Reverse Proxy Tools

- Nginx
- HAProxy
- Traefik
- Caddy

## Use Cases

Forward Proxy:
- Content filtering.
- Access control.
- Corporate internet policies.

Reverse Proxy:
- Load balancing.
- SSL/TLS termination.
- Caching.
- Backend server protection.

## Key Points
- Forward proxies represent clients.
- Reverse proxies represent backend servers.
- Both act as intermediaries in network communication.
