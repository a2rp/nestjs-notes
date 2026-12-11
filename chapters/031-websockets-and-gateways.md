# Chapter 031: WebSockets and Gateways

## When use WebSockets?

HTTP usually follows request then response. WebSockets keep a two-way connection open so a server can send updates without waiting for the browser to poll. Chat, live dashboards, and collaborative presence are common uses. WebSockets add connection management, authentication, scaling, and cleanup work; choose them when the product needs near-real-time updates.

Nest calls a WebSocket endpoint a gateway. Install the WebSocket platform packages described in the Nest docs and choose a supported adapter such as Socket.IO or the `ws` library. Their event and transport features differ.

## Gateway shape

```ts
@WebSocketGateway({ namespace: 'tasks', cors: { origin: 'https://app.example.com' } })
export class TasksGateway {
  @WebSocketServer()
  server: Server;

  @SubscribeMessage('task:watch')
  watchTask(@MessageBody() body: { taskId: string }, @ConnectedSocket() client: Socket) {
    client.join(`task:${body.taskId}`);
    return { event: 'task:watch:ok', data: { taskId: body.taskId } };
  }

  publishTaskChanged(task: TaskDto) {
    this.server.to(`task:${task.id}`).emit('task:changed', task);
  }
}
```

The exact types depend on your selected adapter. Put gateways in a module's providers. They can call application services and receive events from them; do not make a gateway the only place where task rules live.

## Validate and authorize messages

Treat every client message as untrusted input. Authenticate the connection or message, validate payload shape, check whether the user may join the requested room, and limit message size and frequency. A room name is not an authorization check. Never broadcast a private record to a room before checking its recipients.

Connection authentication is usually performed in a handshake or adapter middleware. Handle token expiration and disconnect policy. Avoid logging tokens. For cookie authentication, consider CSRF/origin implications and configure allowed origins explicitly.

## Scale and reliability

An in-memory room exists only on one server process. When running multiple instances, use an adapter or message broker designed for your transport, and test reconnect behavior. WebSocket messages may be lost during disconnect; for important state, let clients fetch a canonical snapshot over HTTP and treat socket events as hints or updates. Add heartbeats, connection cleanup, and operational metrics.

## Exercises and answers

1. **When is polling simpler than WebSockets?** Answer: When updates are infrequent, latency is not critical, or the client only needs occasional refreshes.
2. **Does joining `task:42` prove a user owns task 42?** Answer: No. The server must authorize the user before joining.
3. **How should a client recover after a disconnect?** Answer: Reconnect with a bounded backoff, reauthenticate, fetch the current state, and resume subscriptions.

## Challenge

Design live task updates for a team's private project.

### Example solution

Authenticate the connection, validate `project:watch`, and check project membership before joining a generated room. When the task service saves a change, emit a minimal event only to authorized room members. In a multi-instance deployment, use a compatible shared adapter. On reconnect, the client fetches a fresh task list and subscribes again; enforce rate limits and avoid placing secrets in events.

## Key takeaways

- Gateways handle transport; services should own business rules.
- Authenticate and authorize every subscription and message.
- Plan for disconnects and multi-instance delivery.

## Further reading

- [NestJS WebSockets](https://docs.nestjs.com/websockets/gateways)
