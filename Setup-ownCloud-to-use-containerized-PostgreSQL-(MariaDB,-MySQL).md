Using [PostgreSQL]/[MariaDB]/[MySQL] as database for ownCloud have a lot of benefits.
Before running owncloud container, pull and run [official PostgreSQL image][docker-pg]:  

~~~bash
docker pull postgres
docker run --name=postgres -e POSTGRES_PASSWORD=supersecretpassword \
  -d postgres
~~~

You can save PostgreSQL data out of container by running:  

~~~bash
mkdir /opt/pg_data
docker run --name=postgres -e POSTGRES_PASSWORD=supersecretpassword \
  -v /opt/pg_data:/var/lib/postgresql/data \
  -d postgres
~~~

Then run owncloud linked to postgres container:  

~~~bash
docker run --name oc -p 80:80 -p 443:443 --link postgres:postgres \
  -d l3iggs/owncloud
~~~

Then, on the ownCloud initial setup page, after setting up your admin login and password, instead of clicking the "**Finish Setup**" button, click "**Storage & database**".  
Then click the "PostgreSQL" and enter:  

* login: **postgres**
* password: **supersecretpassword**
* db: _**any name you like**_
* hostname: **postgres**

By following these steps with official [MariaDB image][docker-mdb] or [MySQL image][docker-mysql] you can easily configure ownCloud to use them.

[PostgreSQL]: https://ru.wikipedia.org/wiki/PostgreSQL "Wiki: PostgreSQL"
[MariaDB]: https://ru.wikipedia.org/wiki/MariaDB "Wiki: MariaDB"
[MySQL]: https://ru.wikipedia.org/wiki/MySQL "Wiki: MySQL"
[docker-pg]: https://registry.hub.docker.com/_/postgres/ "docker PostgreSQL"
[docker-mdb]: https://registry.hub.docker.com/_/mariadb/ "docker MariaDB"
[docker-mysql]: https://registry.hub.docker.com/_/mysql/ "docker MySQL"