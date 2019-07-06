# Pré requisitos para instalação do FME Manager

## FME Workbanch

É necessário ter o [FME Workbench 2019](https://www.safe.com/) instalado na máquina que executará o serviço do FME Manager. Idealmente deve ser configurada a variável de ambiente _fme_ para o local de instalação.

É necessária uma licença válida do FME Workbench.

## Instalação do NodeJS

O serviço do FME Manager foi testado no NodeJS versão 10.14. Instalar esta versão, ou versão LTS superior.
É necessário o NodeJS, e o [NPM](https://www.npmjs.com/), normalmente instalados juntos:

## Windows

Basta realizar o download do instalador no site do [NodeJs](https://nodejs.org/en/).

## Linux

Nas distribuições baseadas em Ubuntu, os repositórios das versões 16.04 e 18.04 não possuem a versão adequada para o sap. Sendo assim, é necessário adicionar repositórios adicionais por meio do recurso curl:

`sudo apt-get install curl`

`curl -sL https://deb.nodesource.com/setup_10.x | sudo bash -`

Em seguida, rodar o comando:

`sudo apt-get install nodejs`

## Instalação do PostgreSQL

É necessário que exista um banco de dados [PostgreSQL](https://www.postgresql.org/download/) instalado. Não necessariamente precisa ser na mesma máquina que o serviço do FME Manager, porém deve ser possível ter o acesso via rede. O serviço foi testado nas versões 9.5, 9.6, 10.6 e 11.1 .