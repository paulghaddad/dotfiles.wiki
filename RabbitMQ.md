# Core Concepts

* Producer: user application that sends messages.
* Queue: buffer that stores messages.
* Consumer: user application that receives messages.
* Exchange: Receives messages from producers and pushes them to queues.
* Binding: telling an exchange to send messages to a queue. It's the relationship between an exchange and queue. You can actually have multiple bindings between an exchange and a queue, for example when using a direct exchange.

# Exchanges

Four available types:
* direct
* topic
* headers
* fanouts

# rabbitmqctl commands

* List queues and their message counts: `rabbitmqctl list_queues name messages_ready messages_unacknowledged`
* List exchanges: `rabbitmqctl list_exchanges`
* List bindings: `rabbitmqctl list_bindings`

