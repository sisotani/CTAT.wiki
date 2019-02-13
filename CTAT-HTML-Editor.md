## Índice

1. [Introdução]()
2. [Visão geral das ferramentas do editor]()
   1. [Plano de fundo]()
   2. [Menus]()
   3. [Barra de ferramentas]()
   4. [Paleta de componentes]()
   5. [Painel Propriedades]()
   6. [Barra de status]()

## Introdução

O *CTAT HTML Editor* é uma ferramenta baseada na web que suporta a criação de interfaces de “arrastar e soltar” sem codificar HTML diretamente. O editor permite que os usuários criem rapidamente interfaces de tutor usando os componentes do CTAT.

O editor coloca todos os componentes em locais fixos na interface do tutor. Dependendo da complexidade de sua interface, o uso da saída do editor como está pode ser suficiente para suas necessidades. Se você deseja recursos HTML mais sofisticados, como layouts flexíveis que são redimensionados para diferentes formatos de tela, você pode começar com um protótipo criado no editor e alternar para editar manualmente os arquivos **.html** de saída.

O editor está hospedado no [site da CTAT CDN](http://cdn.ctat.cs.cmu.edu/html-editor/editor.html).

> Importante: Se você nunca usou o CTAT HTML Editor, por favor, veja os requisitos e instruções no [Guia de Início Rápido](https://github.com/sisotani/CTAT/wiki/Guia-de-in%C3%ADcio-r%C3%A1pido). Uma conta do Google Drive ou Dropbox é necessária para usar o editor.

## Visão geral das ferramentas do editor

A janela principal contém uma área de fundo em branco no centro (1), uma barra de menu (2), uma barra de ferramentas (3), uma paleta de componentes (4), um painel de propriedades (5) e uma barra de status (6) .

![Ferramentas do CTAT HTML Editor](https://camo.githubusercontent.com/5ab26ad73c7949d18d0a9ba16b5edb4759659d31/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d656469746f722d746f6f6c732d6f766572766965772e706e67)
##### Figura: Ferramentas do *CTAT HTML Editor*.

### Plano de fundo

O *Background* (às vezes chamado de *stage*) é um *container* simples que define sua interface de tutor. É aqui que você deve colocar todos os componentes do CTAT ou não que compõem seu tutor.

Você pode alterar a largura e a altura arrastando um lado ou canto do *container* de fundo ou pode definir os valores de **largura** (width) e **altura** (height)  no painel *Properties*, na opção **Position / Size** . Tal como acontece com todos os componentes que você adiciona à sua interface no editor, o tutor é sempre exibido usando a largura e a altura especificadas. Você deve considerar o tamanho e a orientação dos dispositivos nos quais espera que seu tutor seja usado ao definir a largura e a altura.

> Dica: Algumas propriedades de um **container** são herdadas por itens no **container**. Por exemplo, se você quiser que todo o texto exibido na interface do seu professor seja o mesmo, você pode definir o tamanho da fonte, a cor e assim por diante, para o Fundo antes de adicionar outros componentes. Quando você adiciona outros componentes, eles herdam automaticamente o mesmo tamanho de fonte, cor, etc., mas você pode substituir as configurações herdadas de qualquer componente conforme necessário.

### Menus

A barra de menus inclui as opções típicas de menu que você esperaria encontrar em um editor.

* File
  * **New Package**: Cria um novo conjunto de pastas vazias com a estrutura recomendada para um novo tutor CTAT. Solicita um nome para fornecer à nova pasta do pacote.
  * **New File**: abre um novo arquivo de interface em branco. Se outro arquivo já estiver aberto e tiver alterações não salvas, você será solicitado a salvar ou descartar as alterações.
  * **Open File**: abre um arquivo de interface existente.   Nota: apenas arquivos com o   .ed.html   extensão pode ser aberta no editor.
  * **Save**: Salva o arquivo de interface atual, substituindo o arquivo existente (se salvo anteriormente).
  * **Save As...**: Salva o arquivo de interface atual usando um novo nome de arquivo.
  * **Download Package**: faz o download de uma pasta de pacote existente e todo o seu conteúdo como um arquivo .zip.

* Edit
  * Para as opções **Copy, Paste, Undo, Redo, Delete selection, Enable/Disable Snap to grid, Bring to front, Bring forward, Send backwards**, e **Send to back**, veja os itens de menu da [Barra de ferramentas]().
  * **Arrange**: Alinhar dois ou mais componentes selecionados ou distribuir três ou mais componentes selecionados. 
    * **Align left** [alinhar à esquerda]
    * **Align center (horizontal)** [alinhar centro (horizontal)] 
    * **Align right** [alinhar à direita]
    * **Align top** [alinhar o topo]
    * **Align center (vertical)** [alinhar centro (vertical)]
    * **Align bottom** [alinhar o fundo]
    * **Distribute horizontal** [distribuir horizontal]
    * **Distribute vertical** [distribuir vertical]

* View
  * **Launch interface**: abre a interface em uma nova janela para conexão com as ferramentas de criação.
  * **Show/Hide Tab Order**: mostra temporariamente o número do pedido de tabulação ao lado de todos os componentes no palco.
  * **Groups**: mostra todos os grupos de componentes criados **Grouping List** . Se algum desses grupos estiver definido na interface, o nome do grupo será listado em um submenu; mouse sobre o nome listado destaca os componentes desse grupo e, ao clicar no nome listado, abre o editor de grupos.
  * **Stylesheets**: Mostra todos os arquivos CSS externos que foram inseridos (com o **Insert > Stylesheet**  menu, por exemplo). Se algum arquivo CSS tiver sido inserido , o nome do arquivo será listado em um submenu e, ao clicar no nome do arquivo, o arquivo será removido. arquivo css da interface.
  * **Scripts** : mostra todos os arquivos JavaScript externos que foram inseridos (com o   Inserir> Script JS   menu, por exemplo). Se algum arquivo JavaScript tiver sido inserido , o nome do arquivo será listado em um submenu e, ao clicar no nome do arquivo, o arquivo será removido. arquivo js da interface.
  * **Custom CSS**: abre o diálogo **Edit CSS Rules**.  A caixa de diálogo permite adicionar ou editar estilos salvos diretamente no arquivo .html.

* Insert
  * **Image**: Abre o diálogo **Choose Image**, permitindo que você insira uma imagem em sua interface. Este é um componente HTML genérico que não é capaz de tutor.
  * **Container**: insere um contêiner (isto é, um   <div>   elemento) que pode ser útil para definir o layout ou aparência da interface. Este é um componente HTML genérico que não é capaz de tutor.
  * **CTAT Component**: insere um componente CTAT padrão em sua interface quando você clica em um dos itens do submenu.
  * **Grouping List**: Abre o   Novo grupo   diálogo, permitindo que você especifique uma lista de componentes CTAT para inclusão em um grupo. Quaisquer componentes CTAT que são selecionados antes de abrir o   Novo grupo   diálogo são adicionados automaticamente à lista. (Vejo   CTATGroupingComponent   Para maiores informações.)
  * **Multiple Choice**: abre o   Nova pergunta   diálogo, que permite criar um grupo de botões de opção CTAT ou um grupo de caixas de verificação CTAT.
  * **Stylesheet**: Insere uma referência a um arquivo externo de folha de estilo CSS.
  * **JS Script**: insere uma referência a um arquivo JavaScript externo.

* Help
  * **CTAT HTML Documentation**: Abre a documentação do CTAT em uma guia separada do navegador.
  * **Report a bug or ask a question**: Abre o fórum dos usuários do CTAT nos Grupos do Google.

### Barra de ferramentas

A barra de ferramentas contém ícones nos quais você pode clicar como atalhos para as funcionalidades mais usadas.

![](https://camo.githubusercontent.com/66ce87c07b41ad76224a446e5e7de6a8450c9a36/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f736176652d69636f6e2e706e67) **Save** : Salve a interface. Solicita um pacote e nome de arquivo se a interface for nova.

![](https://camo.githubusercontent.com/a373230f8dc50b193e678bc4738724b57b54063e/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f756e646f2d69636f6e2e706e67) **Undo**: desfaz a alteração mais recente na interface.

![]( https://camo.githubusercontent.com/dd847a92b658fc881b3e51842658d11f0618951e/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f7265646f2d69636f6e2e706e67) **Redo**: refaz a última alteração que foi desfeita   Undo.

![]( https://camo.githubusercontent.com/ad1d4e64b5d33045d415614df9d3a462134b1dc7/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f64656c6574652d69636f6e2e706e67) **Delete**: Apagar o (s) componente (s) selecionado (s) da interface.

![]( https://camo.githubusercontent.com/886a61cb35fe8414b6aaf86816bb5d280898f91f/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f636f70792d69636f6e2e706e67) **Copy**: Copie o (s) componente (s) selecionado (s) para a área de transferência.

![]( https://camo.githubusercontent.com/32212cc0e58fbb5ead505ed3d0659be22c78ea3a/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f70617374652d69636f6e2e706e67) **Paste**: Cole o (s) último (s) componente (s) copiado (s) da área de transferência para a interface.

![]( https://camo.githubusercontent.com/56d4ec114d0bee2012255f074559107a476bd694/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f66726f6e742d69636f6e2e706e67) **Bring to front**: Se um ou mais componentes estiverem na parte superior do componente selecionado, o componente selecionado será movido para cima dos outros componentes.

![]( https://camo.githubusercontent.com/67e416563d788b86ce3a219a925620a4c6428612/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f666f72776172642d69636f6e2e706e67) **Bring forward**: Se um ou mais componentes estiverem no topo do componente selecionado, o componente selecionado é movido acima do componente imediatamente sobre ele.

![]( https://camo.githubusercontent.com/97af80b9e6d53eaf234dadada88ea193f94689d4/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6261636b776172642d69636f6e2e706e67) **Send backward**: Se um ou mais componentes estiverem abaixo do componente selecionado, o componente selecionado é movido abaixo do componente imediatamente abaixo dele.

![]( https://camo.githubusercontent.com/0bd9643be40e26bffe0cab03f305df4bb198615f/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6261636b2d69636f6e2e706e67) **Send to back**: Se um ou mais componentes estiverem abaixo do componente selecionado, o componente selecionado é movido para baixo dos outros componentes.

![]( https://camo.githubusercontent.com/a55dbb96d98eb0fc86adb4c482aa87f68148f081/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6a732d69636f6e2e706e67) **Import JavaScript file**: importe um arquivo JavaScript na interface.

![]( https://camo.githubusercontent.com/bf5a1ed41419ce458eed709716fd8e768322a195/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6373732d69636f6e2e706e67) **Import CSS file**: Importe um arquivo CSS (Cascading Style Sheet) na interface.

![]( https://camo.githubusercontent.com/5f81d1fd3273fbd38f8bc6c025e21894734cf225/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f677269642d69636f6e2e706e67) **Enable/Disable snap to grid**: Se ativada, os componentes serão automaticamente movidos para a junção de grade mais próxima quando adicionados ou movidos na interface .

![]( https://camo.githubusercontent.com/87e3251f8f5814ce9ffa1c544d2b090ca62ada97/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6c6173736f2d69636f6e2e706e67) **Lasso tool**: Quando ativado, o ponteiro do mouse muda para permitir que você mantenha pressionado um botão do mouse e arraste para selecionar vários componentes ao mesmo tempo. Quando o botão do mouse é solto , os itens são selecionados e a ferramenta Laço fica desativada até que o ícone seja selecionado novamente.

![]( https://camo.githubusercontent.com/0fc5b17a7d9b703c269c8bc4f3ecf8d56b73b630/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6c61756e63682d69636f6e2e706e67) **Launch interface**: abre a interface em uma nova janela para conexão com as ferramentas de criação.

![]( https://camo.githubusercontent.com/d70a9e2f5ef6d0a6fe1037c2b8dffc19f89d08f2/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68656c702d69636f6e2e706e67) **Help**: Abre a documentação do CTAT em uma nova guia ou janela do navegador.

### Paleta de componentes

A paleta Componente contém uma lista de todos os componentes que podem ser adicionados à sua interface no editor. A paleta tem três seções:

1. **CTAT Composite**: São componentes compostos por mais de um componente padrão CTAT. Por exemplo, o   Widget de sugestões   é um componente único composto por um  CTATHintWindow ,   CTATHintButton e   CTATDoneButton   e é fornecido por conveniência.
2. **CTAT Standard**: Estes são os componentes CTAT padrão que suportam tutoria.
3. **HTML**: esses são componentes HTML genéricos que não oferecem suporte para tutoria. Eles podem ser úteis para definir o layout ou a aparência da interface. Por exemplo, você pode usar um componente HTML Image para exibir um logotipo nas interfaces do seu tutor.

Clicar em um componente na paleta faz com que um novo componente seja arrastado . Mova o ponteiro do mouse para o palco e clique novamente para soltar o componente. Para dois dos componentes compostos ( Lista de Agrupamento   e   Múltipla escolha ), clicando no nome na paleta abre uma janela de diálogo, permitindo que você defina os parâmetros iniciais necessários para o componente antes que ele seja adicionado ao cenário.

> Nota: Outros componentes HTML podem ser adicionados à sua interface   fora do editor , por exemplo, editando o arquivo gerado   arquivo interfaceName .html em um editor de texto. Lembre-se de que, se você modificar sua interface HTML fora do editor, não poderá ver essas alterações no editor e que as alterações feitas na interface feitas no editor substituirão as alterações feitas fora do editor.

### Painel Propriedades

O painel Propriedades permite definir várias propriedades para definir e estilizar seus componentes. As configurações disponíveis dependem do componente atualmente selecionado . Nem todas as configurações são apropriadas para todos os componentes.

As propriedades são agrupadas em seções:

* **Attributes**: Esta seção é onde você especifica o nome (o   identidade   atributo) do componente e - para componentes CTAT - quaisquer configurações que inicializem o componente e controlem as tutorias.
* **Colors / Background**: Esta seção é onde você especifica a cor do primeiro plano e do plano de fundo (ou imagem) do componente. Para componentes baseados em texto, o   primeiro plano   refere-se à cor do texto.
* **Border**: Esta seção é onde você especifica a borda do componente.
* **Font**: Esta seção é onde você especifica a fonte do texto do componente.
* **Margins / Padding**: esta seção é onde você especifica as margens e o preenchimento para controlar o espaço ao redor do componente.
* **Position / Size**: Esta seção é onde você especifica a posição e a largura e a altura do componente.
Observe o sinal de menos no canto superior direito de cada seção. Clicar no sinal de menos recolhe essa seção. Se uma seção for recolhida , um sinal de mais será exibido. Clicar no sinal de mais expande a seção.

### Barra de status

A barra de status abaixo da área do palco fornece informações úteis enquanto você trabalha na sua interface. Ele é dividido nas quatro seções a seguir da esquerda para a direita:

1. Mensagens do sistema, como notificações quando um pacote é criado ou arquivos são carregados.
2. O pacote, a pasta e o nome do arquivo da interface atual, por exemplo, " MyFractionAddition / HTML / fractionAddition ".
3. O tipo do componente atualmente sob o ponteiro do mouse, como "Entrada de texto CTAT" ou "Segundo plano".
4. As coordenadas x , y do ponteiro do mouse no palco, em relação ao plano de fundo.