# Criação do parâmetro _Log_

Para o correto funcionamento das rotinas do FME dentro do sistema, é necessária a criação do parâmetro de _log_

O parâmetro pode ser criado no painel _Navigator_, em _Workspace Parameters_, _Logging_, _Log File_. Com o botão direto executar _Create User Parameter_.

[[/images/log_file.PNG|Log_File]]

Ao executar _Create User Parameter_ uma nova janela aparecerá com as configurações do parâmetro. Não é necessário alterar nenhuma delas, bastando clicar em OK.

[[/images/log_file_parameter.PNG|Log_File_Parameter]]

Após a criação existirá um _link_ para o novo parâmetro, que também pode ser visto em _Published Parameters_.

[[/images/log_file_parameter_created.PNG|Log_File_Parameter_Created]]


# Configuração de parâmetros

O  FME Manager é baseado em preenchimento dos parâmetros publicados. Desta forma o desenvolvedor de rotinas do FME deve preparar os parâmetros de forma que seja simples para o usuário realizar o preenchimento. O tipo deve ser mantido como _text_, porém o desenvolvedor deve fornecer um texto mais intuitivo para o _Prompt_.


[[images/criacao_parametros.PNG|criacao_parametros]]


Parâmetros que o usuário não deve preencher devem ser convertidos para privado (botão direito sobre o parâmetro e _Convert to Private Parameter_)

[[/images/parametros.PNG|Parâmetros]]

No curso avançado do FME Desktop 2019 disponibilizado pela SAFE ([link](https://www.safe.com/training/recorded/fme-desktop-2018-advanced-training/)) existe uma seção específica sobre configuração de parâmetros (_Advanced Parameter Use_)

Em caso de uso do FME Manager integrado ao Sistema de Apoio a Produção verificar a seção [[Integração com SAP|Integração SAP]].


