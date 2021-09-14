Descrevemos nesta página o modelo COMOKIT (versão 1.0.1) usando o protocolo ODD padrão
--------------------------------------------------------------------------------------

Para visualizar a descrição completa [clique aqui](https://comokit.org/ressources/ODD-COMOKIT_v1.0.1.pdf)

### Visão geral

##### Propósito

Este modelo visa simular e comparar a aplicação das políticas de mitigação da propagação do COVID-19 à escala de uma comunidade fechada, sendo a transmissão da doença modelada à escala individual. Seu objetivo é apoiar decisores e pesquisadores na resposta a questões como: A contenção de um bairro é mais eficaz do que a de uma cidade inteira? Fechar escolas diminui os picos de transmissão? Como o uso de máscaras afeta a dinâmica da epidemia? Quanto tempo um bloqueio deve durar idealmente? Que proporção da população deve ser autorizada a realizar atividades durante um bloqueio?

Vários estudos de caso são fornecidos com o modelo: duas comunidades vietnamitas de Son Loi (Vinh Phuc, Vietnã) e Thua Duc (Ben Tre, Vietnã); a pequena cidade de Castanet Tolosan (perto de Toulouse, França); e uma amostra de dados abstratos.

Além desses estudos de caso, o modelo foi projetado como uma estrutura genérica o suficiente para ser aplicada a qualquer estudo de caso, desde que os dados de entrada corretos sejam fornecidos. Em particular, existe um modelo de template pronto para ser reutilizado para começar a aplicar o COMOKIT em um novo conjunto de dados (veja mais em setupYourOwn )

##### Entidades, variáveis ​​de estado e escalas

###### BALANÇAS

O modelo de simulação foi projetado para ser executado na escala de uma comunidade (cerca de 10km2 e 10k habitantes), mas não há limitação na escala do modelo, exceto o poder do computador a ser simulado. As menores unidades espaciais consideradas são edifícios individuais.

As simulações não são iniciadas a partir de uma data de início específica, mas sim a partir da introdução dos primeiros casos infectados na população e vão até o fim da epidemia. A etapa de simulação é definida para 1 hora.

###### ENTIDADES

A entidade central do modelo são os _Individual_ agentes (ou espécies): representam os habitantes individuais da comunidade com suas características individuais (idade, sexo, situação de emprego) e sua situação epidemiológica e variáveis ​​relacionadas. Eles realizam suas atividades diárias de acordo com sua agenda pessoal. Esta agenda é um conjunto gerado Activityque pode ser partilhado por várias pessoas (por exemplo, ir a um restaurante com alguns amigos), dependendo da idade e do estatuto familiar do Individualagente. Individualos atributos dos agentes incluem seus parentes (ou seja, a família), seus amigos, seus colegas (ou colegas de classe) e sua casa, local de trabalho e escola Building.

_Building_ agentes são entidades espaciais onde os _Individual_ agentes podem realizar um Activity, seja isso Activitydependendo do _Building_ tipo. Dois _Building_ tipos especiais foram definidos por terem um papel importante na simulação:, outsideque representa tudo fora da área de estudo, e Hospital, onde _Individual_ agentes enfermos com sintomas críticos podem ser contidos e curados.

O Individualcomportamento de hora em hora é impulsionado por seu atributo de agenda que se associa a algumas horas do dia e Activity. Individualstêm preferências por atividades que podem ser parametrizadas de acordo com sua idade e sexo: para uma atividade de lazer, uma criança pode preferir ir a um centro de jogos enquanto uma pessoa mais velha pode preferir ir ao cinema. O Buildinglocal para realização de uma atividade pode ser eliciado de forma aleatória (uniformemente), escolhendo o mais próximo, ou seguindo uma probabilidade em função negativa da distância e função positiva da área do local visado.

Também definimos específicas adicionais Activityespécies para representar os principais tipos clássicos de Activity: visiting\_neighbor, working, staying\_home, studying, visiting\_friend. Claro, as atividades aduaneiras também podem ser criadas a partir das Activityespécies genéricas .

##### Visão geral do processo e programação

A dinâmica do modelo pode ser resumida em três dinâmicas principais: a dinâmica da epidemia, as atividades horárias dos _Individual_ agentes e a dinâmica de adoção e aplicação de políticas.

Considerando a dinâmica da epidemia, há dois caminhos diferentes de infecção para _Individual_ agentes: quer através _Individual_ Para- _Individual_ transmissão, ou através de persistência do vírus no meio ambiente.

Uma etapa de simulação começa com os _Individual_ agentes verificando se estão infectados ou infectados Individuals. Eles então atualizam seu status epidêmico e seu comportamento individual relacionado ao uso de máscaras. Em seguida, eles executam suas atividades diárias (dependendo das Authoritylicenças). Finalmente, o Authorityagente verifica sua corrente Policye a aplica.

### Conceitos de Design

##### Princípios básicos

No que diz respeito à dinâmica epidemiológica, contamos com um modelo SEIR com estado infeccioso que pode ser pré-sintomático, sintomático ou assintomático, com certo grau de sobrevivência do vírus no meio ambiente.

O Individualcomportamento dos agentes é descrito usando uma abordagem baseada em atividades: as pessoas têm um conjunto de atividades associadas a algumas horas do dia. Esta agenda faz com que os agentes se movam de Buildingpara Building(devido ao passo de 1 hora da simulação).

##### Interação

Individualos agentes podem infectar outros _Individual_ agentes diretamente por contato ou indiretamente por meio da contaminação de edifícios: o vírus pode sobreviver Buildingpor um período de tempo. As interações entre os _Individual_ agentes e os Authorityagentes ocorrem em ambas as direções.

##### Coletivos

Individualos agentes fazem parte de vários coletivos de agentes: parentes, amigos, colegas, companheiros de atividade. No entanto, esses coletivos não são agentificados com um comportamento específico. O único impacto é na transmissão em um mesmo building. A ideia principal é que os indivíduos no mesmo edifício não terão o mesmo número de contatos com todos os indivíduos em um edifício (de trabalho ou residencial). Portanto, eles têm mais chances de infectar colegas ou parentes próximos.

### Detalhes

##### Gerador de população sintética embutido

A população sintética de agentes compreende três dimensões de atributos de agentes a serem gerados: variáveis ​​demográficas , incluindo age, sexstatus de emprego ( is\_unemployed) e domicílios ( household\_id), variáveis ​​de rede social , incluindo as listas de friends, colleagues or classmates, e por último variáveis ​​de mobilidade, incluindo cronograma de atividade e locais de atividade correspondentes ( agenda\_week) Nesta versão do modelo, apenas variáveis ​​demográficas podem ser inicializadas a partir de um arquivo csv externo gerado por um gerador de população sintético externo. As outras variáveis ​​são geradas a partir de um gerador embutido COMOKIT.

Para o gerador de população sintética externa, optamos por usar o gerador Gen \* (que também pode ser acoplado à plataforma GAMA ):

> Chapuis, K., Taillandier, P., Renaud, M., & Drogoul, A. (2018). Gen \*: um kit de ferramentas genérico para gerar populações sintéticas espacialmente explícitas. International Journal of Geographical Information Science, 32 (6), 1194-1210.

##### Agenda sintética

Cada agente do modelo tem seu próprio conjunto de atividades organizadas em tempo hábil, ou seja, uma agenda sintética. A geração das agendas é baseada nos atributos demográficos do agente, como sexo, idade e situação empregatícia, e na especificação dos dias úteis e folgas durante a semana.

### Submodelos

##### Submodelo epidemiológico

O modelo epidemiológico é baseado no modelo SEIR com um estado infeccioso que pode ser pré-sintomático, sintomático ou assintomático. Uma vez que o período infeccioso termina, os _Individual_ agentes alcançam o estado Removido (R), representando o fato de que o Individualfoi infectado, mas não é mais infeccioso. Para representar os óbitos e recuperações, decidimos considerar o estado clínico atual do agente individual: quando se tornar sintomático, Individualprimeiro precisará de internação e depois (com probabilidade dada) de UTI. Caso o agente individual não seja encaminhado para um Hospitalantes do término do prazo previsto com necessidade de UTI, será considerado morto por falta de tratamento. No caso, foi para a UTI quando precisou, tem probabilidade de se recuperar.

Os vários períodos (de incubação ...) e probabilidades são Individualdependentes e são escolhidos aleatoriamente de acordo com várias distribuições.

##### Atividades diárias

Uma vez que as agendas semanais e diárias tenham sido criadas na inicialização, os _Individual_ agentes só precisam obter, a cada etapa da simulação, o Activitycorrespondente ao dia e hora atuais, solicitar Authorityautorização do agente para executá-la, encontrar um buildingassociado ao Activity, e movê-lo. . Além disso, o agente perguntará Authorityao número de pessoas com quem pode realizar o trabalho Activity.

##### Instituições

O Authorityagente é responsável por aplicar uma ou várias políticas de mitigação em todo o estudo de caso ou em alguns espaços locais. As políticas podem impactar a simulação de duas maneiras. A cada etapa, o Authoritypode realizar de forma proativa algumas ações codificadas na política, por exemplo, realizar um determinado número de testes na população. Por outro lado, cada Individualagente pergunta Authorityse tem permissão para executar um determinado Activity. Nesse caso, o Authorityfará sua escolha com base no que é permitido por suas políticas atualmente aplicadas.