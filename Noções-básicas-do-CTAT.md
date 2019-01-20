# Noções básicas do CTAT

## Índice
1. [Visão geral da interface do CTAT](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#vis%C3%A3o-geral-da-interface-do-ctat)
2. [Tipos de tutores](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#tipos-de-tutores)
   1. [Tutores rastreadores de padrões](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#tutores-rastreadores-de-padr%C3%B5es)
   2. [Tutor Cognitivo (Jess)](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#tutor-cognitivo-jess)
   3. [Tutor Cognitivo (TDK)](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#tutor-cognitivo-tdk)
   4. [Simulando o estudante](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#simulando-o-estudante)
3. [Modos de autoria (Author Mode)](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#modos-de-autoria-author-mode)
   1. [Set Start State](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#set-start-state)
   2. [Demonstrate](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#demonstrate)
   3. [Test Tutor](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#test-tutor)
4. [Preferências do CTAT](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#prefer%C3%AAncias-do-ctat)
   1. [Espaço de trabalho do CTAT (Workspace)](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#espa%C3%A7o-de-trabalho-do-ctat-workspace)
   2. [Geral](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#geral)
   3. [Janela do grafo (janela *Graph*)](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#janela-do-grafo-janela-graph)
   4. [Novos grafos](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#novos-grafos)
   5. [Tutores em Java](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#tutores-em-java)
   6. [Logging](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#logging)
   7. [Ferramentas para Jess](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#ferramentas-para-jess)
   8. [Ferramentas externas](https://github.com/ravilapieri/test/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#ferramentas-externas)

## Visão geral da interface do CTAT

A interface do **Cognitive Tutor Authoring Tools (CTAT)** é composto de janelas modulares que são agrupadas e organizadas para formar *views* (plano de visualização). *View* (também chamada de "perspectiva") é uma coleção de janelas organizadas em um layout particular para uma tarefa específica. Dependendo da sua tarefa, talvez você queira ver algumas janelas na sua visualização, mas não outras.
Por padrão, o CTAT agrupou e organizou as janelas que provavelmente serão úteis para o tipo de tutor em que você está construindo. Isso significa que, quando você seleciona um tipo de tutor, sua visualização mudará automaticamente para exibir as janelas de ferramentas mais comumente usadas para o tipo de tutor selecionado. Para alternar exibições, selecione um novo tipo de tutor na caixa suspensa **Tutor Types**. Sua visualização deve ser atualizada para refletir a alteração.

![Plano de visualização para tutores rastreadores de padrões no CTAT](https://camo.githubusercontent.com/f0092801b98ed2f8f189fa42c93fe4c710084472/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f65742d70657273706563746976652e706e67)
##### Figura: Plano de visualização para tutores rastreadores de padrões no CTAT

Para modificar sua visão atual, você pode adicionar ou remover janelas, redimensionar as janelas atuais e/ou posicionar as janelas de maneira diferente dentro ou fora da janela principal do CTAT. (As janelas **Graph** não podem ser movidas para fora da janela principal do CTAT. Depois de personalizar sua visualização, ela será salva em seu arquivo de preferências para esse tipo de tutor, de modo que a abertura do CTAT mostre novamente a mesma visualização personalizada. Você pode personalizar a exibição de cada um dos tipos de tutores do CTAT).

## Tipos de tutores

O CTAT permite que você crie dois tipos principais de tutores: tutores rastreadores de padrões, que podem ser criados sem programação, mas requerem autoria específica do problema; e tutores cognitivos, que requerem programação de um modelo cognitivo de resolução de problemas do aluno, mas suportam tutoria através de uma série de problemas semelhantes.

![ Tipos de Tutor do CTAT](https://camo.githubusercontent.com/14b4c51893672cbea8d699ffd6412f153cc0b015/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f637461742d7475746f722d74797065732e706e67)
##### Figura: Tipos de Tutor do CTAT

Existem alguns fatores que podem influenciar sua decisão em relação ao tipo de tutor a ser construído:
* a complexidade dos problemas do tutor (isto é, os problemas que os estudantes resolvem enquanto trabalham com o tutor);
* se muitos problemas do mesmo tipo precisam ser desenvolvidos;
* quantas soluções alternativas existem para cada problema;
* se existem restrições de ordenação sutis nas etapas dentro dos problemas do tutor;
* se etapas posteriores em um problema dependem de etapas anteriores; e
* se a expertise interna em programação de IA está disponível para desenvolver um modelo cognitivo.

Se você é novo no processo de criação de um tutor, recomendamos começar com um tutor rastreador de padrões.
Para mais informações sobre os diferentes tipos de tutores, consulte a página [tipos de tutores]( http://ctat.pact.cs.cmu.edu/index.php?id=tutortypes) no site do CTAT.

### Tutores rastreadores de padrões

Um tutor rastreador de padrões é baseado em uma única representação de problema armazenada em um grafo de comportamento (um arquivo BRD, ou um arquivo de dados do *Behavior Recorder*). Você cria um grafo de comportamento primeiro definindo o estado inicial do problema na interface do aluno e armazenando o estado inicial no "start state" (ou seja, criando o primeiro nó no grafo de comportamento). Então, usando o *Behavior Recorder* incorporado ao CTAT, você demonstra etapas de solução de problemas na interface do aluno, criando links e estados que correspondem a cada etapa. Para saber mais, leia [tutores rastreadores de padrões]( https://github.com/CMUCTAT/CTAT/wiki/Example-tracing-Tutors).
Um tutor rastreador de padrões trabalha comparando as ações do aluno com as etapas registradas em um grafo. Se a ação do aluno for representada no grafo como uma ação correta, o tutor marcará a ação do aluno como correta; Se a ação do aluno for representada no grafo como uma ação incorreta ou se a ação do aluno não estiver no grafo, o tutor marcará a ação do aluno como incorreta. Além de armazenar se uma ação do aluno está correta ou não, o grafo de comportamento armazena uma representação da ordem das etapas, das mensagens de dicas, das mensagens de feedback de erro e de outros parâmetros. Para obter mais informações sobre arquivos de grafo de comportamento (BRD), consulte a página [grafos de comportamento no CTAT](https://github.com/CMUCTAT/CTAT/wiki/CTAT-Behavior-Graphs).

Por padrão, as seguintes ferramentas são mostradas quando o tipo *exemple-tracing tutor* (tutor rastreador de padrões) é selecionado:
* *Graph*
* *Group Editor*

A janela **Graph** é a única janela de ferramenta necessária para criar um tutor rastreador de padrões. Além disso, você precisará de uma interface de aluno construída em HTML (ou Java, ou Flash) para demonstrar o comportamento. (O **Group Editor** permite que você especifique se as etapas podem ser concluídas em qualquer ordem ou ordem sequencial.)
Para começar a criar um tutor rastreador de padrões, consulte [esta página]( https://github.com/sisotani/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es) ou experimente o tutorial [Construindo uma interface de estudante em HTML para adição de frações]( https://github.com/sisotani/CTAT/wiki/Construindo-uma-interface-de-estudante-em-HTML).

### Tutor Cognitivo (Jess)

Um Tutor Cognitivo é baseado em um modelo cognitivo baseado em regras do conhecimento de resolução de problemas do aluno (modelado em Jess). Esse modelo cognitivo é comumente aplicável a vários problemas no mesmo domínio. Você cria um modelo cognitivo escrevendo regras de produção que caracterizam a variedade de estratégias e equívocos que os alunos podem adquirir. (Os Tutores Cognitivos às vezes também são chamados de "Tutores de Regras de Produção", uma referência às regras de produção que você cria.)
Durante a resolução de problemas, o Tutor Cognitivo segue o aluno em um processo chamado rastreamento de modelo. No rastreamento de modelo, o sistema de tutoria mantém um modelo de solução de problemas que é 'rastreado' (comparado) com as ações do aluno. O feedback durante a resolução de problemas é dado com base no estado atual do modelo (também chamado de memória de trabalho) e nas regras que representam a cognição e a ação do aluno.

Por padrão, as seguintes ferramentas são mostradas quando o **Cognitive Tutor (Jess)** tipo é selecionado:
* Grafo
* Árvore do Conflito
* Editor WME
* Jess Console

![ Tutor Cognitivo do CTAT (Jess)]( https://camo.githubusercontent.com/0c88f059bbfc9a418c139f55ceddafb59921ba58/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6a6573732d70657273706563746976652e706e67)
##### Figura: Tutor Cognitivo do CTAT (Jess)

Essas ferramentas são explicadas em detalhes na seção [Ferramentas do Tutor Cognitivo (Jess)]( https://github.com/CMUCTAT/CTAT/wiki/Cognitive-Tutors-%28Jess%29#cognitive-tutor-jess-tools).

### Tutor Cognitivo (TDK)

> Nota: O tipo de tutor Cognitive Tutor (TDK) não é suportado nesta versão do CTAT.

Um Cognitive Tutor (TDK) é um tutor baseado na linguagem de regras de produção TDK (*Tutor Development Kit*). Esse tipo de tutor requer acesso a um mecanismo de regras LISP, que não está incluído no CTAT.

A linguagem de modelagem TDK foi usada para desenvolver os Tutores Cognitivos de Álgebra e Geometria.

### Simulando o estudante

> Nota: O tipo de tutor do aluno simulado não está disponível nesta versão do CTAT.

*Simulated Student*, ou *Sim St*, é um módulo CTAT que aprende habilidades cognitivas a partir de soluções modelo demonstradas por solucionadores de problemas humanos.
Usando o *Sim St*, um autor demonstra soluções para problemas em um domínio usando uma interface de estudante conectada ao CTAT. O aluno simulado observa essas demonstrações e gera um conjunto de regras de produção de Jess que reproduzem as etapas de solução de problemas demonstradas. Essas regras de produção são generalizações do comportamento observado. Se essas generalizações estiverem corretas - ou seja, implementações corretas da tarefa real que está sendo ensinada -, elas podem ser adicionadas ao modelo cognitivo como regras corretas. Se as generalizações são incorretas, mas "plausíveis" (no sentido de que um estudante pode adotar a concepção incorreta), elas podem ser adicionadas ao modelo cognitivo como regras de *buggy* (erros - conferir). Ambas as regras corretas e com bugs formam o modelo cognitivo de um Tutor Cognitivo, permitindo que o tutor execute suas funções usuais, a saber, o rastreamento de modelo e o andaime.
Mais informações sobre o *Simulated Student* podem ser encontradas na [página do projeto](http://www.simstudent.org/).

## Modos de autoria (Author Mode)

O CTAT possui três modos de criação para criar tutores. Como o desenvolvimento do tutor é inerentemente um processo iterativo, você provavelmente alternará os modos frequentemente ao criar um tutor.

![Author Mode no CTAT]( https://camo.githubusercontent.com/fe7ed805df72549abe26a0292cfd7725503b8fae/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f637461742d617574686f722d6d6f6465732e706e67)
##### Figura: *Author Mode* no CTAT

### Set Start State

No modo **Set Start State**, você define o estado inicial do problema do tutor interagindo com a interface do aluno. Cada problema tem um estado inicial que é mostrado como o primeiro estado no grafo de comportamento. Por exemplo, as frações especificadas (1/4 e 1/6) são definidas como o estado inicial no tutor de amostra *Fraction Addition*. **Set Start State** é o modo padrão para todos os novos grafos de comportamento.
Você deve definir um estado inicial para seu grafo antes de poder demonstrar etapas para o problema. Com a interface do aluno conectada a uma janela de grafo vazia, você insere ou seleciona valores na interface do aluno e, em seguida, cria o nó "estado inicial" no grafo.
Você pode modificar o estado inicial do problema a qualquer momento durante a criação. Para definir o estado inicial, selecione **Set Start State** na caixa suspensa no topo da janela do CTAT. O estado do tutor mudará para seu estado inicial, permitindo que você insira ou modifique valores na interface do aluno que será mostrada ao aluno.

> Cuidado: Alterar o estado inicial de um grafo existente não garante que os novos valores inseridos para o estado inicial sejam consistentes com os valores em todo o restante do grafo. Por exemplo, se você alterar os valores fornecidos no tutor de adição de fração, as outras etapas no grafo ainda se referirão à solução do problema antigo (adição de fração com os valores antigos fornecidos). Se este for o caso do seu tutor, edite o restante do tutor para que os valores fiquem consistentes ou recrie o grafo de comportamento (útil se for um problema curto com poucas etapas).

### Demonstrate

No modo **Demonstrate**, você demonstra a solução de problemas do aluno interagindo com a interface do aluno. As interações que você realiza na interface do aluno serão registradas no grafo de comportamento conectado à interface do aluno. Para cada interação, o gravador de comportamento cria um novo link entre o nó atual e o novo nó filho.
Qualquer sequência de ações demonstradas será registrada no grafo como uma única ramificação. Para criar novas ramificações (por exemplo, de um ponto no meio de uma ramificação existente), clique em um estado no grafo - a interface do aluno será atualizada para refletir esse estado - e demonstre um novo caminho.

### Test Tutor

**Test Tutor** é o modo que pré-visualiza como seu tutor se comportará ao interagir com os alunos. Neste modo, você pode testar como um aluno, tentando resolver um problema. Você também pode testar o tutor ou fazer alterações no grafo e/ou nas regras de produção.

## Preferências do CTAT

As preferências do CTAT controlam o comportamento do ambiente das *Authoring Tools*. Defina ou altere o seu *workspace* padrão (espaço de trabalho no CTAT) no topo da janela de preferências. As outras preferências são divididas em categorias funcionais:
* Geral
* Janela *Graph*
* Novos grafos
* Tutores em Java
* Logging
* Ferramentas para Jess
* Ferramentas Externas

Você pode alterar as configurações padrão dessas preferências para definir como deseja que as ferramentas funcionem. Abra a janela de preferências do CTAT escolhendo no menu **Tools > CTAT Preferences**. Todas as configurações de preferências são globais e as alterações são efetivadas imediatamente quando você clica nos botões **OK** ou **Apply**.

![Janela de preferências do CTAT]( https://camo.githubusercontent.com/29df0685c1ee1433f853f590eab2b9b8b47f80f9/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f637461742d707265666572656e6365732d77696e646f772e706e67)
##### Figura: Janela de preferências do CTAT

### Espaço de trabalho do CTAT (Workspace)

Esta configuração define a pasta na qual você armazena seus tutores. Normalmente, você configuraria seu *workspace* para ser a pasta **CTAT** da sua pasta sincronizada para o Google Drive ou o Dropbox.
Selecione um *workspace*: A pasta de nível superior padrão para arquivos criados durante a criação. Os caminhos relativos são relativos à pasta da qual a interface do aluno atual foi carregada. Se o valor estiver vazio ou nenhuma interface for carregada, o local será relativo ao diretório de trabalho atual.

### Geral

Essas opções definem o comportamento geral das ferramentas de criação.
**Mostrar caixa de diálogo *Tutor Type Save *:** Se ativada, a tentativa de salvar um grafo com um novo tipo de tutor solicitará a exibição de um diálogo de confirmação. Ativado por padrão.
**Pasta *Log Replay Tutors*:** A pasta de nível superior padrão para arquivos do tutor (interfaces de alunos e grafos de comportamento) armazenados localmente para suportar os recursos *Replay from Log* e *Replay from DataShop Export*. Se o valor é um caminho relativo, o seu relativo ao diretório atual onde as ferramentas de autoria (ou *Tutoring Service*) foi iniciado. O valor que "." ( ponto , por si só) indica este diretório.

### Janela do grafo (janela *Graph*)

Essas opções definem as configurações padrão para edição de grafos na janela **Graph**.
**Use Group Dragging**: Se ativado, arrastar um nó no grafo arrastará todos os nós filhos; caso contrário, apenas o nó será movido. Ativado por padrão.
**Allow Changing Preferred Path**: Se ativada, os links no grafo podem ser designados como preferenciais, personalizando o caminho preferencial de solução de problemas. Ativado por padrão.
**Enable Link Traversal Counts**: Se habilitado, o **Behavior Recorder** contará travessias de links no modo de demonstração e as exibirá no grafo. Desativado por padrão.
**Always Link Similar States**: Ao demonstrar um caminho alternativo, você pode demonstrar uma etapa que corresponda a outra etapa já registrada no grafo. Por padrão, o **Behavior Recorder** sempre perguntará se deseja vincular a um estado existente semelhante ou criar um novo estado. Se essa preferência estiver ativada, o **Behavior Recorder** nunca perguntará se você deve ou não vincular estados quando detectar que o estado atual da interface do aluno corresponde a um estado existente no grafo de comportamento; em vez disso, o gravador de comportamento sempre vinculará os estados semelhantes. Desativado por padrão.

### Novos grafos

Essas opções definem as configurações padrão a serem usadas para todos os novos grafos de comportamento criados por você. Por exemplo, se você preferir que todos os novos grafos permitam que o aluno execute as etapas em qualquer ordem por padrão, ative a opção **Unordered Mode** (modo não ordenado).

> Importante: se desejado, grafos individuais podem ter configurações que substituem essas preferências. Para alterar qualquer uma dessas configurações para um único grafo, consulte [Grafos de comportamento do CTAT]( https://github.com/CMUCTAT/CTAT/wiki/CTAT-Behavior-Graphs#behavior-graph-options).

* **Case Sensitive Exact Matching**: Se ativada, a entrada do aluno durante a tutoria deve corresponder ao caso da entrada gravada no grafo para que a entrada seja considerada correta. Esta configuração aplica-se apenas às correspondências exatas; outros tipos de correspondência de entrada (por exemplo, curinga, expressão regular) não são afetados. Desativado por padrão.
* **Unordered Mode**: Se ativado, o grupo de nível superior do grafo de comportamento é desordenado. Em um grafo sem outras restrições de ordenação (isto é, grupos), isso significa que um aluno pode executar as ações registradas no grafo em qualquer ordem; caso contrário, as ações devem ser executadas na ordem mostrada no grafo, do estado inicial ao estado concluído. Para maiores informações, leia [Ordenação de restrições]( https://github.com/CMUCTAT/CTAT/wiki/Example-tracing-Tutors#ordering-constraints). Desativado por padrão.
* **Feedback Policy**: Determina se e quando o feedback do tutor (dicas e indicações corretas / incorretas) é exibido para o aluno.
    * **Show All Feedback**: o tutor exibe o feedback imediatamente enquanto o aluno trabalha em cada etapa.   Ativado por padrão.
    * **Delay Feedback**: o tutor exibirá o feedback somente quando o aluno pressionar o botão de conclusão *Done* e somente se o problema estiver incompleto porque algumas etapas estão incorretas ou foram deixadas desfeitas. Nenhuma sugestão será exibida, mas as indicações corretas/incorretas serão mostradas para todas as etapas executadas até o momento.
    * **Hide All Feedback**: o tutor nunca exibe feedback.
    * **Hide feedback but require all steps**: nenhum comentário será exibido, mas se o aluno não tiver concluído todas as etapas, pressione o botão de conclusão *Done* para exibir uma mensagem instruindo o aluno a concluir as etapas. Isso pode ser útil, por exemplo, em questionários ou testes.
    * **Hide feedback but enforce constraints**: nenhum feedback será exibido, mas os mínimos e máximos dos pedidos e dos percursos são impostos.
* **Hint Policy**: Determina como as dicas são escolhidas em tutores rastreadores de padrões.
    * **Always Follow Best Path**: a escolha do tutor para uma dica dependerá do grafo de comportamento e ignorará qualquer erro anterior ou seleção atual. Ativado por padrão.
    * **Bias Hints by Current Selection Only**: a primeira escolha do tutor para uma dica dependerá apenas do componente da interface do usuário atualmente selecionado. Se nenhum componente estiver selecionado, padrão irá mostrar a sugestão no melhor próximo passo no grafo de comportamento.
    * **Bias Hints by Prior Error Only**: a primeira escolha do tutor para uma dica dependerá apenas do erro imediatamente anterior do aluno. Se nenhum componente estiver selecionado, padrão irá mostrar a sugestão no melhor próximo passo no grafo de comportamento.
    * **Use Both Kinds of Bias**: o tutor primeiro tentará escolher uma dica que resolva o erro imediatamente anterior de um aluno, tente uma dica no componente da interface do usuário atualmente selecionado e, por fim, mostre a dica sobre a melhor próxima etapa o grafo de comportamento.
* **Lock Widgets on Correct Action**: Se ativada, a entrada correta de um aluno para um componente bloqueará esse componente. Caso contrário, o aluno poderá alterar o valor de um componente após uma resposta correta. Ativado por padrão.
* **Highlight Right Selection**: Se habilitado, uma mensagem como "Por favor, trabalhe na etapa destacada" será mostrada para o aluno quando o aluno interagir com um widget não especificado no próximo link de ação correto no grafo e no widget que o aluno deve estar trabalhando é destacado. Essa mensagem pode ser alterada para um grafo individual, selecionando a opção **Edit Out of Order Message** no menu **Graph**.
    > Nota: Desativar esse recurso pode ser útil em casos em que o destaque do widget correto fornece a resposta (por exemplo, quando o widget correto é um botão). Para etapas não ordenadas, o próximo link de ação correta é o próximo link dentro do grupo não-ordenado atual, que é o preferido e não é cruzado.

### Tutores em Java

Essas opções definem as configurações padrão para interfaces de estudantes em Java. Essas configurações se aplicam a todos os tutores de Java executados no ambiente de ferramentas de criação.
* **Use Login Window**: Se habilitado, uma janela de login do CTAT será apresentada ao aluno antes que ele possa usar o tutor. A janela de login solicita um nome de usuário e senha para fins de registro, embora apenas o nome de usuário seja obrigatório. Nenhum nome de usuário ou senha é autenticado. Usando a janela de login em combinação com a preferência **Log to Disk** garante que o nome de usuário inserido pelo aluno seja usado no nome do arquivo de registro. Desativado por padrão.
* **Confirm Student Quit Question**: Define o texto exibido em uma caixa de diálogo de confirmação quando o aluno tenta sair de um tutor em Java. Se estiver vazio, não será mostrado nenhum diálogo de confirmação.

### Logging

Essas opções definem como o registro das interações aluno-tutor deve funcionar. Essas configurações aplicam-se a tutores Java e Flash executados no ambiente do *Authoring Tools* e tutores de Flash executados no ambiente do serviço de tutoria do CTAT. **Os tutores em HTML não devem confiar nessas preferências para o registro**.

> Nota: Para os tutores em Flash, essas opções podem ser definidas/sobrepostas pelos parâmetros passados ao tutor em tempo de execução.

* **Log to Disk**: (somente para tutores em Java) Se ativada, as mensagens de log são geradas pelo servidor Java e gravadas em arquivos de disco. O local para armazenar esses arquivos é determinado pelas preferencias **Disk Logging Directory**. Se a preferência **Use Login Window** estiver ativada, os registros do disco serão nomeados usando o nome de usuário do aluno como a primeira parte do nome do arquivo; caso contrário, o nome de login do sistema será usado no nome do arquivo. Desativado por padrão.
* **Enable Logging Service**: (somente para tutores em Flash) Se ativados, as mensagens de registro recebidas pelo *Tutoring Service* do tutor são salvas no disco. O local para armazenar esses arquivos é determinado pela preferência **Disk Logging Directory**. Ativado por padrão.
* **Disk Logging Directory**: (somente para tutores em Java e Flash ) O nome do caminho para o diretório no qual os arquivos de registro em disco serão armazenados. Esse pode ser um caminho absoluto ou relativo (relativo ao diretório atual em que as ferramentas de criação ou o serviço de tutoria foi iniciado ). Definido como "." por padrão.
* **Log to Remote Server**: (somente para tutores em Java) Se ativada, as mensagens de log são geradas pelo servidor Java e enviadas para uma URL do servidor de registro. Desativado por padrão.
* **Forward Logging Service Data**: (somente para tutores em Flash) Se ativados, as mensagens de registro recebidas pelo *Tutoring Service* também são encaminhadas para um URL do servidor de registros. Ativado por padrão.
* **Logging Server URL**: URL do servidor de registro. Para experimentos de PSLC, isso geralmente é um servidor LearnLab.
* **Enable Author Logging**: (somente para tutores em Java e Flash ) Se definido, as ações do autor serão registradas quando o registro estiver ativado. Desativado por padrão.

### Ferramentas para Jess

Essas opções afetam as ferramentas do Jess.
* **Cognitive Model Folder**: O local padrão do CTAT para verificar arquivos de modelo cognitivo. A menos que seja explicitamente definido, essa pasta é definida para a pasta da qual a atual interface de estudante Java foi carregada ou para a pasta da qual o último grafo de comportamento foi carregado.
* **Chain**: Liga o encadeamento no *Jess Console*. Ativado por padrão.
* **Firable**: ativa as opções Firable no *Jess Console*. Ativado por padrão.
* **Break on Exceptions**: quebra [conferir] quando ocorre uma exceção no Console Jess. Ativado por padrão.
* **Maximum Depth of Tree**: O número máximo de vezes que uma regra pode ser encadeada a outra na Árvore de Conflitos. O número padrão é 5 .
* **Maximum Number of Bug Rules**: O número máximo de regras de bug exibidas na Árvore de Conflitos. O número padrão é 4.
* **Use Salience**: Se habilitado, o sistema de produção interpretará a saliência definida nas regras de produção.   Ativado por padrão. Leia a [wiki de Jess]( http://www.jessrules.com/jesswiki/view) em [dicas de uso de saliência]( http://herzberg.ca.sandia.gov/jesswiki/view?SalienceUsageTips) para maiores informações.

### Ferramentas Externas

Preferências padrão para sistemas externos.

* **Use Dialog System**: Permite a comunicação com um sistema de linguagem natural. Desativado por padrão.
* **Invoke Browser on External URL**: invoca o navegador padrão do computador sempre que o aluno atravessa um link marcado com um URL na caixa de diálogo *Attach Dialogue*. O URL é formado pela combinação do URL externo para Link Traversal (definido abaixo) e dados específicos do link. Desativado por padrão.
* **External URL for Link Traversal**: o URL base usado para links que especificam a chamada de um navegador da web. Este URL só é válido se a opção *Invoke Browser on External URL* estiver ativada. Desativado por padrão.