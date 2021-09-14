    Gama COMOKIT         

[GAMA COMOKIT](index.html) Menu

*   [Início](index.html)
*   [Sobre o projeto](about.html)
*   [Documentação](document.html)
*   [Contato](contact.html)

COMOKIT
=======

é um kit de modelagem escrito em GAMA para analisar e comparar intervenções contra a epidemia de COVID-19 na escala de uma cidade
---------------------------------------------------------------------------------------------------------------------------------

O COMOKIT é um modelo integrado complexo que combina vários submodelos especializados (transmissão, atividades, epidemiologia, etc.). Ele está totalmente descrito na forma de um documento ODD, , mas esta descrição não se refere aos aspectos operacionais de instalação, inicialização, parametrização e extensão do COMOKIT.

O Institut de recherche pour le Développement (IRD) no Vietnã criou uma equipe multidisciplinar de pesquisadores de suas unidades de investigação UMMISCO , MIVEGEC e DIADE , assistidos por colegas da Universidade Thuyloi , Can Tho University , INRAE e SPH-HKU , para projetar um modelo de computador espacial realista denominado COMOKIT, na plataforma de modelagem e simulação GAMA.

O COMOKIT visa apoiar os decisores na resposta às questões mais urgentes usando um modelo integrado que combina:

*   Um submodelo de dinâmica clínica individual e status epidemiológico;
*   Um submodelo de transmissão direta da infecção de agente para agente;
*   Um submodelo de transmissão ambiental através do ambiente construído;
*   Um submodelo de concepção e implementação de políticas e intervenções;
*   Um modelo baseado em agenda de atividades pessoais em uma hora.

O modelo básico representa a disseminação do COVID-19 e o impacto das políticas de controle na escala de uma comuna (~ 10.000 habitantes) usando:

**Uma abordagem baseada em agente:** Cada habitante é representado individualmente com suas características específicas (idade, sexo, domicílio), estado clínico e atividades diárias a partir de uma agenda gerada.

**Uma representação de política flexível:** Um agente de autoridade pode ser programado para aplicar políticas de controle de saúde pública que consistem em uma combinação de medidas de mitigação e intervenções.

**Numerosos cenários realistas:** Cada conjunto de parâmetros (incluindo as políticas aplicadas) representa um cenário, que pode ser explorado executando várias simulações e comparado com outros cenários em experimentos mais elaborados.

**Uma alta portabilidade:** Na maioria dos casos, apenas um arquivo contendo o ambiente construído pode ser suficiente para construir um modelo simples. Cenários mais realistas, é claro, exigirão conjuntos de dados mais detalhados.

### Instalação

Você pode instalar e executar o COMOKIT de duas maneiras:

*   Você pode baixar e executar o arquivo All-In-One;
*   Você pode instalar manualmente o GAMA (1.8.1 ou superior) e importar o COMOKIT dentro dele.

Primeiro você deve baixar o arquivo All-In-One para o seu sistema (Windows, MacOS ou Linux). Entre na página oficial do COMOKIT para fazer o download: [https://github.com/COMOKIT/COMOKIT-Model/releases/latest](https://github.com/COMOKIT/COMOKIT-Model/releases/latest).

Descompacte-o no seu computador. Após esta etapa, extraia os arquivos na pasta de sua preferência.

Inicie o aplicativo GAMA. Caso tenha dúvidas, veja a página com os passos de execução em [GAMA](gama.html).

![](assets/img/comokit/init.png)

Para realizar a instalação manual, visite a página oficial do COMOKIT e siga os procedimentos: [https://comokit.org/docs/gettingStarted](https://comokit.org/docs/gettingStarted).

### Iniciando o GAMA com o COMOKIT

Para iniciar o GAMA, basta executar o aplicativo "Gama.exe" no Windows, "Gama.app" no MacOSX e "Gama" no Linux.

Selecione um experimento para executar.

Como exemplo, a imagem abaixo mostra a inicialização do experimento COMOKIT / Experiments / Lockdown / Realistic Lockdown Durations.gaml

![](assets/img/comokit/lockdown.png)

Clique no botão verde "Early containment" para iniciar esse experimento.

Selecione qual cidade deseja realizar o experimento:

![](assets/img/comokit/choose_city.png)

O GAMA levará alguns segundos (dependendo da potência do seu computador) para criar as várias simulações e exibições. Você deve finalmente observar a imagem a seguir e as simulações rodam automaticamente.

![](assets/img/comokit/run_lockdown.png)

### Parametrizando simulações

##### Epidemiologia

Existem duas maneiras diferentes de configurar os parâmetros epidemiológicos no COMOKIT:

*   modificando as variáveis ​​de parâmetros em Model / Parameters.gaml (definindo a variável load\_epidemiological\_parameter\_from\_filepara false),
*   fornecendo o caminho de um arquivo CSV contendo diferentes valores para os parâmetros (definindo a variável epidemiological\_parameterspara o caminho do arquivo).

Em ambos os casos, será gerado um mapa de parâmetros ( map\_epidemiological\_parameters, definido em Model/Global.gaml), utilizando diferentes idades (int) como chave do mapa, e o valor dos parâmetros.

###### Modificando os parâmetros em Model / Parameters.gaml

O primeiro método é mais fácil, pois os parâmetros já estão definidos e apenas seus valores devem ser alterados. No entanto, falta flexibilidade e heterogeneidade em relação ao segundo método.

**Observe que este método não é o usado por padrão no COMOKIT, mas o segundo, fornecendo valores mais realistas.**

###### DINÂMICA DE CONTAMINAÇÃO AMBIENTAL

A lista de parâmetros epidemiológicos apresentada em Model / Parameters.gaml para dinâmica de contaminação ambiental é:

*   **allow\_transmission\_building**, permitindo a dinâmica de contaminação ambiental, definida por padrão para true,
*   **basic\_viral\_decrease**, a diminuição ao longo do tempo da carga viral no ambiente, definida por padrão para 0.33,
*   **basic\_viral\_release**, a liberação ao longo do tempo da carga viral no ambiente por um indivíduo infectado, definido por padrão como 3.0,
*   **successful\_contact\_rate\_building**, a taxa de contato bem-sucedida do ambiente para a transmissão humana derivada de R0 e o período infeccioso médio, definido por padrão como 2.5 \* 1/(14.69973\*nb\_step\_for\_one\_day),

###### DINÂMICA DE TRANSMISSÃO DE HUMANO PARA HUMANO

A lista dos parâmetros epidemiológicos apresentada em Model / Parameters.gaml para a dinâmica de transmissão humano a humano é:

*   **allow\_transmission\_human**, permitindo a dinâmica de transmissão de humano para humano, definida por padrão para true,
*   **init\_all\_ages\_factor\_contact\_rate\_asymptomatic**, o fator não dependente da idade da taxa de contato bem-sucedido para a transmissão assintomática / pré-sintomática de humano para humano, definido por padrão como 0.55,
*   **init\_all\_ages\_proportion\_asymptomatic**, a proporção não dependente da idade de indivíduos assintomáticos, definida por padrão para 0.3,
*   **init\_all\_ages\_successful\_contact\_rate\_human**, a taxa de contato bem-sucedido não dependente da idade para a transmissão de pessoa para pessoa derivada de R0 e o período infeccioso médio, definido por padrão para 2.5 \* 1/(14.69973), - reduction\_coeff\_all\_buildings\_individuals, a redução da taxa de contato para indivíduos pertencentes a diferentes famílias, mas que vivem no mesmo edifício , definido por padrão para 0.05,
*   **reduction\_coeff\_all\_buildings\_inhabitants**, a redução da taxa de contato para indivíduos pertencentes a diferentes famílias, mas que vivem no mesmo edifício, definida por padrão para 0.01,
*   **init\_all\_ages\_distribution\_type\_incubation\_period\_symptomatic**, a distribuição não dependente da idade para o período de incubação de indivíduos sintomáticos, definida por padrão para Lognormal,
*   **init\_all\_ages\_parameter\_1\_incubation\_period\_symptomatic**, o primeiro parâmetro para a distribuição não dependente da idade para o período de incubação de indivíduos sintomáticos, definido por padrão para 1.57,
*   **init\_all\_ages\_parameter\_2\_incubation\_period\_symptomatic**, o segundo parâmetro para a distribuição não dependente da idade para o período de incubação de indivíduos sintomáticos, definido por padrão para 0.65,
*   **init\_all\_ages\_distribution\_type\_incubation\_period\_asymptomatic**, a distribuição não dependente da idade para o período de incubação de indivíduos assintomáticos, definida por padrão para Lognormal,
*   **init\_all\_ages\_parameter\_1\_incubation\_period\_asymptomatic**, o primeiro parâmetro para a distribuição não dependente da idade para o período de incubação de indivíduos assintomáticos, definido por padrão para 1.57,
*   **init\_all\_ages\_parameter\_2\_incubation\_period\_asymptomatic**, o segundo parâmetro para a distribuição não dependente da idade para o período de incubação de indivíduos assintomáticos, definido por padrão para 0.65,
*   **init\_all\_ages\_distribution\_type\_serial\_interval**, a distribuição não dependente da idade para o intervalo serial, definida por padrão para Normal,
*   **init\_all\_ages\_parameter\_1\_serial\_interval**, o primeiro parâmetro para a distribuição não dependente da idade para o período de incubação de indivíduos assintomáticos, definido por padrão para 3.96,
*   **init\_all\_ages\_parameter\_2\_serial\_interval**, o segundo parâmetro para a distribuição não dependente da idade para o período de incubação de indivíduos assintomáticos, definido por padrão para 3.75,
*   **init\_all\_ages\_distribution\_type\_infectious\_period\_symptomatic**, a distribuição não dependente da idade para o período infeccioso de indivíduos sintomáticos, definida por padrão como Lognormal,
*   **init\_all\_ages\_parameter\_1\_infectious\_period\_symptomatic**, o primeiro parâmetro para a distribuição não dependente da idade para o período infeccioso de indivíduos sintomáticos, definido por padrão para 3.034953,
*   **init\_all\_ages\_parameter\_2\_infectious\_period\_symptomatic**, o segundo parâmetro para a distribuição não dependente da idade para o período infeccioso de indivíduos sintomáticos, definido por padrão para 0.34,
*   **init\_all\_ages\_distribution\_type\_infectious\_period\_asymptomatic**, a distribuição não dependente da idade para o período infeccioso de indivíduos assintomáticos, definida por padrão para Lognormal,
*   **init\_all\_ages\_parameter\_1\_infectious\_period\_asymptomatic**, o primeiro parâmetro para a distribuição não dependente da idade para o período infeccioso de indivíduos assintomáticos, definido por padrão para 3.034953,
*   **init\_all\_ages\_parameter\_2\_infectious\_period\_asymptomatic**, o segundo parâmetro para a distribuição não dependente da idade para o período infeccioso de indivíduos assintomáticos, definido por padrão como 0.34.

###### HOSPITALIZAÇÃO E GRAVIDADE

A lista de parâmetros relacionados à hospitalização e à gravidade apresentada em Model / Parameters.gaml para a dinâmica de transmissão de humano para humano é:

*   **init\_all\_ages\_proportion\_hospitalisation**, a proporção não dependente da idade de indivíduos sintomáticos que precisarão de hospitalização, definida por padrão para 0.2,
*   **init\_all\_ages\_distribution\_type\_onset\_to\_hospitalisation**, a distribuição não dependente da idade do tempo entre o início dos sintomas e a admissão hospitalar para indivíduos sintomáticos, definida por padrão para Lognormal,
*   **init\_all\_ages\_parameter\_1\_onset\_to\_hospitalisation**, o primeiro parâmetro da distribuição não dependente da idade do tempo entre o início dos sintomas e a admissão hospitalar para indivíduos sintomáticos, definido por padrão para 3.034953,
*   **init\_all\_ages\_parameter\_2\_onset\_to\_hospitalisation**, o segundo parâmetro da distribuição não dependente da idade do tempo entre o início dos sintomas e a admissão hospitalar para indivíduos sintomáticos, definido por padrão para 0.34,
*   **init\_all\_ages\_proportion\_icu**, a proporção não dependente da idade de indivíduos hospitalizados que precisarão ir à UTI, definida por padrão para 0.1,
*   **init\_all\_ages\_distribution\_type\_hospitalisation\_to\_ICU**, a distribuição não dependente da idade do tempo entre a hospitalização e a admissão na UTI para indivíduos hospitalizados, definida por padrão para Lognormal,
*   **init\_all\_ages\_parameter\_1\_hospitalisation\_to\_ICU**, o primeiro parâmetro da distribuição não dependente da idade do tempo entre a hospitalização e a admissão na UTI para Indivíduos hospitalizados, definido por padrão para 3.034953,
*   **init\_all\_ages\_parameter\_2\_hospitalisation\_to\_ICU**, o segundo parâmetro da distribuição não dependente da idade do tempo entre a hospitalização e a admissão na UTI para Indivíduos hospitalizados, definido por padrão para 0.34,
*   **init\_all\_ages\_distribution\_type\_stay\_ICU**, a distribuição não dependente da idade da duração da permanência na UTI para Indivíduos, definida por padrão para Lognormal,
*   **init\_all\_ages\_parameter\_1\_stay\_ICU**, o primeiro parâmetro da distribuição não dependente da idade da duração da permanência na UTI para Indivíduos, definido por padrão para 3.034953,
*   **init\_all\_ages\_parameter\_2\_stay\_ICU**, o segundo parâmetro da distribuição não dependente da idade da duração da permanência na UTI para Indivíduos, definido por padrão para 0.34,
*   **init\_all\_ages\_proportion\_dead\_symptomatic**, a proporção não dependente da idade de indivíduos sintomáticos que morrerão mesmo se tratados, definida por padrão para 0.01,

###### TESTE E USO DE MÁSCARA

A lista dos parâmetros relacionados ao teste e à máscara apresentada em Model / Parameters.gaml para a dinâmica de transmissão de humano para humano é:

*   **init\_all\_ages\_probability\_true\_negative**, a probabilidade não dependente da idade de ser testado positivo quando infectado, definida por padrão como 0.92,
*   **init\_all\_ages\_probability\_true\_positive**, a probabilidade não dependente da idade de ser testado positivo quando infectado, definida por padrão como 0.89,
*   **init\_all\_ages\_proportion\_wearing\_mask**, a proporção não dependente da idade de indivíduos usando máscara, definida por padrão para 0.0,
*   **init\_all\_ages\_factor\_contact\_rate\_wearing\_mask**, o fator não dependente da idade de transmissão bem-sucedida para um indivíduo infeccioso usando uma máscara, definido por padrão como 0.5,

##### Modificando os parâmetros no arquivo CSV

No arquivo CSV é possível definir vários valores para o mesmo parâmetro levando em consideração a idade dos indivíduos. Além disso, é possível fornecer não apenas um valor fixo, mas também uma distribuição para gerar valores diferentes para cada indivíduo (entre distribuições Weibull, Gama, Uniforme, Normal e Lognormal). No caso de fornecer um arquivo CSV para definir os parâmetros, ainda é possível forçar os valores dos parâmetros (para um experimento, por exemplo) usando o force\_parametersmapa, esperando o ID da string de um parâmetro (definido emModel/Constants.gaml) e um determinado valor. Atenção especial deve ser dada aos nomes dos parâmetros fornecidos no arquivo CSV, pois eles devem ser exatamente iguais ao ID da string dos parâmetros. Para definir um parâmetro como dependente de idade, várias linhas no arquivo CSV devem começar com o mesmo ID de string de parâmetro e valores de idade diferentes. A categoria de idade será definida com o limite inferior igual ao valor da idade da coluna para a linha dada, e o limite superior o valor da idade da coluna para a próxima linha com o mesmo ID de string de parâmetro (se não houver nenhum, há não haverá limite superior, incluindo todos os indivíduos com pelo menos uma idade igual ao limite inferior). O detalhe da coluna no CSV está esperando a string FIXED(para um parâmetro que não segue uma distribuição) ou um dos IDs de string das distribuições (Weibull, Gamma, Normal, Lognormal, Uniform). Parameter\_1 está esperando o valor do parâmetro (if FIXED) ou o primeiro parâmetro da função gama para a distribuição dada. Parâmetro\_2 é usado apenas se Detalhe for uma distribuição e fornece o segundo parâmetro da função gama para a distribuição fornecida.

Todos os parâmetros podem ter valores diferentes para determinadas categorias de idade, mas:

*   **Transmission\_human** (correspondendo a allow\_transmission\_humanin Model/Parameters.gaml), permitindo a dinâmica de transmissão de humano para humano,
*   **Transmission\_building** (correspondendo a allow\_transmission\_buildingin Model/Parameters.gaml), permitindo a dinâmica de contaminação ambiental,
*   **Successful\_contact\_rate\_building** (correspondendo a successful\_contact\_rate\_buildingin Model/Parameters.gaml), o edifício de transmissão para humanos ocorrendo devido à contaminação ambiental,
*   **Basic\_viral\_decrease** (correspondendo a basic\_viral\_decreasein Model/Parameters.gaml), a diminuição ao longo do tempo na carga viral no ambiente, não pode ser dependente da idade por razões óbvias.

Os valores padrão para os diferentes parâmetros são armazenados no arquivo Parameters/Epidemiological Parameters.csv.

### Geração de população sintética

Assim que o espaço de trabalho for criado, o GAMA será aberto e você verá sua primeira janela . GAMA é baseado no Eclipse e reutiliza a maioria de suas metáforas visuais para organizar o trabalho do modelador. A janela principal é então composta por várias partes , que podem ser visualizações ou editores , e são organizadas em uma perspectiva . GAMA propõe 2 perspectivas principais: Modelagem , dedicada à criação de modelos, e Simulação , dedicada à sua execução e exploração. Outras perspectivas estão disponíveis se você usar modelos compartilhados.

##### Parametrização do gerador embutido

O gerador padrão fornecido com o COMOKIT utiliza um arquivo de configuração para definir as principais variáveis ​​do algoritmo. Para defini-los de acordo com um estudo de caso, ele deve ser criado e colocado na pasta do estudo de caso, e nomeado Population parameter.csv, com uma primeira coluna correspondendo ao nome do parâmetro e uma segunda coluna ao valor fornecido. A lista abaixo detalha todos os parâmetros que podem ser definidos neste arquivo com seus valores padrão quando são omitidos:

*   **male\_ratio**: a probabilidade de ser homem ( 1 - male\_ratiodá a probabilidade de ser mulher). O padrão é 21/41
*   **proba\_active\_family**: a probabilidade de criar uma família de duas ou mais pessoas ( 1 - proba\_active\_familysendo a probabilidade de criar uma única família individual). O padrão é0.95
*   **number\_children\_mean**: o número médio (valor esperado) de crianças por família. O padrão é2.0
*   **number\_children\_std**: o desvio padrão (variância) para determinar o número de crianças por família. O padrão é0.5
*   **number\_children\_max**: o número máximo de crianças por família. O padrão é3
*   **proba\_grandfather**: a probabilidade de incluir o avô no domicílio. O padrão é0.2
*   **proba\_grandmother**: a probabilidade de incluir a avó no agregado familiar. O padrão é0.3
*   **retirement\_age**: o limite de idade para a aposentadoria. O padrão é55
*   **max\_age**: a idade máxima que um agente pode ter na inicialização. O padrão é100
*   **nb\_friends\_mean**: o número médio (valor esperado de um gaussiano) de amigos por agente individual. O padrão é5.0
*   **nb\_friends\_std**: o desvio padrão (variância de um Gaussiano) para determinar o número de amigos por indivíduo. O padrão é3.0
*   **nb\_classmates\_mean**: número médio de colegas com os quais um indivíduo terá contato próximo. O padrão é10.0
*   **nb\_classmates\_std**: desvio de posição do número de colegas com os quais um indivíduo terá contato próximo. O padrão é5.0
*   **nb\_work\_colleagues\_mean**: número médio de colegas de trabalho com os quais um indivíduo terá contato próximo. O padrão é5.0
*   **nb\_work\_colleagues\_std**: desvio de posição do número de colegas de trabalho com os quais um Indivíduo terá contato próximo. O padrão é3.0
*   **proba\_work\_at\_home**: a probabilidade de fazer trabalho remoto. O padrão é0.05
*   **proba\_unemployed\_M**: probabilidade de um agente individual do sexo masculino estar desempregado. O padrão é0.03
*   **proba\_unemployed\_F**: probabilidade de uma agente individual mulher estar desempregada. O padrão é0.03

##### Harmonização de dados baseada em arquivo

A fim de microdados uso para inicializar a população sintético de agentes em COMOKIT, os utilizadores devem fornecer nomes de atributos e valores para age, sex, is\_unemployede household\_id Individualatributos. Na versão 1.0.1 do COMOKIT, essas informações devem ser fornecidas diretamente na globalseção no GAML. Abaixo estão listadas as variáveis ​​que devem ser substituídas para harmonizar os microdados com o COMOKIT:

*   **age**: atribui o nome da variável de idade dos microdados a age\_var(ou seja age\_var <- "age\_var\_name\_in\_csv") e o mapeamento de valores em age\_map(por exemplo age\_map <- \["0-14"::\[0,14\],"15-45"::\[15,45\],"46+"::\[46,120\]\])
*   **sex**: atribui o nome da variável de sexo de microdados a sex\_var(ou seja sex\_var <- "sex\_var\_name\_in\_csv") e o mapeamento de valores em sex\_map(por exemplo sex\_map <- \["man"::0,"woman"::1\])
*   **is\_unemployed**: atribui o nome do status de emprego de microdados para unemployed\_var(por exemplo unemployed\_var <- "employement\_var\_name\_in\_csv") e o mapeamento de valores em unemployed\_map(por exemplo unemployed\_map <- \["active"::false,"inactive"::true,"unemployed"::true\])
*   **household\_id**: atribui o nome do identificador doméstico de microdados para householdID(ou seja householdID <- "household\_id\_name\_in\_csv")

Cada um possui um método integrado para obter um valor padrão quando os dados estão faltando ou com codificação incorreta. A idade será desenhada uniformemente \[0,max\_age\]( max\_agesendo uma variável do COMOKIT que pode ser encontrada em Parameters.gaml), Sexo escolhido de acordo com uma probabilidade de 0,512 (proporção de 105 homens para 100 mulheres) e uma taxa de desemprego de 0,03 (ou seja, mesma taxa que em gerador embutido). Quando nenhum identificador de família é fornecido nos microdados, o COMOKIT constrói famílias como o gerador embutido faz, exceto que seleciona indivíduos relevantes da amostra em vez de criá-los.

### Agenda sintética

O gerador de agenda sintética fornecido com o COMOKIT utiliza dois arquivos: um arquivo de configuração e um arquivo de atividades.

##### Arquivo de configuração de agenda sintética

O arquivo de configuração é usado para definir as variáveis-chave do algoritmo. Para defini-los de acordo com um estudo de caso, ele deve ser criado e colocado na pasta do estudo de caso, e nomeado Agenda parameter.csv, com uma primeira coluna correspondendo ao nome do parâmetro e uma segunda coluna ao valor fornecido. A lista abaixo detalha todos os parâmetros que podem ser definidos neste arquivo com seus valores padrão quando são omitidos:

*   **non\_working\_days**: Lista dos dias não úteis (1: segunda-feira, 7: domingo). O padrão é \[7\]
*   **work\_hours\_begin\_min**: o valor mínimo da hora de trabalho inicial (entre 0 e 23). O padrão é 6
*   **work\_hours\_begin\_max**: o valor máximo da hora de trabalho inicial (entre 0 e 23). O padrão é 10
*   **work\_hours\_end\_min**: o valor mínimo da hora de trabalho final (entre 0 e 23). O padrão é 15
*   **work\_hours\_end\_max**: o valor máximo da hora de trabalho final (entre 0 e 23). O padrão é 18
*   **school\_hours\_begin\_min**: o valor mínimo para a hora escolar de início (entre 0 e 23). O padrão é 7
*   **school\_hours\_begin\_ma**: o valor máximo para a hora escolar de início (entre 0 e 23). O padrão é 9
*   **school\_hours\_end\_min**: o valor mínimo para a hora letiva final (entre 0 e 23). O padrão é 15
*   **school\_hours\_end\_max**: o valor máximo para a hora escolar final (entre 0 e 23). O padrão é 18
*   **first\_act\_hour\_non\_working\_min**: Para dias de folga (ou pessoas que não trabalham), hora mínima para o início da primeira atividade (entre 0 e 23). O padrão é 7
*   **first\_act\_hour\_non\_working\_min**: Para jornada de descanso (ou pessoas que não trabalham), hora máxima de início da primeira atividade (entre 0 e 23). O padrão é 10
*   **lunch\_hours\_min**: o valor mínimo para o início da hora do almoço (entre 0 e 23). O padrão é 11
*   **lunch\_hours\_max**: o valor máximo para o início da hora do almoço (entre 0 e 23). O padrão é 13
*   **max\_duration\_lunch**: a duração máxima (em horas) da hora do almoço. O padrão é 2
*   **max\_duration\_default**: a duração máxima (em horas) de outras atividades. O padrão é 3
*   **min\_age\_for\_evening\_act**: a idade mínima do indivíduo para realizar uma atividade após a escola. O padrão é 13
*   **nb\_activity\_fellows\_mean**: o número médio de bolsistas por atividade. O padrão é 3.0
*   **nb\_activity\_fellows\_std**: o desvio padrão do número de bolsistas por atividade. O padrão é 2.0
*   **max\_num\_activity\_for\_non\_working\_day**: o número máximo de atividades por dia não útil. O padrão é 4
*   **max\_num\_activity\_for\_unemployed**: o número máximo de atividades por dia para o indivíduo desempregado. O padrão é 3
*   **max\_num\_activity\_for\_old\_people**: o número máximo de atividades por dia para o aposentado. O padrão é 3
*   **proba\_activity\_evening**: a probabilidade de as pessoas terem uma atividade após o trabalho. O padrão é 0.7
*   **proba\_lunch\_outside\_workplace**: probabilidade de almoçar fora do local de trabalho (casa ou restaurante). O padrão é 0.5
*   **proba\_lunch\_at\_home**: se almoçar fora do local de trabalho, probabilidade de almoçar em casa. O padrão é 0.5
*   **proba\_work\_outside**: a probabilidade de um indivíduo trabalhar fora da área considerada. O padrão é 0.0
*   **proba\_go\_outside**: a probabilidade de um indivíduo realizar uma atividade fora da área considerada. O padrão é 0.0
*   **building\_neighbors\_dist**: a distância máxima (em metros) do bairro considerado para a atividade de “visita a vizinhos”. O padrão é 500.0

##### Arquivo de atividade

O arquivo de atividades é utilizado para definir, de acordo com a idade do Indivíduo e a categoria de sexo, os pesos dos diferentes tipos de atividade (quanto maior o peso, maior a chance de realizar essa atividade). Para defini-lo de acordo com um estudo de caso, ele deve ser criado e colocado na pasta de estudo de caso, e nomeado Activity type weights.csv. A tabela abaixo mostra um exemplo de arquivo:

Idade min

Idade máx.

sexo

visitando vizinho

amigo visitando

comendo

Shopping

lazer

atividade externa

esporte

outra atividade

0

10

0

1.0

1.0

0,5

0,5

1.0

2.0

1.0

0,1

0

10

1

1.0

1.0

0,5

0,5

1.0

2.0

1.0

0,1

11

18

0

0,2

0,5

1.0

0,5

2.0

2.0

1.0

0,1

11

18

1

0,2

0,5

1.0

0,5

2.0

2.0

1.0

0,1

19

60

0

1.0

1.0

1.0

1.0

2.0

1.0

1.0

1.0

19

60

1

1.0

1.0

1.0

2.0

2.0

1.0

1.0

1.0

61

120

0

2.0

2.0

0,5

1.0

0,5

0,5

0,2

2.0

61

120

1

2.0

2.0

0,5

2.0

0,5

0,5

0,1

2.0

### Para vincular tipos de construção e atividades

A agenda sintética dos agentes prevê a utilização do tempo de acordo com uma sequência de atividades a serem realizadas nos edifícios. Para escolher a construção apropriada correspondente às suas atividades, é necessário determinar os tipos de construção relacionados ao estudo de caso e anexar esses tipos a uma atividade.

##### Tipos de construção

O COMOKIT fornece tipos de edifícios embutidos, muitos dos quais foram retirados da nomenclatura OSM . Eles são armazenados no Paramaeters/Building type per activity type.csvarquivo, com a primeira coluna representando o tipo de atividade e as seguintes para os tipos de construção correspondentes. Por exemplo, padrão fornecido tipo de construção para a staying\_at\_homeatividade são: " "(string vazia), yes, house, manor, apartments, caravan, hostel, homee Tent Shelter. Para qualquer tipo ausente, ou seja, buildings.shparquivo de estudo de caso em que o tipo de local de origem não está na lista anterior, você pode ter que adicionar em uma nova coluna o nome do tipo correspondente. Portanto, o COMOKIT será capaz de vincular tipos de atividades a tipos de edifícios personalizados.

##### Arquivo de construção

O arquivo de construção é usado para definir as preferências do agente para tipos de construção de acordo com idade e sexo. Quanto mais altos os pesos, mais alto o agente individual tende a realizar atividades dentro deste tipo particular de edifício. Por exemplo, os agentes podem realizar uma atividade de lazer em vários tipos de edifícios, incluindo cinema, karaokê, coffeshops e muitos mais definidos em Building per type activity type.csv(consulte a seção Atividade para construção ). Nesse sentido, os pesos atribuídos ao tipo de edifício irão determinar a probabilidade correspondente de realizar uma atividade de lazer em um determinado edifício. Qualquer tipo de construção ausente receberá um peso igual a 1.0.

Quanto ao arquivo de atividade, o arquivo de construção deve ser criado e colocado em uma pasta de estudo de caso e nomeado Building type weights.csv. A tabela abaixo mostra um exemplo de snippet de um conteúdo de arquivo:

Idade min

Idade máx.

sexo

Parque infantil

Parque

cinema

local de culto

0

10

0

1.0

1.0

0,5

0,5

0

10

1

1.0

1.0

0,5

0,5

11

18

0

0,2

0,5

1.0

0,5

11

18

1

0,2

0,5

1.0

0,5

19

60

0

1.0

1.0

1.0

1.0

19

60

1

1.0

1.0

1.0

2.0

61

120

0

2.0

2.0

0,5

1.0

61

120

1

2.0

2.0

0,5

2.0

### Redefinindo os valores dos parâmetros

Como um conselho geral, os parâmetros in Parameters.gamle variáveis ​​(por exemplo, in Global.gaml) do COMOKIT devem ser redefinidos nos modelos do usuário: é uma boa prática redefini-los em uma globalseção de um arquivo GAML criado pelo usuário. Por exemplo, para redefinir o número de indivíduos infectados e recuperados no início de uma simulação, abra ou crie um novo arquivo GAML, importe todos os arquivos necessários do COMOKIT e atribua novos valores como segue:

> global {  
> int num\_infected\_init <- 10;  
> int num\_recovered\_init <- 500;  
> }

Como orientação geral, não altere os valores dos parâmetros diretamente no código COMOKIT, mas sim em seu próprio modelo (que importa o COMOKIT). Este conselho não é obrigatório e modificar sua versão local do COMOKIT é funcional. No entanto, por uma questão de clareza, é recomendado redefinir os parâmetros / variáveis ​​de seu interesse, em um arquivo criado pelo usuário específico do modelo.

##### Calibração do valor da taxa de transmissão ( β )

O parâmetro β , referido Successful\_contact\_rate\_humanno arquivo Epidemiological Parameters.csv, que representa a taxa de transmissão ao longo de um dia de Covid-19 no COMOKIT, determina a probabilidade de qualquer agente infeccioso infectar um suscetível durante um contato. É dividido em β\_1 e β\_2 com índices que representam a taxa de transmissão para sintomáticos e assintomáticos, respectivamente (consulte TDO Completo ). O parâmetro Factor\_asymptomaticdefine o peso aplicado a β\_1 para obter β\_2 ; o que significa que podemos nos concentrar em β como um parâmetro autônomo (ou seja, como é β\_1 a partir do qual β\_2é derivado de). Seu valor pode ser calibrado para reproduzir um determinado R0 , usando o BetaCalibration.gamlarquivo. O processo é duplo: primeiro é necessário saber a taxa de contato real dentro do seu modelo e, em seguida, a segunda etapa torna possível extrair o melhor valor β para reproduzir um dado fator R0 , usando uma aproximação da taxa de contato produzida no Primeiro passo.

O experimento batch\_Contact\_Trackingfaz uso do No Containment.gamlmodelo para resumir o padrão de contato do agente: quantos contatos por dias da semana e finais de semana, valores médios e medianos. O único parâmetro necessário é a duration\_xpvariável float que fornece a duração de uma execução no tempo simulado (o padrão é um mês). Os valores são estimados com base nas replicações do modelo (sem contenção, surto desimpedido), que podem ser alterações (12 por padrão). Além do número de contatos, o experimento também estima um valor β (vamos chamá-lo de β ' ) com base na média / mediana do contato por etapa e um dado R0 : β' é igual a R0dividido pela duração do período infeccioso, dividido pelo número de contatos por dia. Esses valores são armazenados em um arquivo csv COMOKIT/beta\_output/Contact\_and\_Beta.csve podem ser usados ​​para calibrar ainda mais β

O experimento estimate\_betatorna possível refinar ainda mais o valor de β de acordo com o padrão de contato dentro do COMOKIT. Na verdade, a primeira estimativa computada de β não leva em consideração o tipo de agentes que estão em contato, embora $ \\ beta $ só seja significativo quando um agente infeccioso encontra um suscetível. A dinâmica do modelo por trás da calibração de β é uma configuração muito simplificada, sem representação espacial explícita e número de contato controlado com base no valor previamente estimado: os agentes podem estar em contato com qualquer outro agente, quase como em um modelo de compartimento, e eliciar uniformemente um número n de agentes para atender durante uma etapa da simulação. Por padrão nserá o número médio de contato por etapa calculado usando o batch\_Contact\_Trackingexperimento. Ao final de uma simulação, o número de reprodução real (chamado Re ) é calculado como a média do número de agente infectado por qualquer agente infeccioso, excluindo aqueles que não disseminam a doença. A adequação do processo de calibração é simplesmente a distância euclidiana entre R0 e Re.

### Aplicando COMOKIT

Para usar o COMOKIT o software GAMA deve estar instalado. Após isso, é possível aplicar o COMOKIT para explorar o impacto das políticas de controle em um determinado estudo de caso (um estudo de caso definido por sua localização geográfica e limites, possivelmente dados GIS sobre o ambiente construído e possivelmente dados populacionais).

##### Duplique o COMOKIT Template Projectem seu espaço de trabalho

Ao definir um novo estudo de caso, a maneira mais fácil de proceder é criar um novo projeto, que contém os arquivos de modelo específicos (extensões do modelo base, novos experimentos, etc.), os conjuntos de dados contendo os diferentes dados de entrada do estudo de caso e outros ativos relacionados ao estudo de caso.

O COMOKIT fornece um projeto de modelo padrão (ou seja, não funcional per se ) que define o layout básico de um projeto COMOKIT e fornece modelos para construir novos experimentos.

A primeira etapa é duplicar (e renomear) esse projeto-modelo para que ele se torne um novo projeto na User modelsseção da área de trabalho.

Localize-o primeiro (no Library modelsou no User modelsdependendo da instalação do COMOKIT):

![](assets/img/comokit/apply_comokit_1.png)

Copie todo o projeto:

![](assets/img/comokit/apply_comokit_2.png)

Cole-o em User models:

![](assets/img/comokit/apply_comokit_3.png)

Verifique se está colocado corretamente:

![](assets/img/comokit/apply_comokit_4.png)

### Crie um novo estudo de caso

Para declarar ou aplicar um experimento a um novo estudo de caso, o COMOKIT requer um conjunto de dados mínimo que deve ser, pelo menos, composto de:

**Dados espaciais:**

*   **boundary.shp** \[Obrigatório\]: este arquivo deve conter o limite do estudo de caso. É o único arquivo absolutamente necessário para definir um novo estudo de caso. Mais informações sobre shapefiles e repositórios estão disponíveis aqui ou usando o repositório DIVA . Vídeos mostrando como baixar Shapefiles para uma área específica também estão disponíveis aqui e aqui .
*   **buildings.shp** \[Opcional\]: este arquivo deve conter os edifícios do estudo de caso. Os edifícios são no COMOKIT os locais onde são realizadas as atividades individuais. A tabela de atributos do arquivo de forma deve conter uma coluna nomeada typecontendo o tipo de edifício de acordo com as especificações OSM . Se as construções não estiverem disponíveis para o estudo de caso, o COMOKIT propõe um modelo (in COMOKIT/Utilities/Generate GIS Data.gaml) que solicita servidores OSM com relação à área definida em boundary.shpe tenta construir o buildings.shparquivo automaticamente. Este breve vídeo irá guiá-lo através deste processo:

Você pode encontrar exemplos de conjuntos de dados completos na pasta de conjuntos de dados padrão incluída no COMOKIT (pasta COMOKIT/Datasetsem seu espaço de trabalho) ou no repositório de conjuntos de dados adicionais .

**Dados demográficos:**

*   **population.csv** \[Opcional\]: um arquivo que contém indivíduos com alguns atributos básicos, ou seja, idade, sexo, situação profissional e identificador domiciliar. Se este arquivo não estiver presente , a população será gerada com base nas edificações disponíveis.
*   **satellite.png e satellite.pgw** \[Opcional\]: se os modeladores desejam adicionar uma imagem de fundo georreferenciada (por exemplo, do GoogleMap).

**Parâmetros:**

Os parâmetros dos diferentes submodelos podem ser especificados, seja no código GAML do novo experimento ou em seus próprios arquivos de configuração. Veja como fazer isso nesta página .

### Crie uma nova experiência

No novo projeto criado após o modelo, escolha criar um novo arquivo de modelo. O GAMA detectará os templates presentes em seu projeto e se proporá a utilizar um deles como base para o novo experimento.

Crie um novo arquivo de modelo (ainda não é um novo arquivo de experimento: os arquivos de modelo são mais flexíveis):

![](assets/img/comokit/new_experience.png)

Vários modelos (correspondentes aos presentes em ( Your Project/templates) são propostos além dos básicos:

![](assets/img/comokit/new_experience2.png)

O novo modelo é colocado automaticamente na modelssubpasta. Se o conjunto de dados for criado e localizado corretamente, o experimento que ele define pode ser executado imediatamente.

![](assets/img/comokit/new_experience3.png)

*   [](mailto:gamacomokit@gmail.com)
*   [](https://github.com/gamacomokitunb)