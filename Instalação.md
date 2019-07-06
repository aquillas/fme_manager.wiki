
# Instalação do Serviço FME Manager

Realizar o download do  [repositório](https://github.com/1cgeo/fme_manager) e extrair a pasta com o conteúdo.

[[images/download_repositorio.png|download_repositorio]]

## Configuração do Proxy

Para instalar o serviço é necessário acesso a internet e dependendo da rede utilizada pode ser necessário a configuração de proxy.

Para executar o comando o usuário deverá abrir a janela de comando dentro da pasta. Segurando a tecla `shift` e pressionando o botão direito do mouse aparecerá uma opção para abrir a janela de comando.

[[images/janela_comando.png|janela_comando]]

Caso o Proxy esteja configurado com usuário e senha executar o comando `npm config set https-proxy http://<username>:<password>@proxy:Port`

[[images/configurar_proxy.PNG|configurar_proxy]]

Caso o Proxy não peça usuário e senha executar o comando `npm config set https-proxy http://@proxy:Port`

[[images/configurar_proxy_2.PNG|configurar_proxy_2]]

Navegar até a pasta  e executar o comando `npm install` para instalar as dependências do serviço. 

[[images/npm_install.png|npm_install]]

Executar o comando `npm run config` para configurar o serviço. 

[[images/npm_run_config.PNG|npm_run_config]]


 Uma série de perguntas será feita e ao final o banco de dados PostgreSQL que persiste os dados do serviço e o arquivo de configuração _.env_ serão criados. As seguintes perguntas serão feitas:

Perguntas  |  Descrição
--------- | -------------
1 - Qual endereço de IP do banco de dados PostgreSQL?  |  Inserir o endereço de IP do servidor de criação de banco de dados
2 - Qual a porta do banco de dados PostgreSQL?  |  Porta padrão 5432
3 - Qual o nome do usuário com permissão de criação de banco do PostgreSQL?  |  Inserir o nome do usuário com permissão de criação no PostgreSQL
4 - Qual a senha deste usuário?  |  Inserir a senha criada para o usuário
5 - Qual o nome do banco de dados para gerência do FME Manager?  |  Colocar o nome do banco de dados que será criado
6 - Qual o caminho para a instalação do FME Workbench?  |  Caso esteja definida a variável de ambiente inserir _fme_ 
7 - Em qual porta será executado o serviço do FME Manager?  |  Porta padrão 3014
8 - Qual o nome do usuário para um usuário interno de administração do FME Manager?  |  Criar usuário para admistrador interno 
9 - Qual a senha deste usuário?  |  Criar senha para o usuário
10 - Deseja criar o banco de dados do FME Manager?  |  Responder sim em caso de primeira instalação


Ao final, se tudo ocorrer bem e não houver erros, aparecerão duas mensagens informando que o arquivo de configuração foi criado com sucesso e o banco de dados foi criado com sucesso.

[[images/final_config.PNG|final_config]]


 Será criado o arquivo .env, caso ele já exista essa configuração retornará um erro. Caso já exista o banco de dados e o usuário selecionar que deseja criar um banco também retornará um erro.

Executar o comando `npm run dev` para iniciar o serviço. Caso deseje iniciar o serviço em segundo plano (_background_)  utilizar o comando `npm run production`, que executará o serviço com o nome _fme_manager_ utilizando [PM2](http://pm2.keymetrics.io/).