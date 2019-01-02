# Criando um tutor rastreador de padrões para adição de frações

## Índice

1. [Introdução](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es#introdu%C3%A7%C3%A3o)
2. [Execute a interface do estudante e o CTAT](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-rastreador-de-padrões#execute-a-interface-do-estudante-e-o-ctat)
3. [Crie um estado inicial](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es#crie-um-estado-inicial)
4. [Demonstrar soluções](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es#demonstrar-solu%C3%A7%C3%B5es)
5. [Anotar etapas da solução](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es#anotar-etapas-da-solu%C3%A7%C3%A3o)
   1. [Etapas Incorretas](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es#etapas-incorretas)
   2. [Mensagens de sugestão](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es#mensagens-de-sugest%C3%A3o)
   3. [Rótulos de habilidades](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es#r%C3%B3tulos-de-habilidade)
   4. [Salve suas alterações](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es#salve-suas-altera%C3%A7%C3%B5es)
6. [Teste seu tutor](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es#teste-seu-tutor)

> Nota: Muitas das informações apresentadas aqui são também demonstradas neste [tutorial animado passo-a-passo](https://gracegsy.github.io/CTAT%20Prototype/tutorial-example-tracing.html).

## Pré-requisitos:

- CTAT 4.2+
- Uma interface completa em HTML para adição de frações:
  - Se você criou sua própria interface de adição de frações seguindo as etapas do tutorial [Construindo uma interface de estudante em HTML para adição de frações](https://github.com/ravilapieri/CTAT/wiki/Construindo-uma-interface-para-o-estudante-em-HTML), você pode usá-la. Ou,
  - Se você tem o CTAT 4.3 ou posterior instalado, copie o conteúdo da pasta **HTML FractionAddition** do diretório de sua instalação `Cognitive Tutor Authoring Tools\Projects\` para CTAT\MyFractionAddition. Ou,
  - Se você instalou o CTAT 4.2.x, um exemplo de uma interface de adição de frações está disponível para download [aqui](https://github.com/CMUCTAT/CTAT/blob/master/Examples/FractionAddition.html). Clique no botão **Raw**, e em seguida salve a página do navegador em uma pasta de pacote no seu CTAT Workspace (por exemplo, `<ctatworkspace>\MyFractionAddition\HTML\FractionAddition.html`).

## Introdução

Neste tutorial você usará uma interface de estudante completa e o CTAT Behavior Recorder para criar um tutor rastreador de padrões para o problema de adição de frações 1/4 + 1/6. Você irá criar o tutor por demonstração, sem programação.
Um tutor rastreador de padrões é composto principalmente de uma interface de estudante e um grafo de comportamento (arquivo BRD) que armazena dados sobre o problema atual. Vários BRDs (problemas) são frequentemente usados em uma única interface de estudante.

Ao criar um tutor rastreador de padrões, a interface do estudante e o CTAT devem estar em execução pois eles se comunicam entre si durante o processo de criação.

## Execute a interface do estudante e o CTAT

A primeira etapa na criação de um tutor rastreador de padrões é iniciar a interface do estudante e o CTAT.

### Para iniciar uma interface de estudante em HTML para adição de frações:

1. Inicialize o **CTAT para HTML e Flash**.
2. Selecione **File > Lauch HTML Interface**. Localize e abra o arquivo da interface em HTML de adição de frações; a ela será aberta no seu navegador.
  > Dica:  Se você criou sua interface no *CTAT HTML Editor*, abra o arquivo **.html**, não o arquivo **.ed.html**.
3. Posicione a CTAT e a interface em HTML de adição de frações para que ambas as janelas fiquem visíveis.
  >  Você deve abrir a interface do estudante em HTML usando a opção do menu de ferramentas **Launch HTML Interface**. Isso permitirá que a interface do estudante em HTML se comunique com o CTAT.

![Figura: Posicionando lado a lado a interface de estudante em HTML para adição de frações e o 'CTAT for HTML and Flash'.](https://camo.githubusercontent.com/2cd11ce612ecb52639738bf33adfeb60b6159a88/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f6672616374696f6e5f6164646974696f6e5f617574686f72696e675f68746d6c2e706e67)
###### Figura: Posicionando lado a lado a interface de estudante em HTML para adição de frações e o 'CTAT for HTML and Flash'.

## Crie um estado inicial

Quando sua interface estiver em execução e conectada ao CTAT, o próximo passo é criar o estado inicial do problema, ou "start state". Em sua interface de estudante, insira as duas frações 1/4 e 1/6 na coluna *Given Fractions*.

Para tornar este estado o *start state* para o problema em questão, selecione **Graph > Create Start State** do menu no CTAT. Quando for solicitado um nome de estado inicial, digite 1-4 + 1-6 e clique em OK. Agora você deve ver seu estado inicial na janela *Graph* como um novo nó intitulado "1-4 + 1-6".

![Inicie o nó de estado inicial na janela Graph.
.]( https://camo.githubusercontent.com/32f217087fd5d3f53fbc150021ee77febc4be5b6/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f73746172742d73746174652e706e67)
###### Figura: Inicie o nó de estado inicial na janela *Graph*.

> Nota: Quando você cria um nó de estado inicial todos os valores inseridos na interface são salvos no grafo. O nó *start state* representa o estado da interface no momento em que o nó foi criado (nesse caso, o estado inicial do problema para resolver 1/4 + 1/6).

## Demonstrar soluções

Depois de criar um estado inicial, apresente as respostas corretas e as respostas alternativas, bem como os erros comuns que os alunos possam cometer para esse problema. O *CTAT Behavior Recorder* registrará o comportamento demonstrado na forma de um grafo de comportamento.

O **Author Mode** no CTAT mudará para **Demonstrate** após a criação do estado inicial (veja abaixo).

![Figura: Author Mode configurado para Demonstrate.]( https://camo.githubusercontent.com/298d3d1c74128181d7d3261d246756987023092a/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f637461742d617574686f725f6d6f64652d64656d6f6e7374726174652e706e67)
###### Figura: 'Author Mode' configurado para 'Demonstrate'.

Agora você pode demonstrar uma solução correta para o problema. O 'Behavior Recorder' registra cada etapa demonstrada em seu grafo como um "link" (a linha que conecta dois nós). Nele, as ações são representadas por links e os estados são representados por nós.

![Figura: Demonstração de um caminho de solução.]( https://camo.githubusercontent.com/823c98cccf86eccaf8b62d73b95351b19dd3b679/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6f6e652d706174682e706e67)
###### Figura: Demonstração de um caminho de solução.

Você pode demonstrar um caminho de solução alternativo (que é correto, mas não é o preferencial) clicando no nó do estado inicial no grafo de comportamento e demonstrando as etapas da solução para esse caminho. Para 1/4 + 1/6, você pode demonstrar uma solução onde o aluno multiplica os denominadores para obter um denominador comum igual a 24. Esta solução é válida, mas não preferencial, já que '24' não é o menor denominador comum. Caminhos preferenciais no grafo mostram linhas grossas de arestas, enquanto caminhos não preferenciais mostram uma linha fina.

![Figura: Demonstração de um caminho de solução alternativo.]( https://camo.githubusercontent.com/0e18585a905aaa459e6e467b1f64a661f00c68e4/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f74776f2d70617468732e706e67)
###### Figura: Demonstração de um caminho de solução alternativo.

Se você esquecer de incluir uma etapa da solução, clique no nó que precede essa etapa (você verá a atualização da interface do estudante para refletir o estado desse nó) e em seguida demonstre sua etapa.

> Dica: É uma boa prática incluir uma etapa de conclusão (*Done*) no final de cada caminho em seu grafo de comportamento. Por dois motivos: primeiro, faz parte de uma habilidade cognitiva saber quando um problema é resolvido; segundo, quando você cria um currículo que consiste em uma série de problemas, a ação Done, quando aceita pelo tutor, é um sinal para apresentar o próximo problema.

Para demonstrar uma ação de conclusão, clique no último estado de um caminho de solução no gráfico para torná-lo o estado atual. Em seguida, clique no botão **Done** na interface do estudante.

![Figura: Etapa de conclusão no final de um caminho da solução.]( https://camo.githubusercontent.com/6e67cc61ea64ddb34f1c7bb21d8ff0f873f1bfdc/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f64656d6f6e7374726174652d646f6e652d737465702e706e67)
###### Figura: Etapa de conclusão no final de um caminho da solução.

## Anotar etapas da solução

### Etapas Incorretas

Agora você demonstrará uma etapa incorreta no problema, para que o tutor possa reconhecer esse erro quando ele for realizado pelos alunos. Em geral, qualquer entrada que não seja reconhecida pelo tutor é marcada como incorreta; mas, ao definir etapas incorretas no grafo, o tutor poderá fornecer uma mensagem de erro personalizada para essas entradas especificas.

Para o atual problema de frações, vamos nos concentraremos no erro (presumido ser comum por alunos que ainda não dominaram a adição de frações) de adicionar os dois denominadores de frações diferentes sem convertê-los. Eles poderiam inserir 10   como um dos denominadores convertidos, ou o denominador de resposta, em vez de um denominador comum como 12 ou 24.

Primeiro, clique no estado inicial no grafo; isso irá redefinir a interface para o estado inicial. Em seguida, digite 10 em qualquer um dos campos para o denominador da fração convertida. Você deverá ver um novo link e o estado aparecerá no grafo de comportamento.

Por padrão, o *behavior recorder* assume que qualquer etapa de solução demonstrada representa uma etapa correta. Ao demonstrar ações incorretas, você precisa marcá-las explicitamente como comportamento incorreto. Assim, clique com o botão direito no rótulo no link que foi criado para a entrada "10" e selecione **Change Action Type > Incorrect Action (Bug)**.

![Figura: Configurando uma ação incorreta.]( https://camo.githubusercontent.com/6eca6e9c061b356cdbb258be134f6c1f16d248d4/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f696e636f72726563742d616374696f6e2e706e67)
###### Figura: Configurando uma ação incorreta.

No prompt para editar a mensagem de erro, insira uma mensagem relacionada à incorreção, que será vista pelo aluno quando executar essa ação.

![Figura: Configurando uma mensagem para uma ação incorreta.]( https://camo.githubusercontent.com/cef13c9479b884113fb1e99b3a30fc3f78774edf/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469742d6275672d6d6573736167652e706e67)
###### Figura: Configurando uma mensagem para uma ação incorreta.

A etiqueta no link muda de verde para vermelho para indicar que é uma etapa incorreta. Observe que quando um aluno executa uma ação incorreta, não avançará além do link incorreto; o estado pai (neste caso, o estado "1-4 + 1-6") permanece como o estado atual, permitindo que o aluno insira a entrada correta.

![Figura: Link incorreto.]( https://camo.githubusercontent.com/b0ad87d4415935932751a9158a02ec2ddc94096a/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f696e636f72726563742d6c696e6b2d6c6162656c2e706e67)
###### Figura: Link incorreto.

Você pode repetir este processo para qualquer ação incorreta.

### Mensagens de sugestão

Você pode anexar dicas aos links que representam ações corretas. Essas dicas serão exibidas quando o aluno solicitar uma sugestão. Normalmente vários níveis de dicas estão disponíveis para cada ação.

Para definir uma mensagem de sugestão, clique em uma etiqueta verde de ação exibida em uma aresta. No menu de contexto, selecione **Edit Hint and Success Messages**. Aqui você pode definir dicas que serão mostradas ao aluno quando clicar no Hint Button (botão de dica).

![Figura: Editando dicas para um link.]( https://camo.githubusercontent.com/a61dae12de09cc2a8af6445faf49fdcc04770779/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f62722d656469745f68696e74732e706e67)
###### Figura: Editando dicas para um link.

> Nota: Você não pode "demonstrar" uma dica clicando no Hint Button.

### Rótulos de habilidade

Nesta etapa, você adicionará nomes de habilidades (também conhecidas como nomes de regras de produção ou rótulos de componentes de conhecimento) aos links no grafo de comportamento. Os nomes das habilidades correspondem às habilidades que o aluno precisa realizar para completar o problema. Posteriormente, se você criar regras de produção para seu tutor, criará regras de produção que correspondem a cada nome de habilidade. Ao criar um tutor rastreador de padrões você não precisa de regras de produção, mas os nomes das habilidades também serão usados para rastrear o conhecimento. Para mais informações sobre habilidades, leia [Atributos de Habilidade e Comportamento](https://github.com/CMUCTAT/CTAT/wiki/Skill-Attributes-and-Behavior).

Para visualizar e editar habilidades, você precisa ativar a exibição do nome da habilidade. Isso permite que você visualize os rótulos de habilidades para cada link. Para fazer isso, selecione **View > Show Skill Labels** no menu do CTAT. Algumas etiquetas "unnamed" (sem nome) aparecerão no grafo. Esses rótulos são os nomes das habilidades.

Para editar um nome de habilidade para uma etapa, clique com o botão direito do mouse no rótulo do nome da habilidade para esse link e selecione **Edit Skill Name**. Uma caixa de diálogo intitulada "Edit skill name 'unnamed'" será exibida.

![Figura: O menu de contexto da habilidade.]( https://camo.githubusercontent.com/6f2710a390d4739272c46378d5df62318789fd61/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f736b696c6c2d6c6162656c2d706f7075702d6d656e752e706e67)
###### Figura: O menu de contexto da *skill*.

Na janela **Edit Skill Name**, digite um nome para sua habilidade e para o conjunto de habilidades. O campo "Skill set" refere-se à categoria da habilidade, como "adição de frações". Se sua interface inclui uma CTAT Skill Window, você também pode inserir um rótulo que será exibido para o aluno; caso contrário, o nome da habilidade será exibido.

![Figura: Definindo um nome de habilidade, nome do conjunto e rótulo para a janela de habilidades.]( https://camo.githubusercontent.com/fbe899da68ce0ba090dfce14566b20e1a3a21369/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469742d736b696c6c2d6e616d652d6469616c6f672e706e67)
###### Figura: Definindo um nome de habilidade, nome do conjunto e rótulo para a janela de habilidades

As caixas de diálogo de nomes de habilidades subsequentes permitirão que você escolha em uma lista de habilidades existentes que você definiu.

### Salve suas alterações

Selecione **File > Save Graph** (ou use o atalho de teclado Ctrl-S ou Cmd -S) para salvar o grafo de comportamento em um diretório na sua CTAT Workspace (por exemplo, `<ctatworkspace> \ MyFractionAddition \ FinalBRDs \ `).

## Teste seu tutor

Agora você pode testar o tutor que criou. Defina o "Author Mode" do CTAT para **Test Tutor**.

![Figura: Configurando o Author Mode para testar o tutor.]( https://camo.githubusercontent.com/c8982432c37da27494f76c4277c06081bdd0ad2b/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f637461742d617574686f722d6d6f64652d746573742e706e67)
###### Figura: Configurando o *Author Mode* para testar o tutor.

Para testar seu tutor desde o início, clique no estado inicial do grafo de comportamento; então, interaja com a interface do estudante.

Para testar a partir de qualquer outra etapa do problema, clique no estado desejado no grafo de comportamento - a interface do estudante será atualizada para refletir o estado de solução de problemas - e, em seguida, interaja com a interface do estudante.

Você pode alternar entre os modos **Demonstrate** e **Test Tutor** ao mesmo tempo em que testa e aprimora gradativamente o seu tutor.