This document provides a quick overview of the framework but for a more in depth understanding take a look at the JavaDoc for the API.

  
### API
This modules contains the API for the framework and includes a lot of documentation about how each component should be
interacting with each other.  This contains the interfaces that will be implemented by the core implementation and 
should be used when building a custom part of the framework.

### Core
This provides basic Java implementations of the API which should cover multiple use cases. There is no dependencies
on any external dependencies to promote better integration by reducing dependency hell. Because of this setting up all
the components needed for the framework can take a bit more boilerplate code for the consumer but the advantage is
the improved ease of integration.

### Spring Boot Starter
The Spring Boot Starter used to reduce the amount of boilerplate code by providing auto configuration and annotations for hooking
into the framework. This still needs to be implemented.

### Other implementations?
Pull Requests are welcome for adding any other implementations for frameworks or types of listeners. For example, you want to
try to use RxJava for your `MessageBroker` implementation you could add this in the core package for others to use.

## Architecture
As can be seen in [java-dynamic-sqs-listener-api](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/tree/master/java-dynamic-sqs-listener-api) the listener has been divided into
four main responsibilities. Each of these have been built with no reliance on each other and therefore the consumer
can use or interchange the implementations of any of these with ease.

### Message Retriever
The [MessageRetriever](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/tree/master/java-dynamic-sqs-listener-api/src/main/java/com/jashmore/sqs/retriever) has a simple API in that it only exposes methods to obtain a message from the queue and it makes no requirements on how it should get these messages from the SQS queue. This allows for ability to optimise the retrieval of messages by batching requests or pre-fetching messages. Note that the `MessageRetriever` must be thread safe as there could be multiple threads all requesting for messages to process.

### Message Processor
The [MessageProcessor](https://github.com/JaidenAshmore/java-dynamic-sqs-listener/tree/master/java-dynamic-sqs-listener-api/src/main/java/com/jashmore/sqs/processor/MessageProcessor.java)
is the part that handles how it should process the message that has been obtained from the SQS queue. It will take the
message and run it through a Java method that will handle the message. This has the responsibility of resolving any
arguments for the method and how the message should be marked as successfully processed, e.g. delete the message from
SQS.

### [Argument Resolvers](./java-dynamic-sqs-listener-api/src/main/java/com/jashmore/sqs/argument)
The message processor above needs a way to know how arguments in the method should be populated, for example, if the
method wants to know the message id for this message how does this get populated. This is the responsibility of the
[ArgumentResolverService](./java-dynamic-sqs-listener-api/src/main/java/com/jashmore/sqs/argument/ArgumentResolverService.java)
which will be able to look at the method parameters and resolve the arguments from this message being processed.  To
increase testability and extensibility the [ArgumentResolver](./java-dynamic-sqs-listener-api/src/main/java/com/jashmore/sqs/argument/ArgumentResolver.java)
is used to handle each different type of argument, for example the
[PayloadArgumentResolver](./java-dynamic-sqs-listener-core/src/main/java/com/jashmore/sqs/argument/payload/PayloadArgumentResolver.java)
which populates arguments annotated with [@Payload](./java-dynamic-sqs-listener-core/src/main/java/com/jashmore/sqs/argument/payload/Payload.java)
by parsing the message body into that argument.

### [Message Broker](./java-dynamic-sqs-listener-api/src/main/java/com/jashmore/sqs/broker)
This is the main container that controls the whole flow of messages from SQS to the specific method to process this. It
is basically the high level broker that glues all of the above components together. For example, the
[ConcurrentMessageBroker](./java-dynamic-sqs-listener-core/src/main/java/com/jashmore/sqs/broker/concurrent/ConcurrentMessageBroker.java)
will spin up multiple threads that will retrieve messages and pass them to the message processor for processing.