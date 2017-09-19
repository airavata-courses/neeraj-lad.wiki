# Welcome to the neeraj-lad asgn-2 wiki!

![System Architecture](https://github.com/airavata-courses/neeraj-lad/blob/feature-addMsgBroker/images/system-architecture-2.png)

## To Do
--------
- [x] Add RabbitMQ Message Broker.
- [x] Dockerize individual services
- [ ] Use Jenkins to deploy on Jetstream.
- [ ] Re-deploy Services using Jenkins & Jetstream.


## Branch
----------
`asgn-2`

- You can check the `feature-*` branches to view features in progress.

- To switch branches from the default `master` branch:
`git checkout <branch_name>`

## My Development Environment
-----------------------------
- OS: El Capitan 10.11.6
- NodeJS: v6.11.0
- Python: 3.5.2
- PHP: 5.5.38
- MySQL: 14.14
- RabbiMQ: 3.6.11
- AMQPLib: 0.5.1
- Pika: 0.11.1
- PHP-AMQPLib: 2.6.3


## How to build
---------------
### Docker
1. [Download & Install](https://docs.docker.com/engine/installation/) Docker.

## How to test
--------------
1. Create your own network on Docker
- Run `docker network create <nw>`
where `<nw>` is any name of your choice for this network.

1. Start RabbitMQ
- Run `docker run --network <nw> --name rabbitmq rabbitmq`

2. Start ms3
- Run `docker run --network <nw> neerajlad/sga:ms3`

3. Start ms2
- Run `docker run --network <nw> neerajlad/sga:ms2`

4. Start ms1
- Run `docker run --network <nw> neerajlad/sga:ms1`

5. Start gateway
- Run `docker run --network <nw> --p 7060:7060 neerajlad/sga:gw`

6. Open index.html.





