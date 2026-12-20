# Lab 8 - RabbitMQ Fanout and Topic Routing

![Fanout queues](images/lab8_fanout_queues.png)
![Topic queues](images/lab8_topic_bindings.png)


What is the difference between two consumers sharing one queue and two subscriber queues bound to a fanout exchange?

Two consumers on one queue compete, so each message goes to only one of them and they share the work. With two queues bound to a fanout exchange, each queue gets its own copy of every message, so both services receive every event.


When Analytics was stopped, what happened to its Ready count and to Notification processing? 

The Analytics Ready count rose to 1 because the event waited in its queue with no consumer. Notification kept receiving and processing events normally. When Analytics restarted, it received the waiting event and its Ready count dropped back to 0.


What is the difference between order.* and order.#? Give an example that matches one but not the other. 

`*` matches exactly one word, while `#` matches zero or more words.
order.created.online matches order.# but not order.*, because it has two words after order..

Why did the event_listener.py program work for different queues without new Python code? 

The queue name is passed in as a command-line argument, and the program only prints the routing key and body. Which messages reach each queue is decided by the exchange and bindings in RabbitMQ.


What is a poison message, and why does dead lettering require a configured route? 

A poison message is one that fails every time it is processed, for example malformed JSON, so retrying it forever would loop endlessly. RabbitMQ can't tell that a message is poison, so the consumer has to reject it. 
It only reaches a dead-letter queue if the main queue has a dead-letter exchange configured and bound to a queue, because a dead-letter queue is not created automatically.