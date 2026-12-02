# Socket Basics

## What is a Socket?

A socket is an endpoint for communication between two processes over a network.

Sockets allow applications to send and receive data.

## Socket Components

A network socket is commonly identified using:

- IP Address
- Port Number
- Transport Protocol

Example:

192.168.1.10:8080

Here:
- IP Address: 192.168.1.10
- Port: 8080

## Types of Sockets

### 1. TCP Socket
- Connection-oriented.
- Reliable communication.
- Maintains connection state.
- Uses acknowledgements and retransmissions.

### 2. UDP Socket
- Connectionless.
- No delivery guarantee.
- Lower protocol overhead.
- Suitable for real-time communication.

## Socket Communication

Client-Server Model:

1. Server creates a socket.
2. Server binds it to an IP address and port.
3. Server listens for incoming connections.
4. Client creates a socket.
5. Client connects to the server.
6. Both exchange data.
7. Connection is closed when communication finishes.

## Common Socket Functions

| Function | Purpose |
|---|---|
| socket() | Creates a socket |
| bind() | Assigns an address |
| listen() | Waits for connections |
| accept() | Accepts a connection |
| connect() | Connects to a server |
| send() | Sends data |
| recv() | Receives data |
| close() | Closes a socket |

## Real-World Applications

- Web servers.
- Chat applications.
- Online gaming.
- File transfer.
- Video conferencing.

## Key Points
- Sockets enable network communication.
- TCP and UDP are commonly used with sockets.
- IP address and port identify communication endpoints.
