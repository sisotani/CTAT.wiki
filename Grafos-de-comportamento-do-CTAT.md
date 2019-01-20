# Grafos de comportamento do CTAT

## Índice
1. [Primeiros passos com grafos de comportamento](https://github.com/sisotani/CTAT/wiki/Grafos-de-comportamento-no-CTAT#primeiros-passos-com-grafos-de-comportamento)
2. [Trabalhando com arquivos de grafo de comportamento (BRD)](https://github.com/sisotani/CTAT/wiki/Grafos-de-comportamento-no-CTAT#trabalhando-com-arquivos-de-grafo-de-comportamento-brd)
   1. [Propriedades de um grafo de comportamento](https://github.com/sisotani/CTAT/wiki/Grafos-de-comportamento-no-CTAT#propriedades-de-um-grafo-de-comportamento)
   2. [Links de um grafo de comportamento](https://github.com/sisotani/CTAT/wiki/Grafos-de-comportamento-no-CTAT#links-de-um-grafo-de-comportamento)
   3. [Navegando em um grafo de comportamento (BRD) no *Behavior Recorder*](https://github.com/sisotani/CTAT/wiki/Grafos-de-comportamento-no-CTAT#navegando-em-um-grafo-de-comportamento-brd-no-behavior-recorder)
   4. [Edição de um grafo de comportamento](https://github.com/sisotani/CTAT/wiki/Grafos-de-comportamento-no-CTAT#edi%C3%A7%C3%A3o-de-um-grafo-de-comportamento)

Nesta seção abordaremos os fundamentos dos grafos de comportamento criados para fornecer tutoria a uma interface de aluno.

## Primeiros passos com grafos de comportamento

À medida que exploramos os recursos e opções dos grafos de comportamento no CTAT, é útil ter a interface do aluno e o CTAT em execução.

> Nota: Se você não criou uma interface no CTAT e um grafo de comportamento, tente usar uma das interfaces de alunos exemplo em HTML instaladas com o CTAT como ponto de partida para se familiarizar com as ferramentas.

1. Abra o **CTAT for HTML and Flash**.
2. Abra a interface de aluno:
   * Para abrir uma interface de aluno em HTML no CTAT, selecione **File > Launch HTML Interface** e escolha o arquivo **.html** que representa a interface do aluno.
   * Para abrir uma interface de aluno em HTML do *CTAT HTML Editor*, selecione **View > Launch Interface** e escolha o arquivo **.ed.html** que representa a interface do aluno.
3. Com a interface do aluno conectada a uma nova janela **Graph**, insira um estado inicial para que o problema seja resolvido. Por exemplo, na interface de aluno para adição de fração você pode inserir os valores para as duas frações dadas. Ao terminar, selecione **Graph > Create Start State**. Quando solicitado, digite um nome para o nó do estado inicial para criar o nó de nível superior do seu grafo.
4. Para um tutor rastreador de padrão, você deve demonstrar as etapas da solução para o problema. Leia [Tutores rastreadores de padrões](https://github.com/CMUCTAT/CTAT/wiki/Example-tracing-Tutors) para obter mais informações sobre como criar um tutor rastreador de padrão.
Para um tutor cognitivo, você examinará a memória de trabalho, modificando-a (se necessário), e gravando regras de produção. Leia [Tutores Cognitivos (Jess)](https://github.com/CMUCTAT/CTAT/wiki/Cognitive-Tutors-%28Jess%29) para mais informações sobre como construir um tutor cognitivo.

> Nota: Se você é novo na criação de tutores com CTAT, você pode explorar [este tutorial]( https://github.com/sisotani/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es) de exemplo.

Para criar uma nova interface de aluno para seu tutor, você trabalhará em um editor de HTML ou no *CTAT HTML Editor*. Quando você quiser adicionar um comportamento ao tutor, você iniciará a interface do aluno e o CTAT, conforme descrito acima.

## Trabalhando com arquivos de grafo de comportamento (BRD)

Um problema para um estudante solucionar é descrito em um arquivo de dados do registrador de comportamento, ou arquivo BRD. 
Ele descreve o estado inicial (também conhecido como "start state" ou a declaração do problema) que define o problema; o estado inicial é armazenado no nó de nível superior do grafo. O texto explicativo na figura abaixo mostra os quatro valores armazenados no estado inicial do arquivo BRD para o problema de adição de fração 1/4 + 1/6.

![Estado inicial do grafo de comportamento para o problema de adição de fração 1/4 + 1/6](https://camo.githubusercontent.com/4a9920182ac75bcf8e6514dba67643d6ac0e94f2/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6272642d73746172742d73746174652e706e67)
##### Figura: Estado inicial do grafo de comportamento para o problema de adição de fração 1/4 + 1/6

O arquivo BRD também descreve as etapas que os alunos devem seguir (ou não devem fazer) como links em um grafo de link de nó. Links no grafo representam ações que podem ser tomadas pelo aluno ou pelo tutor (no caso de uma ação executada pelo tutor). Nós (ou "estados") no grafo representam os pontos de parada entre as ações; exceto pelo "estado inicial", eles não armazenam informações sobre a solução de problemas. Além disso, o arquivo BRD descreve as propriedades do grafo que controlam o comportamento, como exibir ou não dicas e outros comentários ao aluno.

### Propriedades de um grafo de comportamento

Grafos de comportamento CTAT podem ter várias *propriedades* que afetam o comportamento do tutor rastreador de padrão para um arquivo de grafo de comportamento único (BRD). (Propriedades são configurações que se aplicam ao grafo.) Para um dado grafo, as seguintes propriedades podem ser vistas no menu **Graph** no CTAT:

* **Case Sensitive Exact Matching**: se a entrada do aluno deve corresponder ao caso da entrada demonstrada.
* **Lock Widgets on Correct Action**: Se a entrada correta de um aluno para um componente bloqueará esse componente.
* **Feedback Policy**: Política para exibir feedback para o aluno.
* **Hint Policy**: Política de como as dicas são escolhidas em tutores rastreadores de padrão.
* **Confirm Done**: se o tutor deve solicitar ao aluno que confirme a conclusão. (Normalmente usado quando o feedback está desativado, como em um quiz.)
* **Highlight Right Selection**: Notificar o aluno para trabalhar em uma etapa diferente se a etapa em que está trabalhando estiver fora de ordem.
* **Edit Out of Order Message...**: permite alterar a mensagem de notificação exibida quando a opção *Highlight Right Selection* está ativada.

Uma outra propriedade importante que você pode especificar é a ordem na qual as etapas no grafo podem ser executadas; as etapas podem ser "Ordered" (ordenadas) ou "Unordered" (desordenadas). Por padrão, as etapas são "Ordered". Ou seja, o aluno deve executar as etapas na ordem em que você as demonstrou no grafo. O pedido de etapas é controlado na janela **Group Editor**.

**Para alterar a ordem para "Unordered" para todo o grafo**:
* **Clique com o botão direito** (Windows) ou **CTRL + Clique** em "Top Level" na janela **Group Editor**. Quando você cria um novo grafo de comportamento, todas as etapas são consideradas parte do grupo "Top Level" por padrão.
* Selecione **Ordered** no menu pop-up para desativá-lo.

> Nota: O editor de grupo permite criar vários grupos de passos que são ou ordenados ou desordenados, e os grupos podem ser "aninhados" com outros grupos. Os grupos são abordados com mais detalhes em [Tutores rastreadores de padrão](https://github.com/CMUCTAT/CTAT/wiki/Example-tracing-Tutors).

Essas configurações são armazenadas como propriedades do grafo no arquivo BRD e, portanto, afetam apenas o grafo atual. A maioria das propriedades do grafo de comportamento disponíveis é descrita em mais detalhes em [Preferências do CTAT](https://github.com/CMUCTAT/CTAT/wiki/CTAT-Basics#new-graphs).

### Links de um grafo de comportamento

Os links entre estados em um grafo abrangem o comportamento de uma etapa no tutor. Cada link tem um número de identificação exclusivo, exibido no rótulo "Action" do link. O rótulo também mostra o nome do componente e a entrada esperada para essa etapa. A cor do texto no rótulo indica o tipo de link (por exemplo, as etapas corretas têm texto verde, enquanto as etapas incorretas têm texto vermelho). Passar o mouse sobre um rótulo de ação exibe uma dica de ferramenta mostrando detalhes do link.

> Dica: Os rótulos de ação para links podem ser mostrados ou ocultados ao alternar a opção **View > Show Action Labels** no menu de opções do CTAT.

Um link pode representar um dos quatro tipos de ações diferentes: "correct", "incorrect", "suboptimal" e "incorrect, but not modeled". Esses termos são definidos abaixo.

**Correct Action**: Uma ação correta e preferencial. Esse tipo de link é percorrido quando combinado com a ação de um aluno. Um link de ação correta pode ter um feedback associado a ele que é exibido ao aluno quando o link é correspondido; Ele também pode ter um número variável de sugestões que são exibidas sequencialmente quando o aluno solicita uma dica. O feedback visual para o aluno é geralmente um contorno verde ou texto verde no componente especificado como a seleção da ação correta.

**Incorrect Action (Bug)**: uma ação incorreta. Esse tipo de link não é percorrido quando combinado. Como não se pode progredir através de um link de ação incorreto, não é possível ter links além de um link de ação incorreto. Esse tipo de link pode ter uma única mensagem de erro que é exibida para o aluno quando ele executa a ação incorreta especificada no link. O feedback visual para o aluno é geralmente um contorno vermelho ou texto vermelho no componente especificado como a seleção da ação incorreta.

**Suboptimal Action (Fireable Bug)**: Uma ação correta que é sub-ótima. Ao contrário do link de ação incorreto, um link de ação abaixo do ideal é atravessado quando executado; um aluno pode viajar por um "caminho abaixo do ideal". Esse tipo de link pode ter uma única mensagem de "bug" que é exibida para o aluno quando ele executa a ação especificada no link. Feedback visual para o aluno é comumente um contorno vermelho ou texto vermelho no componente especificado como a seleção da ação abaixo do ideal.

**Incorrect Action not in Model (Untraceable Error)**: uma ação incorreta que não é modelada pelo modelo cognitivo. Esse tipo de link é usado para identificar erros que não devem ser rastreados em Jess, o mecanismo de regras usado no modo **Tutor Cognitivo (Jess)**, ao executar um teste automatizado com o grafo (ou seja, **Test Cognitive Model on All Steps**).

O tipo de link (ou tipo "action") pode ser definido clicando com o botão direito do mouse (Windows) ou clicando com o botão direito do mouse (Mac) em um rótulo "action" em um link e selecionando no menu pop-up **Change Action Type**.

### Navegando em um grafo de comportamento (BRD) no *Behavior Recorder*

À medida que você cria links e nós no grafo, é possível saltar para um estado específico de um problema ou percorrer um caminho de etapas de solução de problemas. Ao fazer isso, a interface do aluno será atualizada para mostrar o estado atual.

**Para saltar para um estado no problema**:
* Clique no nó no grafo correspondente ao estado desejado. Se você não tiver certeza de qual nó corresponde a um estado, clique nele e visualize a interface do aluno. A interface do aluno é atualizada para refletir o estado atual.
           > Dica: Você pode renomear nós no grafo com títulos descritivos para que descrevam melhor o estado do problema. Para renomear um nó, **Clique com o botão direito (Windows)** ou **CTRL + Clique ** (Mac) o nó e selecione *Rename*. Em seguida, insira um novo nome para o nó.

**Para pular para o estado inicial do problema**:
* pressione **CTRL + 1** com a janela de grafo como a janela atual em foco, ou selecione no menu **Graph > Jump to Start State**.

**Para percorrer uma sequência de etapas preferenciais**:
1. Clique no nó no grafo de comportamento que representa o estado inicial do qual você deseja iniciar a sequência.
2. pressione **Alt + Seta para baixo** para avançar no caminho preferido. O nó atualmente selecionado no grafo é atualizado em cada etapa, assim como a interface do aluno.

**Para desfazer uma etapa ou sequência de etapas**:
* pressione **Alt + Seta para a esquerda** com a janela de grafo como a janela atual em foco, ou selecione **Graph > Retract Last Step**. O *Behavior Recorder* retrai a última etapa e atualiza a interface do aluno.

### Edição de um grafo de comportamento

No CTAT, há muitas opções que permitem modificar a estrutura e o layout de um grafo de comportamento. Muitas dessas opções aparecem em menus pop-up ao **Clicar com o botão direito** (Windows) ou **CTRL + Clique** (Mac) em um estado ou rótulo de link no grafo. Você pode excluir nós e links, adicionar novos nós, copiar o conteúdo de um link para outro, e assim por diante.

Você também pode manipular o grafo diretamente.
* **Arrastando estados**: Arraste um nó e seu subgrafo para uma nova posição ou use **CTRL + Clique** para arrastar um nó individual.
* **Estados de mesclagem**: Arraste um nó na parte superior de outro nó para mesclar os dois estados. Quando o nó sendo arrastado desaparecer, solte-o no nó de destino e clique em OK no prompt.
* **Copiando links**: selecione vários links para copiar e colar. Para selecionar, mantenha pressionado CTRL, e clique em cada um dos links para selecioná-los ou clique e segure o mouse no plano de fundo da janela *Graph* e arraste para selecionar os links. Então selecione **Edit > Copy Links** e **Edit > Paste Links**. Note que, quando os links são colados, eles não são conectados ao grafo existente. Mescle o primeiro nó dos links colados a outro nó para anexar os links.
* **Reescrevendo Links**: Arraste e solte o final de um link (indicado em vermelho) para apontar para outro nó. Se a reconfiguração deixar nós "órfãos", é aconselhável excluí-los para evitar que o grafo fique confuso.

> Dica: Como na maioria dos editores, o CTAT suporta os atalhos de teclado padrão para edição, como copiar, colar, desfazer e refazer.