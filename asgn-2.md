# Welcome to the neeraj-lad asgn-2 wiki!

![System Architecture](https://github.com/airavata-courses/neeraj-lad/blob/feature-addMsgBroker/images/system-architecture-2.png)

## To Do
--------
- [ ] Add RabbitMQ Message Broker
- [ ] Use Jenkins to deploy on Jetstream
- [ ] Dockerize the Services
- [ ] Re-deploy Services using Jenkins & Jetstream


## Branch
----------
`asgn-2`

- You can check the `feature-*` branches to view features in progress.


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
### Database
1. [Install](https://dev.mysql.com/doc/refman/5.7/en/installing.html) MySQL.
2. [Run](https://dev.mysql.com/doc/refman/5.7/en/mysql-batch-commands.html) `db-script.sql` to setup the database.

### RabbiMQ
1. [Download & Install](https://www.rabbitmq.com/download.html) RabbitMQ
2. [Install](https://getcomposer.org/doc/00-intro.md) Composer

### Microservice3 (ms3.php)
1. [Install](http://php.net/manual/en/install.php) PHP
2. Add your MySQL credentials to `ms3/ms3.php`

### Microservice2 (ms2.py)
1. [Install](http://flask.pocoo.org/docs/0.12/installation/) Flask
2. Install dependencies as 'pip install -r requirements.txt' inside `ms2` directory.

### Microservice1(ms1.js)
1. [Install](https://nodejs.org/en/) node
2. Install dependencies as `npm install` inside the `ms1` directory.

### Gateway (gateway.js)
1. [Install](https://nodejs.org/en/) node
2. Install dependencies as `npm install` inside the `gateway` directory.


## How to test
--------------
1. Start ms3

Run `php -S localhost:9080`

2. Start ms2
- Run `export FLASK_APP=ms2.py` inside `ms2`
- Run `flask run`


*Note to Ubuntu users*: If you haven't setup a symlink from `nodejs` to `node`, use `nodejs` in the following commands instead of `node`. If needed use `sudo` with the commands as `sudo node` or `sudo nodejs`.

3. Start ms1

Run `node ms1.js`

4. Start gateway

Run `node gateway.js`

5. Start RabbitMQ

Run `sudo rabbitmq-server`. Drop `sudo` if on Windows.

5. Open index.html





