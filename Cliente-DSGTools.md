
Para utilização do cliente QGIS é necessário ter o _plugin_ [DSGTools 4](https://github.com/dsgoficial/DsgTools/) instalado. Essa versão é compatível com o [QGIS 3](https://www.qgis.org/).

# Processo FME Manager no DSGTools

As rotinas cadastradas no FME Manager podem ser executadas a partir de um processo disponibilizado pelo DSGTools.

Na Caixa de Ferramentas de Processamento, acessar o _provider_ DSGTools, e na categoria _Outros algoritmos_ existe o processo _Executar FME Workspace Remotamente_.

[[/images/processo_dsgtools.PNG|Processo_DSGTools]]

No processo deve ser preenchido o endereço do servidor que está executando o serviço do FME Manager, selecionar a rotina desejada (_Workspace_), preencher os parâmetros, e clicar em Executar. No _log_ do processo serão mostradas informações sobre o andamento da execução da rotina do FME.

[[/images/run_remote_fme.PNG|Run_Remote_FME_Workspace]]

O parâmetro _LOG FILE_ pode ser mantido em branco, o serviço do FME Manager preencherá dinâmicamente tal parâmetro.

Somente estarão disponíveis as últimas versões de cada workspace cadastrada no FME Manager.

# Utilizando o FME Manager pelo DSGTools

O usuário deve preencher as configurações do sistema, todos os parâmetros que estiverem disponíveis (se estiver com parâmetro de _log_ este é o único que não deve ser preenchido) e clicar no botão executar.

[[images/dsgtools_fme.PNG|dsgtools_fme]]

Ao final será criada uma camada de _flags_ a serem corrigidas.

[[images/geracao_flags.PNG|geracao_flags]]

