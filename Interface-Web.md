
Através da _interface web_ o usuário consegue gerenciar o FME Manager, criar categorias para as rotinas, cadastrar as rotinas e atualiza-las, além de utilizar o serviço. 

# Login

 Para acessar a _interface Web_ basta utilizar um navegador de _internet_, onde o usuário vai entrar com endereço de IP do servidor onde esta instalado o serviço, sua porta `/client`. Este endereço levará a tela de Login do sistema.

 [[/images/endereco_web.PNG|endereco_web]] 

O usuário e senha deve ser o administrador cadastrado durante a configuração do sistema.

[[/images/login.PNG|login]]

# Cadastramento de categoria

Antes de cadastrar uma rotina do FME deve ser criado a categoria no qual ela pertence. No menu lateral em _Categorias_ pode ser adicionada uma nova categoria ou editar uma já existente.

[[/images/categorias.PNG|Categorias]]

# Cadastramento de rotina

Antes de cadastrar uma nova rotina (Workspace) verificar a seção sobre [[Configuração rotina FME|Configuração rotina FME]].

Uma vez realizadas as configurações das rotina, acessar no menu lateral _Inserir Workspace_, onde os metadados da rotina devem ser cadastrados.

[[/images/nova_workspace.PNG|Nova_Workspace]]

Ao clicar em _Enviar_ a nova Workspace estará cadastrada e já pode ser acessada pelos usuários. Atenção, uma vez cadastrada a rotina não pode ser excluída através da _interface web_, podendo o admistrador torná-la não acessível.

Atentar para o campo _Data de criação_, pois o FME Manager utiliza tal campo para estabeler qual a versão mais recente de uma determinada rotina.

# Cadastramento de nova versão

No caso do administrador do sistema desejar cadastrar uma nova versão de uma Workspace já existente deve acessar o menu lateral em _Atualizar Workspace_.

Selecionar a qual Workspace a nova versão se refere e preencher os dados da versão.

[[/images/atualiza_workspace.PNG|Atualiza_Workspace]]

Atentar para o campo _Data de criação_, pois o FME Manager utiliza tal campo para estabeler qual a versão mais recente de uma determinada rotina.

# Execução de rotinas

A partir da Interface Web pode-se executar as rotinas. No menu lateral acessar _Executar Workspace_.

[[/images/executa_workspace.PNG|Executa_Workspace]]

O parâmetro _LOG FILE_ pode ser mantido em branco, o serviço do FME Manager preencherá dinâmicamente tal parâmetro.

Caso se queira utilizar o FME Manager integrado ao QGIS verificar as seguintes seções:

* [[Integração com SAP|Integração SAP]]

* [[Cliente QGIS (DSGTools)|Cliente DSGTools]]

# Logs

O administrador do sistema pode verificar as rotinas executadas até o momento, bem como informações sobre a execução. No menu lateral acessar _Logs de execução_.

[[/images/logs.PNG|Logs]]

# Administração de rotinas

Os metadados das Workspaces podem ser editados na seção _Workspaces_ no menu lateral.

[[/images/adm_workspace.PNG|Administra_Workspace]]

Alguns parâmetros da versão de uma Workspace também podem ser alterados na mesma seção. O mais importante sendo o parâmetro _Acessível_, que ao ser desabilitado impede que um usuário acesse aquela versão da rotina. Caso a rotina tenha uma versão anterior o sistema disponibilizará essa versão ao usuário.

[[/images/adm_versao.PNG|Administra_Versão_Workspace]]



