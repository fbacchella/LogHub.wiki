## loghub.receivers.Beats

It's used to receive events from [Elastic's Beats](https://www.elastic.co/products/beats).

beans:

 * clientInactivityTimeout
 * maxPayloadSize
 * withSSL
 * SSLClientAuthentication, can take the values REQUIRED, WANTED, NOTNEEDED, NONE
 * SSLKeyAlias

## loghub.receivers.Http

 * port
 * host
 * listenBacklog
 * poller, Netty's poller.
 * workerThreads
 * jaasName
 * decoder, default decoder, when no content type is given.
 * useJwt
 * user
 * password
 * withSSL
 * SSLClientAuthentication, can take the values REQUIRED, WANTED, NOTNEEDED, NONE
 * SSLKeyAlias

## loghub.receivers.Journald

## loghub.receivers.Kafka

A [Apache Kafka](https://kafka.apache.org) consumer that extracts events from a Kafka cluster and inject it for processing.
If headers are present, the are injected in an `headers` attribute.

 * brokers, an array of `hostname(:port)` ; port is optional.
 * port, the default port to connect, default to 9092.
 * topic, the topic to subscribe to.
 * group, the group that subscriber is part of, default to `loghub`.
 * keyDeserializer, a class that implements [Interface Deserializer\<T\>](https://kafka.apache.org/10/javadoc/org/apache/kafka/common/serialization/Deserializer.html) ; default to [ByteArrayDeserializer](https://kafka.apache.org/10/javadoc/org/apache/kafka/common/serialization/ByteArrayDeserializer.html)

## loghub.receivers.SnmpTrap

 * port
 * host
 * port

## loghub.receivers.TcpLinesStream

 * charset
 * field
 * maxLenght
 * withSSL
 * SSLClientAuthentication, can take the values REQUIRED, WANTED, NOTNEEDED, NONE
 * SSLKeyAlias

## loghub.receivers.Udp

 * bufferSize

## loghub.receivers.ZMQ

 * hwm
 * listen
 * method
 * type