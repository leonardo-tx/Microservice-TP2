FROM ubuntu:latest

RUN apt update
RUN apt upgrade -y
RUN apt install mysql-server -y

RUN sed -i 's/^bind-address.*/bind-address = 0.0.0.0/' /etc/mysql/mysql.conf.d/mysqld.cnf

COPY init.sh /init.sh
RUN chmod +x /init.sh

EXPOSE 3306

ENTRYPOINT ["/init.sh"]
