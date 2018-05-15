# Configuração do Banco de dados

## Instalação do postgres server

`sudo apt-get install postgresql-contrib postgresql`

`sudo -i -u postgres`

### Dentro do banco postgres crie o usuário (ou siga o próximo passo para fazer no modo interativo):

`psql`

`CREATE USER dspace_user;`

`ALTER USER dspace_user WITH SUPERUSER;`

`ALTER USER dspace_user WITH CREATEDB CREATEROLE CREATEUSER;` 

### ou no terminal normal logado como postgres

`createuser --interactive -P dspace_user` 

## Configurações de acesso externo/interno

Descomentar a linha abaixo do arquivo `/etc/postgresql/X.X/main/postgresql.conf` (_Troque X.X pela versão_):

`#listen_addresses = 'localhost'         # what IP address(es) to listen on;`

## Configurações de logins e permissões

Add no arquivo `/etc/postgresql/X.X/main/pg_hba.conf` a linha abaixo (_Troque X.X pela versão_):

`host    all             all             0.0.0.0/0                md5`