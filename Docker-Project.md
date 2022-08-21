
For this project, I chose to use a MYSQL database and the application Joomla. Joomla is a web platform with a bunch of great extensions that you can add. I chose the file management and project management extensions just to test it out. 

## Commands Used:

`docker run --name mysql -e MYSQL_ROOT_PASSWORD=root -d mysql:latest`

`docker run --name joomladb --link mysql -d joomla`

`docker ps`

## Docker-Compose Config File:

> version: '3.1'

> services:
>   joomla:
>     image: joomla
>     restart: always
>     links:
>       - joomladb:mysql
>     ports:
>       - 8080:80
>     environment:
>       JOOMLA_DB_HOST: joomladb
>       JOOMLA_DB_PASSWORD: root

>   joomladb:version: '3.1'

> services:
>   joomla:
>     image: joomla
>     restart: always
>     links:
>       - joomladb:mysql
>     ports:
>       - 8080:80
>     environment:
>       JOOMLA_DB_HOST: joomladb
>       JOOMLA_DB_PASSWORD: root

>   joomladb:
>     image: mysql:latest
>     restart: always
>     environment:
>       MYSQL_ROOT_PASSWORD: root


>     image: mysql:latest
>     restart: always
>     environment:
>       MYSQL_ROOT_PASSWORD: root

