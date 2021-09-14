    Gama COMOKIT         

[GAMA COMOKIT](index.html) Menu

*   [Início](index.html)
*   [Sobre o projeto](about.html)
*   [Documentação](document.html)
*   [Contato](contact.html)

Descrição do modelo COMOKIT
===========================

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

### Iniciando o GAMA

Para iniciar o GAMA pela primeira, basta executar o aplicativo "Gama.exe" no Windows, "Gama.app" no MacOSX e "Gama" no Linux. O aplicativo está localizado na pasta chamada "GAMA\_1.8" após descompactar os arquivos baixados.

Caso ocorra erros, consulte as instruções de instalação ou [solução de problemas no site oficial do Gama.](https://gama-platform.github.io/wiki/Troubleshooting)

### Iniciar o aplicativo a partir da linha de comando

Observe que o GAMA também pode ser iniciado de duas outras maneiras diferentes:

Para execução no modo Headless, consulte [a página do Gama](https://gama-platform.github.io/wiki/Headless).

Pelo terminal, usando um caminho para um arquivo de modelo e o nome ou número de um experimento, a fim de permitir a execução deste experimento diretamente (observe que os dois argumentos são opcionais: se o segundo for omitido, o arquivo é importado para a área de trabalho se ainda não estiver presente e aberto em um editor; se ambos forem omitidos, GAMA é iniciado como de costume):

Gama.app/Contents/MacOS/Gama path\_to\_a\_model\_file#experiment\_name\_or\_number no Mac OS X

Gama path\_to\_a\_model\_file#experiment\_name\_or\_number no Linux

Gama.exe path\_to\_a\_model\_file#experiment\_name\_or\_number no Windows

### Escolhendo um Espaço de Trabalho

Depois da tela inicial, o GAMA solicitará que você escolha um espaço de trabalho no qual armazenar seus modelos e seus dados e configurações associados. A área de trabalho pode ser qualquer pasta em seu sistema de arquivos na qual você tenha privilégios de leitura / gravação. Se você deseja que o GAMA lembre-se de sua escolha na próxima vez que executá-lo (pode ser útil se você executar o Gama na linha de comando), simplesmente marque a opção correspondente. Se esta caixa de diálogo não aparecer ao iniciar o GAMA, provavelmente significa que você herdou de um espaço de trabalho mais antigo usado com uma versão anterior do GAMA (e ainda "lembrado"). Nesse caso, será emitido um aviso para indicar que a biblioteca de modelos está desatualizada, oferecendo-lhe a possibilidade de criar um novo espaço de trabalho.

![](assets/img/install/install1.png)

Você pode inserir seu endereço ou navegar em seu sistema de arquivos usando o botão apropriado. Se a pasta já existe, ela será reutilizada (após um aviso se ainda não for um espaço de trabalho). Caso contrário, ele será criado. É sempre uma boa ideia, ao iniciar uma nova versão do GAMA pela primeira vez, criar um novo espaço de trabalho. Posteriormente, você poderá importar seus modelos existentes para ele. Não fazer isso pode levar a erros estranhos nos vários processos de validação.

![](assets/img/install/install2.png)

Quando você tenta escolher um espaço de trabalho usado com um anterior do GAMA, o seguinte pop-up aparecerá.

![](assets/img/install/install3.png)

### Página de boas-vindas

Assim que o espaço de trabalho for criado, o GAMA será aberto e você verá sua primeira janela . GAMA é baseado no Eclipse e reutiliza a maioria de suas metáforas visuais para organizar o trabalho do modelador. A janela principal é então composta por várias partes , que podem ser visualizações ou editores , e são organizadas em uma perspectiva . GAMA propõe 2 perspectivas principais: Modelagem , dedicada à criação de modelos, e Simulação , dedicada à sua execução e exploração. Outras perspectivas estão disponíveis se você usar modelos compartilhados.

A perspectiva padrão na qual o GAMA é aberto é Modelagem . É composto por uma área central onde os editores GAML são exibidos, que é circundada por uma visualização do Navigator no lado esquerdo da janela, uma visualização Outline (vinculada ao editor aberto), a visualização Problems, que indica erros e avisos presente nos modelos armazenados na área de trabalho e em um console interativo, que permite ao modelador experimentar algumas expressões e obter um resultado imediato.

![](assets/img/boas_vindas.png)

Na ausência de modelos abertos anteriormente, GAMA exibirá uma página de boas - vindas (na verdade, uma página da web), a partir da qual você pode encontrar links para o site, documentação atual, tutoriais, etc. Esta página pode ser mantida aberta (por exemplo, se você quiser para exibir a documentação ao editar modelos), mas também pode ser fechado com segurança (e reaberto mais tarde no menu "Visualizações").

![](assets/img/boas_vindas2.png)

Veja mais informações sobre a instalação e execução do Gama em: [https://gama-platform.github.io/wiki/InstallationAndLaunching](https://gama-platform.github.io/wiki/InstallationAndLaunching)

### Espaço de trabalho, projetos e modelos

Assim que o espaço de trabalho for criado, o GAMA será aberto e você verá sua primeira janela . GAMA é baseado no Eclipse e reutiliza a maioria de suas metáforas visuais para organizar o trabalho do modelador. A janela principal é então composta por várias partes , que podem ser visualizações ou editores , e são organizadas em uma perspectiva . GAMA propõe 2 perspectivas principais: Modelagem , dedicada à criação de modelos, e Simulação , dedicada à sua execução e exploração. Outras perspectivas estão disponíveis se você usar modelos compartilhados.

Exceto quando executado no modo headless , GAMA não pode funcionar sem um espaço de trabalho válido .

O espaço de trabalho é organizado em 4 categorias , que são organizadas em projetos.

Os projetos presentes no espaço de trabalho podem ser armazenados diretamente nele (como subdiretórios), o que geralmente é o caso quando o usuário cria um novo projeto, ou vinculados a ele (portanto, o espaço de trabalho conterá apenas um link para o diretório de o projeto, supostamente em algum lugar no sistema de arquivos ou na rede). Um mesmo projeto pode ser vinculado a partir de diferentes espaços de trabalho.

Os arquivos de modelos GAMA são armazenados nesses projetos , que podem conter também outros arquivos (chamados de recursos ) necessários para o funcionamento dos modelos . Um projeto pode, é claro, conter vários arquivos de modelo , especialmente se eles estiverem importando uns aos outros, se representarem diferentes visualizações no mesmo tópico ou se compartilharem os mesmos recursos.

Veja mais informações sobre Espaço de trabalho, projetos e modelos em: [https://gama-platform.github.io/wiki/WorkspaceProjectsAndModels](https://gama-platform.github.io/wiki/WorkspaceProjectsAndModels)

### Editando modelos

A edição de modelos no GAMA é muito semelhante à edição de programas em um IDE moderno como o Eclipse . Depois de ter lançado o programa com sucesso , o usuário tem dois conceitos fundamentais à sua disposição: um espaço de trabalho , que contém modelos ou links para modelos organizados como uma hierarquia de arquivos em um sistema de arquivos, e o ambiente de trabalho (também conhecido como a janela principal ), que contém as ferramentas para criar, modificar e experimentar esses modelos.

O entendimento de como navegar no espaço de trabalho é abordado em outra seção e, para o propósito desta seção, precisamos apenas entender que ele está organizado em projetos , os quais contêm modelos e seus dados associados. Os projetos são categorizados posteriormente, no GAMA, em quatro categorias: Biblioteca de modelos , modelos de plug-in , modelos de teste ( modelos integrados enviados com GAMA e vinculados automaticamente a partir do espaço de trabalho) e modelos de usuário .

Veja mais informações sobre edição de modelos em: [https://gama-platform.github.io/wiki/EditingModels](https://gama-platform.github.io/wiki/EditingModels)

### Experimentos em execução

Executar um experimento é a única maneira, no GAMA, de executar simulações em um modelo. Os experimentos podem ser executados de maneiras diferentes.

*   A primeira, e mais comum, consiste em lançar um experimento na perspectiva da Modelagem, utilizando a interface do usuário proposta pela perspectiva da simulação para rodar as simulações.
*   A segunda forma, detalhada nesta página , permite lançar automaticamente um experimento ao abrir o GAMA, posteriormente utilizando a mesma interface de usuário.
*   A última forma, conhecida como execução de experimentos sem cabeça , não faz uso da interface do usuário e permite manipular o GAMA inteiramente a partir da linha de comando.

Todas as três maneiras são estritamente equivalentes em termos de cálculos (com exceção da última omitindo todos os cálculos necessários para renderizar simulações em monitores ou na IU). Eles simplesmente diferem pelo uso:

*   O primeiro é muito usado ao projetar modelos ou demonstrar vários modelos.
*   O segundo destina-se a ser usado ao demonstrar ou experimentar um único modelo.
*   O último é útil ao executar grandes conjuntos de simulações, especialmente em redes ou grades de computadores.

Veja mais informações sobre Experimentos em execução em: [https://gama-platform.github.io/wiki/RunningExperiments](https://gama-platform.github.io/wiki/RunningExperiments)

*   [](mailto:gamacomokit@gmail.com)
*   [](https://github.com/gamacomokitunb)