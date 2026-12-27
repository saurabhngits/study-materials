<br /> **Table of Contents** : 
>
> *[1. What is RabbitMQ & AMQP](#what_is_rabbitmq)* <br />
> *[2. Core Concepts & Terminology](#core_concepts)* <br />
> *[3. Anatomy of a Message & Flow](#message_flow)* <br />
> *[4. Exchanges & Types of Exchanges](#exchanges)* <br />
> *[5. Exchange Properties](#exchange_properties)* <br />
> *[6. Queue Parameters & Exclusive Queues](#queue_parameters)* <br />
> *[7. Message Acknowledgements (`ack`, `nack`, `noAck`)](#acknowledgements)* <br />
> *[8. Durability, Persistence & Work Queues (`prefetch`)](#durability_and_work_queues)* <br />
> *[9. Node.js (`amqplib`) Code Reference](#nodejs_amqplib)* <br />
> <br />

<br />
<br />

# 1. What is RabbitMQ & AMQP <a id="what_is_rabbitmq"></a>

**Simply Remember** : RabbitMQ is an **AMQP messaging broker** and one of the most popular open-source, cross-platform message brokers. For example, a message sent from a **.NET** application can be read by a **Node.js** or **Java** application.

- RabbitMQ is built on the **Erlang** general-purpose programming language (also used by WhatsApp for messaging).
- It is software where **queues** are defined, to which applications connect in order to transfer one or more messages.

### What is AMQP ?

The **Advanced Message Queuing Protocol (AMQP)** is an open-standard application-layer protocol for message-oriented middleware. Its core features are:
- Message orientation
- Queuing
- Routing (including **point-to-point** and **publish-and-subscribe**)
- Reliability and Security

### Why should you use RabbitMQ ?

Message queuing is ideal when you want to **distribute a message to multiple consumers** or **balance loads between workers** asynchronously.

<br />
<br />

# 2. Core Concepts & Terminology <a id="core_concepts"></a>

- **Producer** : A program/application that **sends** messages.
- **Consumer** : A program/application that waits to **receive** messages.
- **Queue** : A buffer that **stores** messages (e.g., `queue_name`).
- **Connection** : A **TCP connection** between your application and the RabbitMQ broker.
- **Channel** : A **virtual connection inside a TCP connection**. Publishing and consuming messages from a queue is done over a channel.
- **Users** : Users can be added from the management interface, and every user can be assigned permissions such as rights to **read**, **write**, and **configure** privileges. Users can also be assigned permissions for specific virtual hosts.
- **Vhost (Virtual Host)** : Segregates applications using the same RabbitMQ instance. Different users can have different privileges for different vhosts, and separate queues and exchanges can be created per vhost.
- **Cluster** : A set of computers working together. If RabbitMQ consists of more than one node, it is called a **RabbitMQ Cluster**.

<br />
<br />

# 3. Anatomy of a Message & Flow <a id="message_flow"></a>

Messages have **two key pieces**:

1. **Attributes (Metadata)** :
   - Metadata about the message.
   - Includes properties like **content type & encoding** and the **routing key** used by exchanges and bindings to route the message to the respective queue.
2. **Payload** :
   - The message itself, consisting of keys and pointers to data (kept lightweight) sent from one system or app to another.

### End-to-End Message Flow

```text
[ PDF Creation Request ]
           |
           v
  (Producer: Website App)
           |  Publish (message + user info)
           v
+--------------------------------------+
|              RabbitMQ                |
|   [ Exchange ] ---Routes---> [Queue] |
+--------------------------------------+
                                  |  Consume
                                  v
                     (Consumer: PDF Creator Worker)
```

1. Messages are constructed by an external application called a **Producer**. The producer decides what message to send, how attributes should be configured for routing & processing, and which exchange to push the message to.
2. Messages are **not published directly to a queue**. Instead, the producer sends messages to an **Exchange**, which routes them to queues using **bindings** and **routing keys**.
   - A **binding** is a link between a queue and an exchange.
   - A **routing key** is a message attribute the exchange inspects when deciding how to route the message (depending on exchange type).
3. When a message lands in the right queue, another external application called a **Consumer** picks up the message and processes it.

<br />
<br />

# 4. Exchanges & Types of Exchanges <a id="exchanges"></a>

An **Exchange** receives messages from producers and pushes them to queues depending on rules defined by the exchange type. To receive messages, a queue must be bound to at least one exchange.

### 1) Direct Exchange

Delivers a message to queues based on an **exact match** between the message's **Routing Key (`R.K`)** and the queue's **Binding Key (`B.K`)**.

```text
Producer --> [Msg (R.K: pdf_create or pdf_log)]
                     |
                     v
          ( Direct Exchange: pdf_events )
              /                      \
   B.K: pdf_create               B.K: pdf_log
            /                          \
           v                            v
  [ Queue A: pdf_create_queue ]  [ Queue B: pdf_log_queue ]
```

**Note** : If the Routing Key (`R.K`) does not match any Binding Key (`B.K`), the message is **discarded**.

<br />

### 2) Fanout Exchange

Routes a message to **all queues** bound to it, and the **Routing Key (`R.K`) is ignored**. Fanout exchanges are ideal for **broadcast routing** (one copy of the message goes to each bound queue).

```text
Producer --> [Msg]
               |
               v
    ( Fanout Exchange: sport_news )
       /          |          \
      v           v           v
 [ Queue A ] [ Queue B ] [ Queue C ]   <-- one copy to each queue
```

<br />

### 3) Topic Exchange

Routes messages to one or many queues based on **wildcard matching** between the message's **Routing Key (`R.K`)** and the **Routing Pattern (`R.P`)** specified in the queue binding.

```text
Producer --> R.K examples:
             1) agreements.eu.berlin
             2) agreements.eu.stockholm
             3) agreements.us
                     |
                     v
         ( Topic Exchange: agreements )
           /             |              \
  agreements.eu.berlin.# |       agreements.eu.*.headstore
         /         agreements.eu.#        \
        v                v                 v
 [ berlin_agrmt ]  [ all_agrmt ]   [ headstore_agrmt ]
```

**Understanding Topic Patterns** :
- The Routing Key must be a list of words delimited by a period (`.`), e.g. `agreements.eu.berlin`.
- **`*` (asterisk)** : Matches **exactly one word** in a specific position.
  - Example: `agreements.*.*.b.*` only matches routing keys where the 1st word is `agreements` and the 4th word is `b`.
- **`#` (pound/hash)** : Matches **zero or more words**.
  - Example: `agreements.#` matches any routing key beginning with `agreements`.

<br />

### 4) Header Exchange

Similar to a Topic exchange, but routes messages based on **message header key-value pairs** instead of the routing key.

- A special argument named **`x-match`** is added in the binding between exchange and queue, with two possible values:
  1. **`all`** *(default)* : All header `(key, value)` pairs must match.
  2. **`any`** : At least one of the header pairs must match.

```text
Msg 1: { format: pdf, type: report }
Msg 2: { format: pdf }
Msg 3: { format: zip, type: log }
              |
              v
      ( Header Exchange: pdf )
      /           |           \
 format=pdf   format=pdf   format=zip
 type=report  type=log     type=report
 (x-match:all)(x-match:any)(x-match:all)
    /             |             \
   v              v              v
[ Queue A ]   [ Queue B ]    [ Queue C ]
```

<br />

### 5) Default Exchange

A pre-declared **direct exchange with no name** (usually referred to by an empty string `""`).

- Every queue is automatically bound to the Default Exchange with a **routing key equal to the queue name**.
- Example: If you create a queue named `"search_indexing"`, the broker binds it to the Default Exchange with routing key `"search_indexing"`. Any message published to `""` with routing key `"search_indexing"` is routed directly to that queue.

<br />
<br />

# 5. Exchange Properties <a id="exchange_properties"></a>

1. **Name** : Unique name for the exchange.
2. **Type** : Exchange type (`direct`, `fanout`, `topic`, `headers`).
3. **Durability** :
   - **Durable** : Survives even after a server restart.
   - **Transient** : Does not survive after a server restart.
4. **Auto-delete** : If `yes`, the exchange is automatically deleted when the last queue is unbound from it. If `no`, it is not deleted.
5. **Arguments / Alternate Exchange** : If there is any issue routing/publishing a message to the exchange, you can specify an **alternate exchange** to handle and route the message to a fallback queue.

<br />
<br />

# 6. Queue Parameters & Exclusive Queues <a id="queue_parameters"></a>

Queues can be created with different parameters and arguments:

1. **Durable** : Ensures RabbitMQ will never lose the queue on restart.
2. **Message TTL** : How long a message published to a queue can live before it is discarded (in milliseconds).
3. **Auto Expire** : How long a queue can remain unused before it is automatically deleted.
4. **Max Length** : Maximum number of ready messages a queue can hold before it starts dropping them.
5. **Max Length Bytes** : Maximum total body size of ready messages a queue can hold before it starts dropping them.

### Exclusive Queues

**Exclusive queues** are deleted when their declaring connection is closed or gone. They are only suitable for client-specific transient state:

```javascript
channel.assertQueue('', {
    exclusive: true
}, function (error2, q) {
    if (error2) {
        throw error2;
    }
});
```

<br />
<br />

# 7. Message Acknowledgements (`ack`, `nack`, `noAck`) <a id="acknowledgements"></a>

As a consumer cycles through each message, it can send acknowledgements back to RabbitMQ:
- **`ack`** : Message has been received and processed; RabbitMQ is free to delete it.
- **`nack`** *(negative ack)* : Message was rejected.

If a consumer dies without sending an `ack`, RabbitMQ understands the message wasn't processed fully and **re-queues** it — quickly redelivering it to another online consumer.

### `noAck` Option

- **`{ noAck: true }`** : The broker won't expect an acknowledgement. The queue deletes the message the moment it is read/delivered.
- **`{ noAck: false }`** : The consumer is expected to explicitly acknowledge messages (`channel.ack(msg)`).

<br />
<br />

# 8. Durability, Persistence & Work Queues (`prefetch`) <a id="durability_and_work_queues"></a>

### Surviving a RabbitMQ Server Crash

By default, if the RabbitMQ server crashes, messages in the queue are lost. To make queues and messages **persistent to disk** so they recover on restart:
1. Declare the **queue as durable** (`{ durable: true }`) via the admin console or code.
2. Mark **messages as persistent** (`{ persistent: true }`) when sending.

### Work Queues

- **Purpose** : Avoid doing a resource-intensive task immediately and waiting for it to complete; instead, schedule the task to be done asynchronously by workers.
- Each task in a work queue is delivered to **exactly one worker**. When you run multiple workers, tasks are shared between them.

### Fair Dispatch with `channel.prefetch(1)`

```javascript
channel.prefetch(1);
```

This tells RabbitMQ **not to give more than one message to a worker at a time** — i.e., don't dispatch a new message to a worker until it has processed and acknowledged the previous one. Instead, dispatch it to the next worker that is not busy.

<br />
<br />

# 9. Node.js (`amqplib`) Code Reference <a id="nodejs_amqplib"></a>

Install the package:

```bash
npm i amqplib
```

**Note on `Buffer.from()`** : Creates a new buffer filled with the specified string, array, or buffer (`Buffer.from(obj, encoding)`).

### Step-by-Step Producer & Consumer Flow

```javascript
// 1. Import amqplib
var amqp = require('amqplib/callback_api');

// 2. Connect to RabbitMQ broker
amqp.connect('amqp://localhost', function (error0, connection) {
    // 3. Create a channel
    connection.createChannel(function (error1, channel) {

        // 4. Assert an exchange (durable: false -> will not survive server restart)
        channel.assertExchange(exchangeName, 'fanout', {
            durable: false
        });

        // 5. Publish to an exchange ("" routing key for fanout -> publishes to all bound queues)
        channel.publish(exchangeName, '', Buffer.from(msg));

        // 6. Assert a durable queue
        channel.assertQueue(queueName, {
            durable: true
        });

        // 7. Send a persistent message directly to a queue
        channel.sendToQueue(queueName, Buffer.from(msg), {
            persistent: true
        });

        // 8. Prefetch 1 message at a time until acknowledged
        channel.prefetch(1);

        // 9. Consume messages from the queue
        channel.consume(queueName, function (msg) {
            console.log(msg.content.toString());
        });
    });
});
```

### Direct Exchange CLI Example (Logging)

```bash
# Start consumer listening for warning, error, and info logs
node consumer.js warning error info > log_file.log

# Send an error log from producer
node producer.js error "Oye, ye kya hogaya"
```

<br />

**Ref** : [*RabbitMQ AMQP Concepts*](https://www.rabbitmq.com/tutorials/amqp-concepts) | [*CloudAMQP RabbitMQ Guide*](https://www.cloudamqp.com/blog/part4-rabbitmq-for-beginners-exchanges-routing-keys-bindings.html) | [*Tutlane RabbitMQ Exchanges*](https://www.tutlane.com/tutorial/rabbitmq/rabbitmq-exchanges)

---
