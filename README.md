**Lab8 screenshots in docs/screenshots folder**

**************Note Lab7 section 10 questions are at the bottom*********************
#CICD2-Lab7 RabbitMQ and FastAPI Lab
A FastAPI application publishes orders to a durable RabbitMQ queue. A separate worker takes each order and prints its details, including the delivery method.

Requirements
Python
Docker and Docker Compose
GitHub Codespaces or another development environment
Start RabbitMQ
From the repository root, run:

bash
docker compose up -d
In Codespaces, forward these ports if they are not forwarded automatically:

  8000 — FastAPI and Swagger UI
  5672 — RabbitMQ AMQP
  15672 — RabbitMQ Management
  RabbitMQ Management credentials:

Username: labuser
Password: labpass
Configure the application
Make sure the root level .env file contains:

RABBIT_URL=amqp://labuser:labpass@localhost:5672/
Keep .env in .gitignore so it is not committed to Git.

Install the Python dependencies:

bash
pip install -r requirements.txt
Run the application
Open separate terminals in Codespaces.

In the first terminal, start FastAPI:
bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

In the second terminal, start the worker:
bash
python app/worker.py

Open the forwarded port 8000 and add /docs to the end of url to access Swagger UI.
Submit an order
In Swagger UI, use POST /orders with a request body like:
json
{
  "order_id": 1,
  "product": "strings n stuff",
  "quantity": 2,
  "delivery_method": "pickup"
}
The API returns a queued status. The worker prints the received order, waits while simulating processing, then prints the processed order details.

Stopping RabbitMQ
bash
docker compose down
To also remove the persisted RabbitMQ data:

bash
docker compose down -v

Q1. What is the difference between a producer, a queue and a consumer?
The producer sends the orders. The queue holds them until they are processed. The consumer receives them from the queue and processes them.
Q2. When the worker was stopped, why did the Ready count increase? 
The producer kept sending orders, but as no worker was available to receive them at the time, they waited in the queue as Ready messages.
Q3. What changed in RabbitMQ Management while the worker was processing a message?
The message changed from Ready to Unacknowledged while being processed by the worker. After successfully processing it, the worker acknowledged it and the message was removed from the queue.
Q4. What does HTTP 202 Accepted tell the client, and what does it not guarantee?
It means the order was just accepted and queued for later processing. It does not mean the worker has finished processing it.
Q5. Why is await useful when a FastAPI endpoint communicates with RabbitMQ? 
Connecting to RabbitMQ and publishing a message involve waiting for network responses. await lets the application handle other work while it waits.
Q6. What changed when you set prefetch_count=2? Did the worker actually process two orders at the same time? 
RabbitMQ could deliver up to two unacknowledged messages to that worker. The worker still processed them one at a time; it did not process two orders together.
Q7. With two consumers using prefetch_count=1, what did the Consumers and Unacknowledged counts show? 
Consumers showed 2 because two workers were running. Unacknowledged could reach 2, with one order being processed by each worker. The orders were shared between the workers, but not always evenly.
Q8. What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice? 
If a worker stops before finishing an order, RabbitMQ can give that order to another worker. The order might be processed twice. if a worker stops before acknowledging it.
Q9. In your own words, what does an event loop do while an async function is awaiting a network operation? 
While one task waits for a reply from the network, the event loop lets other tasks run. When the reply arrives, it lets the waiting task continue. 

Lab8 evidence 
![Fanout exchange bindings](docs/screenshots/fanout-bindings.png)

![Topic exchange bindings](docs/screenshots/topic-bindings.png)
