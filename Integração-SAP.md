# SAP

O Sistema de Apoio à Produção ([SAP](https://github.com/1cgeo/sap)) é o sistema que gerencia a distribuição de atividades de trabalho na Diretoria de Serviço Geográfico.

O  FME Manager pode ser integrado ao SAP, permitindo que o operador execute rotinas do FME a partir do QGIS, com o preenchimento automático de parâmetros de acordo com sua atividade.

# Configuração rotina FME

O SAP preenche automaticamente os parâmetros das rotinas do FME. Esse preenchimento automático depende da padronização dos nomes dos parâmetros.

* _dbname_: Nome do banco de dados
* _dbhost_: Endereço de IP do servidor de banco de dados
* _dbport_: Porta do servidor de banco de dados
* _dbarea_: EWKT da região geográfica que será aplicado um filtro espacial. Exemplo `'SRID=31982;POLYGON((457492.21967242 6750336.75122371,457465.901635401 6757361.64301066,463635.130502319 6757383.05812001,463657.631138736 6750358.19525018,457492.21967242 6750336.75122371))'`

Para utilização do parâmetro _dbarea_ deve ser configurado na rotina do FME a _Where condition_ na leitura do banco de dados. O valor normalmente utilizado é `st_intersects(geom, ST_GeomFromEWKT($(dbarea)))`

[[/images/where_condition.PNG|Where_condition]]

Para o correto funcionamento da integração com o SAP a rotina deve possuir no mínimo esses 4 parâmetros padrão.

# Configuração SAP

De modo a habilitar um conjunto de rotinas do FME Manager em uma etapa de produção deve-se preencher a tabela _perfil fme_ no SAP.

Deve ser preenchida a etapa da produção na qual a rotina será disponibilizada, o endereço do servidor onde está instalado o serviço do FME Manager, sua porta e o identifcador (Id) da categoria que vai ser utilizada. Caso seja necessário disponibilizar mais de uma categoria os Ids devem estar separados por vírgula.

[[/images/perfil_fme.PNG|Perfil_FME]]

# Utilização no SAP

O usuárioprecisa realizar o _Login_ na ferramenta de produção no QGIS.

[[images/entrada_sap.PNG|entrada_sap]]

Logo em seguida, aparecerá a janela de execução de tarefas. No botão _rotinas_ o usuário poderá visualizar as rotinas que estarão disponíveis para o uso durante aquela tarefa.

[[/images/janela_tarefas.png|janela_tarefas]]

Depois de escolher a rotina desejada precionar o botão _executar_. Ao final do processo aparecerá uma janela informando a quantidade de alterações criadas no banco de dados.

[[images/execucao_SAP.PNG|execucao_SAP]]

Ao final aparecerá as _flags_ a serem corrigidas.

[[images/flag.PNG|flag]]


