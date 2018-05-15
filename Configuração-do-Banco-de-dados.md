# Configuração do Banco de dados

Instalação do postgres server

`sudo apt-get install postgresql-contrib postgresql`

`sudo -i -u postgres`

Dentro do terminal postgres:

`CREATE USER dspace_user;`

`ALTER USER dspace_user WITH SUPERUSER;`

`ALTER USER dspace_user WITH CREATEDB CREATEROLE CREATEUSER;`