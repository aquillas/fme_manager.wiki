# FME Workbench

É necessário ter o [FME Workbench](https://www.safe.com/) instalado na máquina que executará o serviço do FME Manager. Idealmente deve ser configurada a variável de ambiente _fme_ para o local de instalação.

É necessária uma licença válida do FME Workbench.

# Instalação do NodeJS

O serviço do FME Manager foi testado no NodeJS versão 10.14. Instalar esta versão, ou versão LTS superior.
É necessário o NodeJS, e o [NPM](https://www.npmjs.com/), normalmente instalados juntos.

## Windows

Basta realizar o download do instalador no site do [NodeJs](https://nodejs.org/en/).

## Linux

Nas distribuições baseadas em Ubuntu, os repositórios das versões 16.04 e 18.04 não possuem a versão adequada para o sap. Sendo assim, é necessário adicionar repositórios adicionais por meio do recurso curl:

`sudo apt-get install curl`

`curl -sL https://deb.nodesource.com/setup_10.x | sudo bash -`

Em seguida, rodar o comando:

`sudo apt-get install nodejs`

# Instalação do Serviço FME Manager

É necessário que exista um banco de dados [PostgreSQL](https://www.postgresql.org/download/) instalado. Não necessariamente precisa ser na mesma máquina que o serviço do FME Manager, porém deve ser possível ter o acesso via rede. O serviço foi testado nas versões 9.5, 9.6 e 10.6

Realizar o download do  [repositório](https://github.com/1cgeo/fme_manager) e extrair a pasta com o conteúdo.

[[images/download_repositorio.png|download_repositorio]]


Navegar até a pasta  e executar o comando `npm install` para instalar as dependências do serviço. É necessário acesso a internet. Dependendo da rede pode ser necessário a configuração de proxy.

[[images/npm_install.png|npm_install]]


Executar o comando `npm run config` para configurar o serviço. Para abrir a janela de comando dentro da pasta segure a tecla `shift` e precione o botão direito do mouse.

[[images/janela_comando.png|janela_comando]]

 Uma série de perguntas será feita e ao final o banco de dados PostgreSQL que persiste os dados do serviço e o arquivo de configuração _.env_ serão criados. As seguintes perguntas serão feitas:

1. Qual endereço de IP do banco de dados PostgreSQL? (se o banco de dados for local colocar localhost)
2. Qual a porta do banco de dados PostgreSQL?
3. Qual o nome do usuário com permissão de criação de banco do PostgreSQL?
4. Qual a senha deste usuário?
5. Qual o nome do banco de dados para gerência do FME Manager?
6. Qual o caminho para a instalação do FME Workbench? (caso esteja definida a variável de ambiente inserir _fme_)
7. Em qual porta será executado o serviço do FME Manager?
8. Qual o nome do usuário para um usuário interno de administração do FME Manager?
9. Qual a senha deste usuário?
10. Deseja criar o banco de dados do FME Manager? (responder sim em caso de primeira instalação)

Ao final, se tudo ocorrer bem e não houver erros, aparecerão duas mensagens informando que o arquivo de configuração foi criado com sucesso e o bando de dados foi criado com sucesso.

[[images/final_configuracao.png|final_configuracao]]

 Caso já exista o arquivo .env essa configuração retornará um erro. Caso já exista o banco o usuário selecione que deseja criar um banco também retornará um erro.

Executar o comando `npm run dev` para iniciar o serviço. Caso deseje iniciar o serviço em background utilizar o comando `npm run production`, que executará o serviço com o nome _fme_manager_ utilizando [PM2](http://pm2.keymetrics.io/).