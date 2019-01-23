# Grafos de comportamento do CTAT

## Índice
1. [Primeiros passos com grafos de comportamento](https://github.com/sisotani/CTAT/wiki/Grafos-de-comportamento-Do-CTAT#primeiros-passos-com-grafos-de-comportamento)
2. [Trabalhando com arquivos de grafo de comportamento (BRD)](https://github.com/sisotani/CTAT/wiki/Grafos-de-comportamento-do-CTAT#trabalhando-com-arquivos-de-grafo-de-comportamento-brd)
   1. [Propriedades de um grafo de comportamento](https://github.com/sisotani/CTAT/wiki/Grafos-de-comportamento-do-CTAT#propriedades-de-um-grafo-de-comportamento)
   2. [Links de um grafo de comportamento](https://github.com/sisotani/CTAT/wiki/Grafos-de-comportamento-do-CTAT#links-de-um-grafo-de-comportamento)
   3. [Navegando em um grafo de comportamento (BRD) no *Behavior Recorder*](https://github.com/sisotani/CTAT/wiki/Grafos-de-comportamento-do-CTAT#navegando-em-um-grafo-de-comportamento-brd-no-behavior-recorder)
   4. [Edição de um grafo de comportamento](https://github.com/sisotani/CTAT/wiki/Grafos-de-comportamento-do-CTAT#edi%C3%A7%C3%A3o-de-um-grafo-de-comportamento)

Nesta seção abordaremos os fundamentos dos grafos de comportamento criados para fornecer tutoria a uma interface de estudante.

## Primeiros passos com grafos de comportamento

À medida que exploramos os recursos e opções dos grafos de comportamento no CTAT, é útil ter a interface do aluno e o CTAT em execução.

> Nota: Se você não criou uma interface e um grafo de comportamento, tente usar uma das interfaces em HTML de exemplo instaladas com o CTAT como ponto de partida para se familiarizar com as ferramentas.

1. Abra o **CTAT for HTML and Flash**.
2. Abra a interface de estudante:
   * Para abrir uma interface de estudante em HTML no CTAT, selecione **File > Launch HTML Interface** e escolha o arquivo **.html** que representa a interface que será utilizada.
   * Para abrir uma interface de estudante em HTML criada no *CTAT HTML Editor*, selecione **View > Launch Interface** e escolha o arquivo **.ed.html** que representa a interface que será utilizada.
3. Com a interface de estudante conectada a uma nova janela **Graph**, insira um estado inicial para que o problema seja resolvido. Na interface de estudante para adição de fração, por exemplo, você pode inserir os valores para as duas frações dadas. Ao terminar, selecione **Graph > Create Start State**. Quando solicitado, digite um nome para o nó do estado inicial para criar o nó de nível superior do seu grafo.
4. Para um tutor rastreador de padrão (*example-tracing tutor*), você deve demonstrar as etapas de solução para o problema. Leia [Tutores Rastreadores de Padrões](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es) para obter mais informações.
Para um tutor cognitivo, você examinará a memória de trabalho, irá modificá-la (se necessário), e armazenará as regras de produção. Leia [Tutores Cognitivos (Jess)](https://github.com/CMUCTAT/CTAT/wiki/Cognitive-Tutors-%28Jess%29) para mais informações.

> Nota: Se você é novo na criação de tutores com o CTAT, você pode explorar [este tutorial]( https://github.com/sisotani/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es) de exemplo.

Para criar uma nova interface de estudante para seu tutor, você utilizará um editor para HTML ou o *CTAT HTML Editor*. Quando você quiser adicionar um comportamento ao tutor, você iniciará a interface e o CTAT, conforme descrito acima.

## Trabalhando com arquivos de grafo de comportamento (BRD)

Um problema para o estudante solucionar é descrito em um arquivo de dados do *Behavior Recorder*, ou arquivo BRD. 
Ele descreve o estado inicial (também conhecido como "start state" ou a declaração do problema) que define o problema; o *start state* é armazenado no nó *top-level* do grafo. O texto explicativo na figura abaixo mostra os quatro valores armazenados no estado inicial do arquivo BRD para o problema de adição de fração 1/4 + 1/6.

![Estado inicial do grafo de comportamento para o problema de adição de fração 1/4 + 1/6](https://camo.githubusercontent.com/4a9920182ac75bcf8e6514dba67643d6ac0e94f2/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6272642d73746172742d73746174652e706e67)
##### Figura: Estado inicial do grafo de comportamento para o problema de adição de fração 1/4 + 1/6

O arquivo BRD também descreve no grafo as etapas que os alunos devem seguir (ou o que não devem seguir) como links. Links no grafo representam ações que podem ser tomadas pelo aluno ou pelo tutor (no caso de uma ação executada pelo tutor). Nós (ou "estados") no grafo representam os pontos de parada entre as ações; exceto pelo "estado inicial", eles não armazenam informações sobre a solução de problemas. Além disso, o arquivo BRD descreve as propriedades do grafo que controlam o comportamento, como exibir ou não dicas e outros comentários ao aluno.

### Propriedades de um grafo de comportamento

Os grafos de comportamento do CTAT podem ter, para um único arquivo de grafo de comportamento (BRD), várias propriedades que afetam o comportamento de um tutor rastreador de padrão. (Propriedades são configurações que se aplicam ao grafo.) 

Para um dado grafo, as seguintes propriedades podem ser vistas no menu **Graph** no CTAT:

* **Case Sensitive Exact Matching**: A entrada do aluno deve corresponder ao caso da entrada demonstrada.
* **Lock Widgets on Correct Action**: A entrada correta de um aluno para um componente bloqueará esse componente.
* **Feedback Policy**: Política para exibir feedback para o aluno.
* **Hint Policy**: Política de como as dicas são escolhidas em tutores rastreadores de padrão.
* **Confirm Done**: O tutor deve solicitar ao aluno que confirme a conclusão. (Normalmente usado quando o feedback está desativado, como em um quiz.)
* **Highlight Right Selection**: Notifica o aluno para seguir em uma etapa diferente, se a etapa em questão estiver fora de ordem.
* **Edit Out of Order Message...**: Permite alterar a mensagem de notificação exibida quando a opção *Highlight Right Selection* está ativada.

Uma outra propriedade importante que você pode especificar é a ordem na qual as etapas no grafo podem ser executadas; as etapas podem ser "Ordered" (ordenadas) ou "Unordered" (desordenadas). Por padrão, as etapas são "Ordered". Ou seja, o aluno deve executar as etapas na ordem demonstrada no grafo. A ordenação de etapas é controlada na janela **Group Editor**.

**Para alterar a ordem para "Unordered" para todo o grafo**:

* **Clique com o botão direito** (Windows) ou **CTRL + Clique** em "Top Level" na janela **Group Editor**. Quando você cria um novo grafo de comportamento, todas as etapas são consideradas parte do grupo "Top Level" por padrão.
* Selecione **Ordered** no menu pop-up para desativá-la.

> Nota: O *Group Editor* permite criar vários grupos de etapas que são ordenadas ou desordenadas, e os grupos podem ser "aninhados" com outros grupos. Eles são abordados com mais detalhes em [Tutores Rastreadores de Padrão](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es).

Essas configurações são armazenadas como propriedades do grafo no arquivo BRD e, portanto, afetam apenas o grafo atual. A maioria das propriedades do grafo de comportamento disponíveis é descrita em mais detalhes em [Preferências do CTAT](https://github.com/sisotani/CTAT/wiki/No%C3%A7%C3%B5es-b%C3%A1sicas-do-CTAT#novos-grafos).

### Links de um grafo de comportamento

Os links entre estados em um grafo abrangem o comportamento de uma etapa no tutor. Cada link tem um número de identificação exclusivo, exibido no rótulo "Action". O rótulo também mostra o nome do componente e a entrada esperada para essa etapa. A cor do texto no rótulo indica o tipo de link (por exemplo, as etapas corretas têm texto verde, enquanto as etapas incorretas têm texto vermelho). Passar o mouse sobre um rótulo de ação exibe uma dica de ferramenta mostrando detalhes do link.

> Dica: Os rótulos de ação para links podem ser mostrados ou ocultados ao alternar a opção **View > Show Action Labels** no menu de opções do CTAT.

Um link pode representar um dos quatro tipos de ações: "correct", "incorrect", "suboptimal" e "incorrect, but not modeled". Esses termos são definidos abaixo.

**Correct Action**: Uma ação correta e preferencial. Esse tipo de link é percorrido quando corresponder à ação de um aluno. Um link de ação correta pode ter um feedback associado a ele que é exibido ao aluno quando o link é correspondido; Ele também pode ter um número variável de sugestões que serão exibidas sequencialmente quando o aluno solicita uma dica. O feedback visual para o estudante é geralmente um contorno verde ou texto verde no componente especificado como a seleção da ação correta.

**Incorrect Action (Bug)**: Uma ação incorreta. Esse tipo de link não é percorrido quando comparado à ação de um aluno. Não se pode progredir através de um link de ação incorreta. Esse tipo de link pode ter uma única mensagem de erro que é exibida para o aluno quando ele executa o erro especificado no link. O feedback visual para o aluno é geralmente um contorno vermelho ou texto vermelho no componente especificado como a seleção da ação incorreta.

**Suboptimal Action (Fireable Bug)**: Uma ação correta que é "abaixo do ideal". Ao contrário do link de ação incorreto, um link de ação abaixo do ideal é atravessado quando executado; o aluno pode percorrer um "suboptimal". Esse tipo de link pode ter uma única mensagem de "bug", que será exibida ao aluno quando ele executar a ação especificada. Feedback visual para o aluno é comumente um contorno vermelho ou texto vermelho no componente especificado como a seleção da ação *suboptimal*.

**Incorrect Action not in Model (Untraceable Error)**: Uma ação incorreta que não está definida pelo modelo cognitivo. Esse tipo de link é usado para identificar erros que não devem ser rastreados em Jess (o mecanismo de regras usado no modo **Tutor Cognitivo (Jess)**) ao executar um teste automatizado com o grafo (ou seja, **Test Cognitive Model on All Steps**).

O tipo de link (ou tipo "action") pode ser definido clicando com o botão direito do mouse (Windows e Mac) em um rótulo "action" de um link e selecionando no menu pop-up **Change Action Type**.

### Navegando em um grafo de comportamento (BRD) no *Behavior Recorder*

À medida que você cria links e nós no grafo, é possível saltar para um estado específico de um problema ou percorrer um caminho de etapas de solução. Ao fazer isso, a interface do aluno será atualizada para mostrar o estado atual.

**Para saltar até um estado desejado no problema**:
* Clique no nó correspondente ao estado desejado. Se você não tiver certeza de qual nó corresponde a um estado, clique nele e visualize a interface de estudante. A interface de estudante é atualizada para refletir o estado atual.
  > Dica: Você pode renomear nós no grafo com títulos descritivos para caracterizar melhor o estado do problema. Para renomear, **Clique com o botão direito (Windows)** ou **CTRL + Clique** (Mac) no nó e selecione *Rename*. Em seguida, insira um novo nome para o nó.

**Para pular para o estado inicial do problema**:
* pressione **CTRL + 1** com a janela do grafo atual em foco, ou selecione no menu **Graph > Jump to Start State**.

**Para percorrer uma sequência desejada de etapas**:
1. Clique no nó do grafo de comportamento que representa o estado inicial do qual você deseja iniciar a sequência.
2. Pressione **Alt + Seta para baixo** para avançar no caminho desejado. O nó atualmente selecionado no grafo é atualizado em cada etapa, assim como a interface do aluno.

**Para desfazer uma etapa ou sequência de etapas**:
* pressione **Alt + Seta para a esquerda** com a janela do grafo atual em foco, ou selecione **Graph > Retract Last Step**. O *Behavior Recorder* retrai a última etapa e atualiza a interface do aluno.

### Edição de um grafo de comportamento

No CTAT, há muitas opções que permitem modificar a estrutura e o layout de um grafo de comportamento. Muitas dessas opções aparecem em menus pop-up ao **Clicar com o botão direito** (Windows) ou **CTRL + Clique** (Mac) em um estado ou rótulo de link no grafo. Você pode excluir nós e links, adicionar novos nós, copiar o conteúdo de um link para outro, e assim por diante.

Você também pode manipular o grafo diretamente.

* **Arrastando estados**: Arraste um nó e seu subgrafo para uma nova posição ou use **CTRL + Clique** para arrastar um nó individual.
* **Estados de mesclagem**: Arraste um nó na parte superior de outro nó para mesclar os dois estados. Quando o nó que está sendo arrastado desaparecer, solte-o no nó de destino e clique em OK no prompt.
* **Copiando links**: Selecione vários links para copiar e colar. Para selecionar, mantenha pressionado CTRL e clique em cada um dos links para selecioná-los; ou clique e segure o mouse no plano de fundo da janela *Graph*, e arraste para selecionar os links. Então selecione **Edit > Copy Links** e **Edit > Paste Links**. Note que, quando os links são colados, eles não são conectados ao grafo existente. Mescle o primeiro nó dos links colados a outro existente para anexar os links.
* **Reescrevendo Links**: Arraste e solte o final de um link (indicado em vermelho) para apontar para outro nó. Se a reconfiguração deixar nós "órfãos", é aconselhável excluí-los para evitar que o grafo fique confuso.

> Dica: Como na maioria dos editores, o CTAT suporta os atalhos padrão de teclado para edição, como copiar, colar, desfazer e refazer.