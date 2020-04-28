# Construindo uma interface de estudante em HTML para adição de frações

## Índice

1. [Introdução](https://github.com/sisotani/CTAT/wiki/Construindo-uma-interface-para-o-estudante-em-HTML#introdu%C3%A7%C3%A3o)
2. [Crie um pacote](https://github.com/sisotani/CTAT/wiki/Construindo-uma-interface-para-o-estudante-em-HTML#crie-um-pacote)
3. [Adicionando componentes do CTAT](https://github.com/sisotani/CTAT/wiki/Construindo-uma-interface-para-o-estudante-em-HTML#adicionando-componentes-no-ctat)
4. [Visualize seu tutor](https://github.com/sisotani/CTAT/wiki/Construindo-uma-interface-para-o-estudante-em-HTML#visualize-seu-tutor)
5. [Salve a interface do seu tutor](https://github.com/sisotani/CTAT/wiki/Construindo-uma-interface-para-o-estudante-em-HTML#salve-a-interface-do-seu-tutor)
6. [Próximos passos](https://github.com/sisotani/CTAT/wiki/Construindo-uma-interface-para-o-estudante-em-HTML#pr%C3%B3ximos-passos)

## Introdução

> Nota: Muitas das informações apresentadas aqui são também demonstradas neste [tutorial animado passo-a-passo](https://gracegsy.github.io/CTAT%20Prototype/tutorial-html-interface.html).

Neste tutorial você irá criar uma interface para estudante a fim de resolver problemas de adição de frações. Você utilizará o *CTAT HTML Editor* para construir sua interface.

> Importante: Se você nunca usou o *CTAT HTML Editor*, veja os requisitos e instruções no [Guia de início rápido](https://github.com/sisotani/CTAT/wiki/Guia-de-in%C3%ADcio-r%C3%A1pido). Para usar o editor é necessária uma conta do Google Drive ou Dropbox.

A interface finalizada é mostrada abaixo. Este é um projeto de interface (de muitos projetos possíveis) para resolver problemas de adição de frações. Sinta-se à vontade para seguir este modelo, expandi-lo ou criar algo completamente diferente.

![A interface de adição de frações finalizada.](https://camo.githubusercontent.com/3eae1053ec7a9411d920b6e33c0b452a050f437d/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d75695f6275696c642d66696e69736865642e706e67)
###### Figura: A interface de adição de frações finalizada.

## Crie um pacote

O primeiro passo na construção de uma interface para o estudante é abrir o **[CTAT HTML Editor](https://cdn.ctat.cs.cmu.edu/html-editor/editor.html)** em uma guia ou janela separada do navegador. Faça login no Google Drive ou Dropbox.

Depois de iniciar o editor, crie um novo pacote para a interface:

1. Selecione no menu **File > New Package**.
2. Use **MyFractionAddition** como o nome do pacote e clique em OK.

Uma pasta do pacote chamada *MyFractionAddition* é criada na pasta **CTAT** do Google Drive ou Dropbox. Um *package* (pacote) é uma pasta com um layout específico que armazenará todos os arquivos HTML, arquivos de grafo de comportamento e outros ativos (como imagens) para um ou mais tutores.

A área branca vazia no meio do editor é o plano de fundo da sua nova interface. Agora você está pronto para adicionar componentes do CTAT à sua interface. Todos os componentes do CTAT estão disponíveis no painel *Components* no canto superior esquerdo da janela do editor.
 
![O painel Components do CTAT HTML Editor.](https://camo.githubusercontent.com/c0de32d410495a68e9d2c2f189f38abe89165ab2/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d636f6d706f6e656e742d70616e656c2e706e67)
###### Figura: O painel *Components* do CTAT HTML Editor.

Se você a lista de componentes no painel não estiver visível, clique no sinal de mais ("+") para expandi-lo. Existem duas categorias de componentes: **CTAT Composite** e **CTAT Standard**. Esses são os componentes incluídos no CTAT que permitem que a interface HTML se comunique com o *CTAT Behavior Recorder*. Os componentes da última categoria, HTML, não são do CTAT; eles são componentes padrões HTML que não fazem parte dos sistemas tutores, mas às vezes são úteis em interfaces.

## Adicionando componentes no CTAT

Para construir uma interface, selecione um componente e solte-o no plano de fundo (este será o componente *Background*).

Para adicionar componentes à interface do seu tutor, você pode:

- Selecionar um componente no painel *Components*, mover o mouse para a área de plano de fundo e soltá-lo; ou
- Selecionar um componente no menu **Insert > CTAT Components**.

### Redimensione a interface

Você pode alterar as dimensões do seu tutor para o valor que quiser. (Nossa experiência sugere que uma boa regra prática é fazer uma interface de tutor com no máximo 920 pixels de largura por 720 pixels de altura.) Para alterar as dimensões do tutor, clique no plano de fundo para selecioná-lo; você deve ver *Background* na parte superior à direita do painel *Properties*. Em seguida, use o mouse para redimensionar o plano de fundo ou role até a parte inferior do painel de propriedades para alterar os valores de largura e altura na caixa **Position / Size**.

Por padrão, o editor posiciona e dimensiona os componentes usando uma grade de 20 x 20 pixels. Você pode desativar a opção **Snap to Grid** (encaixar na grade) clicando no ícone da grade na barra de ferramentas ou selecionando **Disable Snap to Grid** no menu *Edit*.
 
![Ícone Snap to Grid na barra de ferramentas.](https://camo.githubusercontent.com/cfb2055af5f8e29d0dc2e3b68700e9c56f68ff6b/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469746f722d746f6f6c6261722d736e61702d69636f6e2e706e67)
###### Figura: Ícone *Snap to Grid* na barra de ferramentas.

### Adicione os componentes de entrada de texto no CTAT

Em seguida, você pode adicionar componentes de entrada de texto ao plano de fundo para representar as várias frações. 
(Leia [CTATTextInput](https://github.com/CMUCTAT/CTAT/wiki/CTATTextInput) para informações detalhadas.)

Para adicionar um componente de entrada de texto:

1. Clique no item **Text Input** no painel *Components* e solte-o no plano de fundo.
2. Redimensione o componente usando o mouse.
3. Defina os parâmetros do componente usando o painel *Properties* à direita, como o alinhamento do texto, o tamanho da fonte, font-face e a visibilidade da borda.
4. **Digite um nome de identificação descritivo e exclusivo para o componente (veja abaixo)**.
 
![Adicionando e configurando um componente de entrada de texto.](https://camo.githubusercontent.com/e6be60e0a744dd270813d45751bd26157da8f6da/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d6164642d746578742d696e7075742e706e67)
###### Figura: Adicionando e configurando um componente de entrada de texto.

> Importante: Certifique-se de inserir um valor de identificação (ID) exclusivo para cada componente em sua interface. O ID do componente é seu identificador no processo de tutoria. Se houver um ID duplicado, seu tutor não saberá com qual componente o aluno está interagindo e não funcionará corretamente.

Em vez de fazer esse processo para cada componente de entrada de texto, você pode fazer esta etapa uma vez e copiar/colar o componente no plano de fundo. Se você usar esse método, lembre-se que **cada componente deve ter um valor de ID exclusivo**. Além disso, é importante que você nomeie seus componentes com nomes significativos antes de criar um grafo de comportamento (em vez de aceitar os nomes padrão que o editor atribui), pois os valores de ID serão usados nele. Se você alterar os nomes posteriormente na interface, também terá que alterá-los nos grafos de comportamento.

A tabela abaixo mostra os nomes que fornecemos aos componentes de texto em nossa interface de exemplo. Por coerência a outros tutoriais, recomendamos usar os mesmos nomes em sua interface:

Grupo de frações | ID do Numerador | ID do denominador
------------ | ------------ | ------------
Primeira fração dada | firstNumGiven | firstDenGiven
Segunda fração dada | SecNumGiven | SecDenGiven
Primeira fração convertida | firstNumConv | firstDenConv 
Segunda fração convertida | secNumConv | secDenConv
Primeira fração de resposta | ansNum1 | ansDen1
Segunda fração de resposta | ansNumFinal1 | ansDenFinal1

Após adicionar os componentes de entrada de texto e posicioná-los no plano, sua interface ficará parecida com a mostrada abaixo.
 
![A interface de estudante após adicionar componentes de entrada de texto ao plano.](https://camo.githubusercontent.com/940af7da367f445020b28460d4be6eb3761c05d4/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f7061727469616c2d6672616374696f6e2d6164646974696f6e2e706e67)
###### Figura: A interface de estudante após adicionar componentes de entrada de texto ao plano.

A seguir, vamos adicionar textos de instruções, linhas, e os botões de dica e de conclusão.

### Adicionando texto e linhas de instrução

Adicione texto à interface do estudante usando o componente **Text Field** do CTAT.

#### Para adicionar texto usando o Text Field:

1. Clique no item *Text Field* no painel *Components* e solte-o no plano de fundo.
2. Clique duas vezes no *Text Field* recém-criado e digite o texto desejado.
3. Defina os parâmetros do componente no painel *Properties*, como o alinhamento do texto, font-face e o tamanho da fonte.

Você pode adicionar textos como *Given Fractions* (frações dadas), *Converted Fractions* (frações convertidas) e *Simplified Answer* (resposta simplificada), assim como os símbolos + e =. Você também pode querer dar um título ao seu tutor e fornecer algumas instruções breves para o aluno. Assim como os componentes de entrada de texto, você pode definir propriedades para um campo de texto e em seguida copiar/colar para criar os outros.

Da mesma forma, você pode adicionar linhas para dividir frações usando o componente **Container**.

#### Para adicionar uma linha usando um Container:

1. No painel *Components* clique no item **Container** e solte-o no plano de fundo.
2. Na caixa **Border** do painel *Properties*, defina o **Width** para 2 e desmarque as opções **Btm**, **Left** e **Right**. Isso cria um *Container* com uma borda que você pode usar como uma linha.
3. Redimensione o *Container* para a largura apropriada e uma altura de 5. Se necessário, desabilite o *Snap to Grid*.
4. Arraste a linha para posicioná-la entre duas das caixas que representam uma fração.
5. Com a linha selecionada, clique no item **Send to back** da barra de ferramenta (seta para baixo) para garantir que a linha não esteja no topo das caixas de texto com as quais os alunos precisarão interagir.
 
![A interface após adicionar texto e linhas.](https://camo.githubusercontent.com/d073c9f4690ce7ddc573ca47e19c781092eb3fa6/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d75695f6275696c642d7061727469616c2e706e67)
###### Figura: A interface após adicionar texto e linhas.

### Adicione um botão de conclusão, um botão de dica e uma janela de dica

Agora que você incluiu os componentes específicos de uma interface que realiza adição de frações, é necessário adicionar componentes que permitam que o aluno indique quando terminou o problema, que solicite dicas quando precisar de ajuda e que receba o feedback do tutor quando cometer erros. O editor fornece um componente do tipo *Composite* (componente composto) chamado **Hint Widget**, que inclui uma *Hint Window* (janela de dica), um *Hint Button* (botão de dica) e um *Done Button* (botão de conclusão).

1. No painel *Components*, clique no item **Hint Widget** (na categoria **CTAT Composite**) e solte-o no plano de fundo.
2. Usando o painel *Properties*, defina os parâmetros do componente conforme desejado, como bordas, tamanho da fonte e font-face. (Obs: o texto da *Hint Window* é sempre alinhado à esquerda.)

> Nota: Uma interface de tutor pode ter apenas uma *Hint Window*, um *Hint Button* e um *Done Button*. Por padrão, o *Hint Button* recebe a identificação "hint" e o *Done Button* recebe o ID "done". Quando você define um ID para o *Widget Hint*, ele é atribuído à *Hint Window*.
 
![A interface após adicionar um Hint Widget.](https://camo.githubusercontent.com/84bdd7c1084284f80da8f1426122b1daa2c46745/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d75695f6275696c642d7061727469616c2d68696e742d7769646765742e706e67)
###### Figura: A interface após adicionar um *Hint Widget*.

> Dica: O CTAT fornece componentes individuais para *Hint Window*, *Hint Button* e *Done Button* sob a categoria **CTAT Standard**. Você pode usá-los ao invés do *Widget Hint* se preferir um layout diferente.

### Defina uma ordem de tabulação

Ordem de tabulação é a sequência em que o "foco" é dado a cada componente do tutor quando o usuário pressiona Tab ou Enter. Você pode definir uma ordem de tabulação especificando um índice numérico para cada componente. O foco ocorre em ordem numérica, começando com o número de menor índice; depois que ele atinge o valor de tabulação mais alto, ele retorna ao de menor índice.

> Importante: A ordem de tabulação dos componentes na interface do seu tutor não apenas orienta o aluno através do problema - é fundamental para garantir que as informações sejam enviadas ao inserir a entrada. **Quando criados no editor, os componentes do CTAT têm um valor padrão de tabulação igual a "1"**.

Defina a ordem de tabulação para cada componente com o qual o aluno irá interagir para completar o problema. Para o tutor de adição de frações, isso inclui todos os componentes *Text Input* e o *Done Button* (botão de conclusão). Você não precisa definir uma ordem de tabulação para os componentes *Text Field*, pois eles são usados apenas para exibir texto.

![Definindo uma ordem de tabulação.](https://camo.githubusercontent.com/dd107e21304f1e3583ff6ebde0aee1cf02874783/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f7461622d6f726465722d70726f70657274792e706e67)
###### Figura: Definindo uma ordem de tabulação.

Por exemplo, você pode definir o índice de tabulação dos quatro componentes *Text Input* em *Given Fractions* de "1" a "4". Em seguida, se quiser que o aluno insira primeiro os denominadores menos comuns, você pode definir o índice de tabulação dos dois componentes *Text Input* do denominador em *Converted Fractions* como "5" e "6", e assim por diante.

> Nota: Certifique-se de definir o número do índice de tabulação para o *Done Button* (botão de conclusão). Clicar no botão de conclusão é o último passo de qualquer problema e, portanto, deve ter o maior número de índice.

## Visualize seu tutor

Para visualizar sua interface no editor, o **CTAT for HTML and Flash** precisa estar em execução.

1. Inicie o **CTAT for HTML and Flash**.
2. Enquanto o CTAT está sendo executado com uma nova guia *Graph* em branco, clique em **View > Launch** no editor.

A interface do estudante aparecerá na janela *Student Interface* do navegador e um indicador na guia *Graph* do CTAT deverá mudar de preto para verde.

A imagem abaixo mostra a interface do tutor quando é iniciada pelo editor.
 
![Visualizando a interface do estudante.](https://camo.githubusercontent.com/b5568ac4df7562a2f9d60daa5e0fbb886247b8ff/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d75695f6275696c642d707265766965772e706e67)
###### Figura: Visualizando a interface do estudante.

## Salve a interface do seu tutor

1. No editor, escolha **File > Save** para salvá-la no pacote **MyFractionAddition** que você criou anteriormente.
2. Selecione o nome do seu pacote na lista suspensa da janela **Save to Package**.
3. Digite o nome **fractionAddition** no campo **Interface Name** e salve clicando em OK.
   - O arquivo de interface é salvo na pasta HTML do pacote MyFractionAddition.
   - Um arquivo CSS (Cascading Style Sheet) chamado **fractionAddition-styles.css** é salvo na pasta **HTML / Assets** do seu pacote. Este arquivo de folha de estilo contém informações sobre as fontes, bordas e outros atributos visuais definidos para os componentes na sua interface.
 
![Salvando a interface de estudante no pacote *MyFractionAddition*.](https://camo.githubusercontent.com/ed31681c6d4b034eb3e502b92ea2dc854739e3d9/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f736176652d746f2d7061636b6167652d6469616c6f672e706e67)
###### Figura: Salvando a interface de estudante no pacote *MyFractionAddition*.

> Importante: Quando a sua interface é salva, passam a existir **dois** arquivos *.html*: um chamado **fractionAddition.ed.html** e o outro **fractionAddition.html**. O primeiro contém informações extras que o editor precisa para permitir que você continue a editar mais tarde; o segundo não possui esses adicionais e é adequado para uso fora do editor.

## Próximos passos

Construir uma interface é o primeiro passo para desenvolver um tutor. A próxima etapa é criar um tutor rastreador de padrões ou um tutor cognitivo. Um tutor rastreador de padrões pode ser criado em um período de tempo relativamente curto, sem programação. Também pode servir como um protótipo para um tutor cognitivo.

Saiba mais:

- [Criando um tutor rastreador de padrões para adição de frações](https://github.com/sisotani/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es) 
- [Construindo um tutor cognitivo para adição de frações](https://github.com/sisotani/CTAT/wiki/Criando-um-tutor-cognitivo)