# Welcome to the neeraj-lad asgn-2 wiki!

![System Architecture](https://github.com/airavata-courses/neeraj-lad/blob/feature-addMsgBroker/images/system-architecture-2.png)

## To Do
--------
- [x] Add RabbitMQ Message Broker.
- [ ] Use Jenkins to deploy on Jetstream.
- [ ] Dockerize the Services.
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
### Database
1. [Install](https://dev.mysql.com/doc/refman/5.7/en/installing.html) MySQL.
2. [Run](https://dev.mysql.com/doc/refman/5.7/en/mysql-batch-commands.html) `db-script.sql` to setup the database.

### RabbiMQ
1. [Download & Install](https://www.rabbitmq.com/download.html) RabbitMQ.
2. [Install](https://getcomposer.org/doc/00-intro.md) Composer.

### Microservice3 (ms3.php)
1. [Install](http://php.net/manual/en/install.php) PHP.
2. Create a `config.ini` inside the `ms3` directory and add your MySQL credentials to it. 
   - Template for `config.ini`
```
[database]
servername = '127.0.0.1';
username = '<your_mysql_username>';
password = '<your_mysql_password>';
dbname = 'sga-neeraj-lad-asgn1';
```

### Microservice2 (ms2.py)
1. Install dependencies as `pip install -r requirements.txt` inside `ms2` directory.

*If you need Python 3.x to run this command you can setup a virtual environment with Python 3.x and setup the dependencies and run the services inside it.* 
#### Setting up virtual environment. Use `sudo` if needed.
- Run `pip install virtualenv`
- `virtualenv venv`
- `source venv/bin/activate`

### Microservice1(ms1.js)
1. [Install](https://nodejs.org/en/) node.
2. Install dependencies as `npm install` inside the `ms1` directory.

### Gateway (gateway.js)
1. [Install](https://nodejs.org/en/) node.
2. Install dependencies as `npm install` inside the `gateway` directory.


## How to test
--------------
1. Start RabbitMQ
- Run `sudo rabbitmq-server`. Drop `sudo` if on Windows.

2. Start ms3
- Inside the `ms3` directory:
- Run `composer install`.
- Run `php ms3.php`.

3. Start ms2
- Inside the `ms2` directory:
- Run `python ms2.py`.
*Note: If you are using Python 2.x see previous notes to how to setup a virtual environment and run this code on Python 3.x.

*Note to Ubuntu users*: If you haven't setup a symlink from `nodejs` to `node`, use `nodejs` in the following commands instead of `node`. If needed use `sudo` with the commands as `sudo node` or `sudo nodejs`.

4. Start ms1
- Inside the `ms1` directory:
- Run `node ms1.js`.

5. Start gateway
- Inside the `gateway` directory:
- Run `node gateway.js`.

6. Open index.html.





