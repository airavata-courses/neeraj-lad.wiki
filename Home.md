# Welcome to the neeraj-lad wiki!

![System Architecture](https://github.com/airavata-courses/neeraj-lad/blob/asgn-1/images/system-architecture.png)

## My Development Environment
-----------------------------
- OS: OS X El Capitan 10.11.6
- NodeJS: v6.11.0
- Python: 3.5.2
- PHP: 5.5.38
- MySQL: 14.14

## How to build
---------------
### Database
1. [Install](https://dev.mysql.com/downloads/workbench/) MySQL Workbench.
2. Connect to the database as `Database > Connect to Database...` and enter your `username` and `password`.
3. Run `db-script.sql` as `File > Run SQL Script`.

### Microservice3 (ms3.php)
1. [Install](http://php.net/manual/en/install.php) PHP
2. Add your MySQL credentials to ms3.php

### Microservice2 (ms2.py)
1. [Install](http://flask.pocoo.org/docs/0.12/installation/) Flask
2. Run `export FLASK_APP=ms2.py`

### Microservice1(ms1.js)
1. [Install](https://nodejs.org/en/) nodejs
2. Install restify as `npm install restify`
3. Install request as `npm install request`

### Gateway (gateway.js)
1. [Install](https://nodejs.org/en/) nodejs
2. Install restify as `npm install restify`
3. Install request as `npm install request`

## How to test
--------------
1. Start ms3

Run `php -S localhost:9080`

2. Start ms2

Run `flask run`

3. Start ms1

Run `node ms1.js`

4. Start gateway

Run `node gateway.js`

5. Open index.html
