# Message Queues

Asynchronous messaging patterns for decoupled services.

## Quick reference
- Make consumers idempotent and safe to retry.
- Plan acknowledgements, retries, dead-lettering, ordering, and retention.

## Notes

A producer publishes a message; a broker stores/routes it; a consumer processes it. Design for duplicate delivery and retry/backoff. Keep messages small, version schemas, and monitor queue depth, oldest-message age, retry count, and consumer failures. RabbitMQ and Kafka have different delivery and ordering models.

## Documentation
- [https://www.rabbitmq.com/tutorials](https://www.rabbitmq.com/tutorials)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

Message Queue (or) Message Broker

-- A message queue is a form of asynchronous service-to-service communication used in serverless and microservices architectures.
--


-- Message Queue Service Providers are
	1. Apache Kafka
	2. RabbitMQ
	3. LavinMQ
	4. AWS SQS (Simple Queue Service)


https://www.geeksforgeeks.org/message-queues-system-design/
https://www.freecodecamp.org/news/message-queues-in-distributed-systesms
