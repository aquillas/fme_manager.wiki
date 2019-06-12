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

Para o correto funcionamento da integração com o SAP a rotina deve possuir no máximo esses 4 parâmetros padrão.

# Configuração SAP

De modo a habilitar um conjunto de rotinas do FME Manager em uma etapa de produção deve-se preencher a tabela _perfil fme_ no SAP.

Deve ser preenchido o servidor do serviço do FME Manager (com porta), o ID da categoria a ser disponibilizada, e a etapa de produção no qual a rotina será disponibilizada.

Em caso de necessidade de disponibilização de mais de uma categoria ela pode ser separada por vírgula.

[[/images/perfil_fme.PNG|Perfil_FME]]


