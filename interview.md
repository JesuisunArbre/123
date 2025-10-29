
Java

Explain the difference between HashMap, ConcurrentHashMap, and Hashtable.
=> HashMap is not thread-safe, Hashtable is synchronized (legacy), ConcurrentHashMap allows concurrent reads and segmented writes without locking the entire map.

Explain what it means to be thread safe
=> behaves correctly when accessed by multiple threads at the same time

What is Optional and why use it?
=> Prevents null pointer exceptions; represents a value that may or may not be present. Forces the caller to think about absence of value



Spring core

Let say you 2 environment, each have its own database. How would you make sure using spring that when you start your app in one environment it uses the right database ?
=> use of environment vars, application-{profile}.yml, application.yml. with application profiled prefered

How would you handle secrets (like database password ?)
=> Spring Cloud Vault, inject through environment variables, never store secrets in git repo

What’s the difference between @Component, @Repository, @Service, and @Controller?
=> ALl the same as components, mostly use to hint the purpose of the bean. Only Repository add exception translation; @Controller/@RestController is web layer



Spring batch

Explain the main components of Spring Batch.
=> Job, Step, Reader, Processor, Writer, Tasklet

Can you rerun a Spring batch job ? 
=> Expect that completed job with same parameters can not be rerun. only failed. Mentions RunIdIncrementer.

Let say you have a very slow batch, what would you do check or do in order to improve its performance ? 
==> Mentions things like file streaming, pagination, chunk size, multi-thrading, reducing I/O with database, db execution plan, eventually caching, not creating too much objects which can lead to lots of GC pause


Spring Rest

How do you handle validation inside a spring ws ? 
=> Use @Valid or @Validated on request DTOs and Exception handling


We need you to create a WS to list and rent books, how you would design it (Is your WS compliant with RESTful) ?
=> Doesn't fall into the trap of design a endpoint with a verb like /book/1/rent


You are consuming another WS that sometimes times out. What can you do to mitigate this kind of situation ?
=> Expect cache, circuit breaker, retries, configuring time out

Kafka/ MQ

What is the difference between messaging queues and topics?
=> Queue: point-to-point, each message consumed by only one consumer.
   Topic: publish-subscribe, multiple consumers can receive the same message.

How do you scale consumers in Kafka ?
=> Number of consumer instances ≤ number of partitions.

