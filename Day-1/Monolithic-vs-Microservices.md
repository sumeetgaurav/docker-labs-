# Monolithic vs Microservices

![Monolithic vs Microservices](monolithic-vs-microservices.png)

These are two ways to build an application.

## Monolithic: Everything in One Box

The whole application is built and deployed as one single unit. Take an e-commerce app like your GoCart project. In a monolith, the user login, product catalogue, cart, payments and orders all live in one codebase, run as one process and usually share one database.

> **Analogy:** a single big restaurant kitchen where one team cooks everything. It's simple to run, but if the oven breaks, the whole restaurant stops serving.

**Pros:**
- Simple to build, test and deploy at the start.
- Only one thing to run.

**Cons:**
- A small change means redeploying the whole app.
- One bug can crash everything.
- You have to scale everything together — if only payments get busy, you still copy the entire app.

## Microservices: Many Small Boxes

The application is split into small, independent services, and each one does a single job. Login, catalogue, cart, payments and orders each become a separate service with its own code, often its own database, and its own deployment. They talk to each other over the network, usually through REST APIs or a message queue.

> **Analogy:** a food court. Each stall (pizza, dosa, juice) runs on its own. If the juice stall closes, everyone else keeps serving, and a busy stall can add more staff without touching the others.

**Pros:**
- You deploy and scale each service on its own.
- One failing service doesn't bring down the rest.
- Different teams can use different languages for their services.

**Cons:**
- More moving parts to manage.
- Network calls between services can fail.
- Monitoring, logging and debugging are harder.

## Side by Side

| Aspect     | Monolithic                           | Microservices                         |
| ------------ | --------------------------------------- | ---------------------------------------- |
| Structure   | One big codebase                      | Many small services                    |
| Deployment  | Whole app at once                     | Each service separately                |
| Scaling     | Copy the whole app                    | Scale only the busy service             |
| Failure     | One bug can stop everything           | Failure stays in one service            |
| Database    | Usually one shared database           | Often one database per service          |
| Best for    | Small apps, small teams, early stage  | Large apps, many teams, frequent releases |

## Where Docker Fits In

This is why Docker and Kubernetes matter so much for microservices. Each microservice is packaged as its own Docker image and runs as its own container. Kubernetes then runs and scales all those containers. Without containers, running 20 separate services on servers by hand would be painful.

## Quick Recap

A monolith is one big app that does everything, and microservices are many small apps that each do one thing and work together.
