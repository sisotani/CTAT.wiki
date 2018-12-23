# Construindo uma interface de estudante em HTML para adição de fração

## Índice

1. Introdução
2. Crie um pacote
3. Adicionando componentes do CTAT
4. Visualize seu tutor
5. Salve a interface do seu tutor
6. Próximos passos

## Introdução

> Nota: Muitas das informações apresentadas aqui são também demonstradas neste tutorial passo-a-passo animado.

Neste tutorial você irá criar uma interface para o aluno a fim de resolver problemas de adição de frações. Você utilizará o CTAT HTML Editor para construir sua interface.

> Importante: Se você nunca usou o CTAT HTML Editor, por favor veja os requisitos e instruções no Guia de início rápido. Uma conta do Google Drive ou Dropbox é necessária para usar o editor.

A interface finalizada é mostrada abaixo. Este é um projeto de interface (de muitos projetos possíveis) para resolver problemas de adição de frações. Sinta-se à vontade para seguir este modelo, expandi-lo ou criar algo completamente diferente.

![A interface de adição de fração finalizada.](https://camo.githubusercontent.com/3eae1053ec7a9411d920b6e33c0b452a050f437d/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d75695f6275696c642d66696e69736865642e706e67)
 
## Crie um pacote

O primeiro passo na construção de uma interface para o aluno é abrir o CTAT HTML Editor em uma guia ou janela separada do navegador. Faça login no Google Drive ou no Dropbox.

Depois de iniciar o editor, crie um novo pacote para a interface:

1. Selecione **File > New Package** no menu.
2. Use  MyFractionAddition  como o nome do pacote e clique em OK.

Uma pasta do pacote chamada MyFractionAddition é criada na pasta CTAT do Google Drive ou Dropbox.  Um package (pacote) é uma pasta com um layout específico que armazenará todos os arquivos HTML, arquivos de grafo de comportamento e outros ativos (como imagens) para um ou mais tutores.

A área branca vazia no meio do editor é o plano de fundo da sua nova interface. Agora você está pronto para adicionar componentes do CTAT à sua interface. Todos os componentes do CTAT estão disponíveis no painel Components no canto superior esquerdo da janela do editor.
 
![O painel Componentes no editor de HTML do CTAT.](https://camo.githubusercontent.com/c0de32d410495a68e9d2c2f189f38abe89165ab2/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d636f6d706f6e656e742d70616e656c2e706e67)

Se você não visualizar a lista de componentes no painel, clique no sinal de mais ("+") para expandi-lo. No painel, existem duas categorias de componentes do CTAT:   CTAT Composite   e  CTAT Standard. Esses são os componentes incluídos no CTAT que permitem que a interface HTML se comunique com o gravador de comportamento do CTAT (CTAT behavior recorder). Os componentes na última categoria, HTML , não são componentes do CTAT; eles são componentes padrões HTML que não fazem parte dos sistemas tutoress, mas às vezes são úteis em interfaces.

## Adicionando componentes no CTAT

Para construir uma interface, selecione um componente e solte-o no plano de fundo da sua interface (esse é o componente Background).

Para adicionar componentes à interface do seu tutor, você pode:

- Selecionar um componente no painel Components, mover o mouse para a área de plano de fundo e soltar o componente; ou
- Selecionar um componente no menu **Insert > CTAT Components**.

### Redimensione a interface

Você pode alterar as dimensões do seu tutor para ser o que quiser. (Nossa experiência sugere que uma boa regra prática é fazer uma interface de tutor com no máximo 920 pixels de largura por 720 pixels de altura.) Para alterar as dimensões do tutor, clique no plano de fundo para selecioná-lo; você deve ver "Background" na parte superior do painel "Propriedades" à direita. Em seguida, use o mouse para redimensionar o plano de fundo ou role até a parte inferior do painel "Properties"   Position / Size caixa e alterar os valores para a largura e altura.

Por padrão, o editor posiciona e dimensiona os componentes usando uma grade de 20 x 20 pixels. Você pode desativar   Snap to Grid   clicando no ícone da grade na barra de ferramentas ou selecionando **Disable Snap to Grid** do menu “Edit”.
 
![Ícone Snap to Grid na barra de ferramentas](https://camo.githubusercontent.com/cfb2055af5f8e29d0dc2e3b68700e9c56f68ff6b/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469746f722d746f6f6c6261722d736e61702d69636f6e2e706e67)

### Adicione os componentes de entrada de texto CTAT

Em seguida, você pode adicionar componentes de entrada de texto ao plano de fundo para representar as várias frações. 
(Leia CTATTextInput para documentação detalhada.)

Para adicionar um componente de entrada de texto:

1. Clique no item Text Input no painel Componentes e solte-o no plano de fundo.
2. Redimensione o componente usando o mouse.
3. Defina os parâmetros do componente, como o alinhamento do texto, o tamanho da fonte, a face da fonte e a visibilidade da borda, usando o painel "Propriedades" à direita.
4. Digite um nome de identificação descritivo e exclusivo para o componente (veja abaixo).
 
#### Adicionando e configurando um componente de entrada de texto

> Importante: Certifique-se de inserir um valor de ID exclusivo para cada componente em sua interface. O ID do componente é seu identificador para tutoria. Se houver um ID duplicado, seu tutor não saberá com qual componente o aluno está interagindo e fará com que o tutor não funcione corretamente.

Em vez de fazer esse processo para cada componente de entrada de texto, você pode fazer isso para um e copiar e colar o componente no plano de fundo. Se você usar esse método, lembre-se que   cada componente deve ter um valor de ID exclusivo. Além disso, é importante que você nomeie seus componentes com nomes significativos antes de criar um grafo de comportamento (em vez de aceitar os nomes padrão que o editor atribui), pois os valores de ID serão usados no grafo. Se você alterar os nomes posteriormente na interface, também terá que alterá-los nos grafos de comportamento.

A tabela abaixo mostra os nomes que fornecemos aos componentes de texto em nossa interface de exemplo. Para consistência com outros tutoriais, recomendamos usar os mesmos nomes em sua interface:

Grupo de frações | ID do Numerador | ID do denominador
------------ | ------------ | ------------
Primeira fração dada | firstNumGiven | firstDenGiven
Segunda fração dada | SecNumGiven | SecDenGiven
Primeira fração convertida | firstNumConv | firstDenConv 
Segunda fração convertida | secNumConv | secDenConv
Fração de primeira resposta | ansNum1 | ansDen1
Segunda fração de resposta | ansNumFinal1 | ansDenFinal1

Depois de adicionar os componentes de entrada de texto e posicioná-los no palco, sua interface pode se parecer com a mostrada abaixo.
 
![A interface do aluno depois de adicionar componentes de entrada de texto ao palco.](https://camo.githubusercontent.com/940af7da367f445020b28460d4be6eb3761c05d4/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f7061727469616c2d6672616374696f6e2d6164646974696f6e2e706e67)

A seguir, vamos adicionar texto instrucional, algumas linhas, e a dica e botões de conclusão.

### Adicionar texto e linhas de instrução

Adicione texto à interface do aluno usando o componente Text Field (Campo de texto) do CTAT.

#### Para adicionar texto usando o Text Field:

1. Clique no item Text Field no painel Components e solte-o no plano de fundo.
2. Clique duas vezes no Text Field e digite o texto desejado.
3. Defina os parâmetros do componente, como o alinhamento do texto, o tamanho da fonte e a face da fonte, usando o painel Propriedades.

Você pode adicionar texto como "Frações atribuídas", "Frações convertidas" e "Resposta simplificada", bem como os símbolos + e =. Você também pode querer dar um título ao seu tutor e fornecer algumas instruções breves para o aluno. Assim como os componentes de entrada de texto, você pode criar e definir propriedades para um campo de texto e, em seguida, copiar e colar para criar os outros.

Da mesma forma, você pode adicionar linhas para dividir frações usando o componente Container.

#### Para adicionar uma linha usando um “Container”:
1. Clique no item Container no painel Components e solte-o no plano de fundo.
2. Na caixa “Border” do painel Properties Propriedades, defina o   Width   para 2 e desmarque a   Btm,   Left e   Right  caixas. Isso cria um contêiner com uma borda que você pode usar como uma linha.
3. Redimensione o container para a largura apropriada e uma altura de 5 . Desative o snap-to-grid (encaixe na grade), se necessário.
4. Arraste a linha para posicioná-la entre duas das caixas que representam uma fração.
5. Com a linha selecionada, clique na seta para baixo "Send to back" na barra de ferramentas para garantir que a linha não esteja no topo das caixas de texto com as quais os alunos precisarão interagir.
 
![A interface depois de adicionar texto e linhas.](https://camo.githubusercontent.com/d073c9f4690ce7ddc573ca47e19c781092eb3fa6/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d75695f6275696c642d7061727469616c2e706e67)

### Adicione um botão concluído, um botão de dicas e uma janela de sugestões

Agora que você concluiu a adição de componentes específicos de uma interface de adição de frações, é necessário adicionar componentes que permitam que o aluno 1) indique quando eles terminaram o problema, 2) solicite dicas quando precisarem de ajuda e 3) receber feedback do tutor quando cometem erros. O editor fornece um componente "composite", chamado de Hint Widget, que inclui uma janela de dica, um botão de dica e um botão concluído.

1. Clique no item Hint Widget no painel Componentes (sob o   Composite CTAT   categoria) e solte-o no plano de fundo.
2. Defina os parâmetros do componente, como bordas, tamanho da fonte e face da fonte, usando o painel Propriedades conforme desejado. (Nota: o texto na janela de sugestões é sempre alinhado à esquerda .)

> Nota: Uma interface de tutor pode ter apenas um botão Hint Window, Hint e o botão Done . Por padrão, o botão Dica recebe a identificação "dica" e o botão Concluído recebe o ID "concluído".Quando você define um ID para o Widget Hint, o ID é atribuído à janela de dicas.
 
![A interface depois de adicionar um widget Hint.](https://camo.githubusercontent.com/84bdd7c1084284f80da8f1426122b1daa2c46745/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d75695f6275696c642d7061727469616c2d68696e742d7769646765742e706e67)

> Dica: O CTAT fornece componentes individuais para a janela de dica, botão de dica e botão concluído sob a categoria CTAT Standard. Você pode usá-los em vez do widget Hint se preferir um layout diferente.

### Definir uma ordem de tabulação
U
ma ordem de tabulação é a ordem em que "foco" é dado a cada componente no tutor quando o usuário pressiona a guia ou entra. Você define uma ordem de tabulação especificando um índice numérico para cada componente. O foco ocorre em ordem numérica, começando com o menor número de índice . Depois que o foco atinge o índice de tabulação mais alto, ele retorna ao menor número de índice.

> Importante: A ordem de tabulação dos componentes na interface do seu tutor não apenas orienta o aluno através do problema - é fundamental garantir que sua entrada seja enviada ao inserir a entrada e pressionar a tecla Tab.   Os componentes do CTAT têm um valor de ordem de tabulação de "1" por padrão quando criados no editor.

Defina a ordem de tabulação para cada componente com o qual o aluno irá interagir para completar o problema. Para o tutor de adição de fração, que inclui todos os componentes de Entrada de Texto e o botão Concluído você não precisa definir uma ordem de tabulação para os componentes do campo de texto, pois eles são usados apenas para exibir texto.

![Definindo uma ordem de tabulação.](https://camo.githubusercontent.com/dd107e21304f1e3583ff6ebde0aee1cf02874783/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f7461622d6f726465722d70726f70657274792e706e67)

Por exemplo, você pode definir o índice de tabulação dos quatro componentes de Entrada de Texto em "Given Fractions" como "1" a "4". Em seguida, você pode definir o índice de tabulação dos dois componentes Text Input do denominador em "Frações convertidas" como "5" e "6" se quiser que o aluno insira os denominadores menos comuns primeiro e assim por diante.

> Nota: Certifique-se de definir o número do índice do separador para o botão Concluído . Clicar no botão Concluído é o último passo de qualquer problema e, portanto, deve ter o maior número de índice.

## Visualize seu tutor

Para visualizar sua interface no editor, o **CTAT for HTML and Flash** precisa estar em execução.

1. Inicie o **CTAT for HTML and Flash** para desktop.
2. Enquanto o CTAT está sendo executado com uma guia em branco do Graph aberta, escolha **View > Launch** no editor.

A interface do aluno aparecerá em sua própria interface do aluno no seu navegador e um indicador na guia CTAT Graph deverá mudar de preto para verde quando a interface for conectada.

A imagem abaixo mostra a interface do tutor quando é lançada do editor.
 
![Visualizando a interface do aluno.](https://camo.githubusercontent.com/b5568ac4df7562a2f9d60daa5e0fbb886247b8ff/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d75695f6275696c642d707265766965772e706e67)

## Salve a interface do seu tutor

1. No editor, escolha **File > Save** para salvá-lo no pacote MyFractionAddition que você criou anteriormente.
2. Selecione o nome do seu pacote na lista suspensa da janela Save to Package .
3. Digite o nome fractionAddition no campo Interface Name e salve clicando em OK.
   - O arquivo de interface é salvo na pasta HTML da pasta do pacote MyFractionAddition.
   - Um arquivo CSS (Cascading Style Sheet) chamado fractionAddition-styles.css é salvo na pasta HTML / Assets do seu pacote. Este arquivo de folha de estilo contém informações sobre as fontes, bordas e outros atributos visuais definidos para os componentes na sua interface.
 
![Salvando a interface do aluno no pacote MyFractionAddition.](https://camo.githubusercontent.com/ed31681c6d4b034eb3e502b92ea2dc854739e3d9/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f736176652d746f2d7061636b6167652d6469616c6f672e706e67)

> Importante: Quando você salva sua interface existem dois arquivos .html: um chamado fractionAddition.ed.html e um chamado fractionAddition.html. O primeiro contém informações extras que o editor precisa para permitir que você continue a editar mais tarde; a segunda não possui essas informações extras e é adequada para uso fora do editor.

## Próximos passos

Construir uma interface é o primeiro passo para fazer um tutor. O próximo passo é criar um tutor rastreador de padrões    ou um tutor cognitivo . Um tutor rastreador de padrões pode ser criado em um período de tempo relativamente curto sem programação. Também pode servir como um protótipo para um tutor cognitivo.

Saiba mais:

- Criando um tutor rastreador de padrões para adição de fração 
- Construindo um tutor cognitivo para adição de fração
 

