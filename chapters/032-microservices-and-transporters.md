# Chapter 032: Microservices and Transporters

## Start with the problem

A microservice is a separately deployed service with a clear responsibility and communication contract. Splitting a small app into services adds network failures, deployment coordination, observability, and data consistency problems. Begin with a modular monolith unless independent scaling, team ownership, or fault isolation justifies the extra complexity.

Nest microservices provide transport abstractions for request-response messages and event-based messages. A transport can use TCP, Redis, NATS, MQTT, RabbitMQ, Kafka, or another supported integration. Their durability, ordering, delivery guarantees, and operational needs differ.

## Message handler example

```ts
// service module
@Controller()
export class BillingMessageController {
  @MessagePattern({ cmd: 'invoice.find' })
  findInvoice(@Payload() data: { invoiceId: string }) {
    return this.billingService.findInvoice(data.invoiceId);
  }
}
```

```ts
// caller
const invoice$ = this.client.send<InvoiceDto>(
  { cmd: 'invoice.find' },
  { invoiceId },
);
const invoice = await firstValueFrom(invoice$);
```

The client and server must agree on message pattern and payload shape. Validate messages at the service boundary just as you validate HTTP input. A TypeScript interface does not validate a network message at runtime.

## Request-response versus events

Use request-response when a caller needs a result before continuing, and set a timeout. Use events when a fact has happened and consumers may react independently. Events should have clear names such as `invoice.paid`; commands should describe requested work such as `invoice.create`. For event delivery, plan for duplicates, retries, and handlers that may be temporarily unavailable.

For important database changes, a transactional outbox can save the business row and outgoing event record in one database transaction. A separate publisher forwards the event and marks it sent. Consumers should be idempotent because delivery can repeat.

## Resilience and security

Network calls can time out or fail. Apply bounded retries with backoff only when retrying is safe, use timeouts, and avoid retry storms. Track correlation IDs across services. Authenticate service-to-service communication, restrict network access, and avoid sending unnecessary personal data. Version message contracts carefully; deploy compatible producers and consumers during changes.

## Exercises and answers

1. **Should every Nest app become microservices?** Answer: No. Separate services only when the independence benefits justify distributed-system complexity.
2. **Why make event consumers idempotent?** Answer: Brokers or publishers may deliver an event more than once, so a duplicate must not repeat the business effect.
3. **Which pattern fits `InvoicePaid`?** Answer: An event, because it reports a fact that has already happened.

## Challenge

An order service must notify inventory after order creation. Design a resilient flow.

### Example solution

In one database transaction, create the order and an `OrderCreated` outbox row. A publisher sends the event with a unique event ID and retries delivery. The inventory consumer records processed event IDs and updates stock idempotently. Monitor outbox age and consumer failures; define compensation for insufficient stock rather than assuming two databases share a transaction.

## Key takeaways

- Network boundaries require runtime validation and failure handling.
- Commands request work; events announce facts.
- Design for duplicates, contract evolution, observability, and secure transport.

## Further reading

- [NestJS microservices](https://docs.nestjs.com/microservices/basics)
