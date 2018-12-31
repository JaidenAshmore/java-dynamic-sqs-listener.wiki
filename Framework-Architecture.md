This document provides a quick overview of the framework but for a more in depth understanding take a look at the JavaDoc for the API.

## Architecture
As can be seen in [java-dynamic-sqs-listener-api](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/tree/master/java-dynamic-sqs-listener-api) the listener has been divided into
four main responsibilities. Each of these have been built with no reliance on each other and therefore the consumer
can use or interchange the implementations of any of these with ease.

### Message Retriever
The [MessageRetriever](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/tree/master/java-dynamic-sqs-listener-api/src/main/java/com/jashmore/sqs/retriever) has a simple API in that it only exposes methods to obtain a message from the queue and it makes no requirements on how it should get these messages from the SQS queue. This allows for ability to optimise the retrieval of messages such as batching requests for retrieviging messages or pre-fetching messages. Note that the `MessageRetriever` must be thread safe as there could be multiple threads all requesting for messages to process.

Core implementations of the `MessageRetriever` include:
- [IndividualMessageRetriever](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/blob/master/java-dynamic-sqs-listener-core/src/main/java/com/jashmore/sqs/retriever/individual/IndividualMessageRetriever.java): This will request a single message from the queue every time a consumer needs it. This is the least optimal but simplest solution and would most likely only be useful for local development or with a queue that has infrequent messages.
- [PrefetchingMessageRetriever](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/blob/master/java-dynamic-sqs-listener-core/src/main/java/com/jashmore/sqs/retriever/prefetch/PrefetchingMessageRetriever.java): This will prefetch messages from the queue so that consumers can have a message straight away. This can reduce the time to get a message and therefore increase performance but is not appropriate if the prefetched messages visibility timeout expires because the messages take a long time to be processed. This implementation is more appropriate for high volumes of messages that take little time to process.
- [BatchingMessageRetriever](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/blob/master/java-dynamic-sqs-listener-core/src/main/java/com/jashmore/sqs/retriever/batching/BatchingMessageRetriever.java): This will batch requests for messages from the consumer into a single call out to the SQS queue once a certain threshold of threads are requesting messages or at a given period if the threshold is not reached. This reduces the number of calls out to the SQS queue but reduces the performance as threads are just waiting until other threads also request messages.

### Message Processor
The [MessageProcessor](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/tree/master/java-dynamic-sqs-listener-api/src/main/java/com/jashmore/sqs/processor/MessageProcessor.java)
has the responsibility of processing the message that has been from the SQS queue by calling the corresponding Java method that processes the message. This should resolve any arguments for the method by calling to the [ArgumentResolverService](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/tree/master//java-dynamic-sqs-listener-api/src/main/java/com/jashmore/sqs/argument/ArgumentResolverService.java) and using the resulting values in the method call.

Core implementations of the `MessageProcessor` include:
- [DefaultMessageProcessor](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/blob/master/java-dynamic-sqs-listener-core/src/main/java/com/jashmore/sqs/processor/DefaultMessageProcessor.java): default implementation that calls out to a `ArgumentResolverService` to resolve the arguments and calls the method.
- [RetryableMessageProcessor](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/blob/master/java-dynamic-sqs-listener-core/src/main/java/com/jashmore/sqs/processor/retryable/RetryableMessageProcessor.java): implementation that will retry if there was a failure to process the message (an exception was thrown). This is useful if there is no redrive policy on your queue and it is desirable to just try again.

### ArgumentResolverService
The The
[ArgumentResolverService](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/blob/master/java-dynamic-sqs-listener-api/src/main/java/com/jashmore/sqs/argument/ArgumentResolverService.java) is used to populate the parameters of a method being executed by the MessageProcessor with details about the message. For example, a parameter with the [@Payload](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/blob/master/java-dynamic-sqs-listener-core/src/main/java/com/jashmore/sqs/argument/payload/Payload.java) annotation will be resolved with the body of the message cast to that type.

The implementations of the `ArgumentResolverService` include:
- [DelegatingArgumentResolverService](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/blob/master/java-dynamic-sqs-listener-core/src/main/java/com/jashmore/sqs/argument/DelegatingArgumentResolverService.java): this implementation delegates to specific [ArgumentResolver](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/blob/master/java-dynamic-sqs-listener-api/src/main/java/com/jashmore/sqs/argument/ArgumentResolver.java)s that have the responsibility of handling an individual type of argument resolution. See below for the core `ArgumentResolver`s available.
- 
is used to handle each different type of argument, for example the
[PayloadArgumentResolver](./java-dynamic-sqs-listener-core/src/main/java/com/jashmore/sqs/argument/payload/PayloadArgumentResolver.java)
which populates arguments annotated with 
by parsing the message body into that argument.

### [Message Broker](./java-dynamic-sqs-listener-api/src/main/java/com/jashmore/sqs/broker)
This is the main container that controls the whole flow of messages from SQS to the specific method to process this. It
is basically the high level broker that glues all of the above components together. For example, the
[ConcurrentMessageBroker](./java-dynamic-sqs-listener-core/src/main/java/com/jashmore/sqs/broker/concurrent/ConcurrentMessageBroker.java)
will spin up multiple threads that will retrieve messages and pass them to the message processor for processing.