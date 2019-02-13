## Índice

1. [Introdução](https://github.com/sisotani/CTAT/wiki/CTAT-HTML-Editor#introdu%C3%A7%C3%A3o)
2. [Visão geral das ferramentas do editor](https://github.com/sisotani/CTAT/wiki/CTAT-HTML-Editor#vis%C3%A3o-geral-das-ferramentas-do-editor)
   1. [Plano de fundo](https://github.com/sisotani/CTAT/wiki/CTAT-HTML-Editor#plano-de-fundo)
   2. [Menus](https://github.com/sisotani/CTAT/wiki/CTAT-HTML-Editor#menus)
   3. [Barra de ferramentas](https://github.com/sisotani/CTAT/wiki/CTAT-HTML-Editor#barra-de-ferramentas)
   4. [Paleta *Component*](https://github.com/sisotani/CTAT/wiki/CTAT-HTML-Editor#paleta-component)
   5. [Painel *Properties*](https://github.com/sisotani/CTAT/wiki/CTAT-HTML-Editor#painel-properties)
   6. [Barra de status](https://github.com/sisotani/CTAT/wiki/CTAT-HTML-Editor#barra-de-status)

## Introdução

O *CTAT HTML Editor* é uma ferramenta baseada na web que suporta a criação de interfaces de “arrastar e soltar”, sem necessidade de codificar diretamente em HTML. O editor permite que os usuários criem rapidamente interfaces de tutor usando os componentes do CTAT.

O editor coloca todos os componentes em locais fixos na interface do tutor. Dependendo da complexidade de sua interface, o *output* do editor pode ser suficiente para suas necessidades. Se você deseja recursos em HTML mais sofisticados, como layouts flexíveis que são redimensionados para diferentes formatos de tela, você pode começar criando um protótipo no editor e alternar para edição manualmente dos arquivos **.html** de saída.

O editor está hospedado no [site do CTAT(http://cdn.ctat.cs.cmu.edu/html-editor/editor.html).

> Importante: Se você nunca usou o *CTAT HTML Editor*, por favor, veja os requisitos e instruções no [Guia de Início Rápido](https://github.com/sisotani/CTAT/wiki/Guia-de-in%C3%ADcio-r%C3%A1pido). Uma conta no Google Drive ou Dropbox é necessária para usar o editor.

## Visão geral das ferramentas do editor

A janela principal contém uma área de fundo em branco no centro (1), uma barra de menu (2), uma barra de ferramentas (3), uma paleta de componentes (4), um painel de propriedades (5) e uma barra de status (6) .

![Ferramentas do CTAT HTML Editor](https://camo.githubusercontent.com/5ab26ad73c7949d18d0a9ba16b5edb4759659d31/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68746d6c2d656469746f722d746f6f6c732d6f766572766965772e706e67)
##### Figura: Ferramentas do *CTAT HTML Editor*.

### Plano de fundo

O *Background* (às vezes chamado de *stage*) é um *container* simples que define a interface do tutor. É aqui que você deve colocar todos os componentes do CTAT ou outros itens que compõem seu tutor.

Você pode alterar a largura e a altura arrastando um lado ou canto do *container*, ou pode definir os valores de **largura** (width) e **altura** (height) no painel *Properties*, na opção **Position / Size** . Tal como acontece com todos os componentes que você adiciona à sua interface no editor, o tutor é sempre exibido usando a largura e a altura especificadas. Você deve considerar o tamanho e a orientação dos dispositivos nos quais espera que seu tutor seja executado ao definir esses valores.

> Dica: Algumas propriedades do **container** são aplicadas aos itens no contidos nele. Por exemplo, se você quiser que todo o texto exibido na interface do seu tutor seja o mesmo, antes de adicionar outros componentes é possível definir para o *background* o tamanho da fonte, a cor e assim por diante. Quando você adiciona outros componentes, eles herdam automaticamente essas configurações, mas você pode substituí-las conforme necessário.

### Menus

A barra de menus inclui as opções típicas que você esperaria encontrar em um editor.

* File
  * **New Package**: Cria um novo conjunto de pastas vazias com a estrutura recomendada para um novo tutor do CTAT. Solicita um nome para fornecer à nova pasta do pacote.
  * **New File**: Abre um novo arquivo de interface em branco. Se outro arquivo já estiver aberto e tiver alterações não salvas, será solicitado salvar ou descartar as alterações.
  * **Open File**: Abre um arquivo de interface existente.
  > Nota: Apenas arquivos com a extensão **.ed.html** podem ser abertos no editor.
  * **Save**: Salva o arquivo de interface atual, substituindo o arquivo existente (se salvo anteriormente).
  * **Save As...**: Salva o arquivo de interface atual usando um novo nome de arquivo.
  * **Download Package**: Faz o download de uma pasta de pacote existente e todo o seu conteúdo como um arquivo **.ZIP**.

* Edit
  * Para as opções **Copy, Paste, Undo, Redo, Delete selection, Enable/Disable Snap to grid, Bring to front, Bring forward, Send backwards**, e **Send to back**, veja os itens da [Barra de ferramentas](https://github.com/sisotani/CTAT/wiki/CTAT-HTML-Editor#barra-de-ferramentas).
  * **Arrange**: Alinha dois ou mais componentes selecionados, ou distribuiu três ou mais componentes selecionados. 
    * **Align left** [alinhar à esquerda]
    * **Align center (horizontal)** [alinhar ao centro (horizontalmente)] 
    * **Align right** [alinhar à direita]
    * **Align top** [alinhar ao topo]
    * **Align center (vertical)** [alinhar ao centro (verticalmente)]
    * **Align bottom** [alinhar à baixo]
    * **Distribute horizontal** [distribuir horizontalmente]
    * **Distribute vertical** [distribuir verticalmente]

* View
  * **Launch interface**: Abre a interface em uma nova janela para conectar às ferramentas de criação.
  * **Show/Hide Tab Order**: Mostra temporariamente o número de tabulação ao lado de todos os componentes no plano.
  * **Groups**: Mostra todos os grupos de componentes criados com a opção **Grouping List**. Se algum desses grupos estiver definido na interface, o nome do grupo será listado em um submenu; passar o mouse sobre o nome listado destaca os componentes desse grupo e, ao clicar, abre o editor de grupos.
  * **Stylesheets**: Mostra todos os arquivos CSS externos que foram inseridos (através da opção do menu **Insert > Stylesheet**, por exemplo). Se algum arquivo CSS tiver sido inserido, o nome será listado em um submenu e, ao clicar, o arquivo **.css** é removido da interface.
  * **Scripts**: Mostra todos os arquivos JavaScript externos que foram inseridos (através da opção do menu **Insert > JS Script**, por exemplo). Se algum arquivo JavaScript tiver sido inserido, o nome do arquivo será listado em um submenu e, ao clicar, o arquivo **.js** é removido da interface.
  * **Custom CSS**: Abre a caixa de diálogo **Edit CSS Rules**. Esta janela permite adicionar ou editar estilos salvos diretamente no arquivo **.html**.

* Insert
  * **Image**: Abre a caixa de diálogo **Choose Image**, permitindo que você insira uma imagem em sua interface. É um componente HTML genérico que não faz parte da tutoria.
  * **Container**: Insere um *container* (isto é, um elemento `<div>`) que pode ser útil para definir o layout ou aparência da interface. É um componente HTML genérico que não faz parte da tutoria.
  * **CTAT Component**: Insere um componente padrão do CTAT em sua interface ao clicar em um dos itens do submenu.
  * **Grouping List**: Abre a caixa de diálogo **New Group**, permitindo que você especifique uma lista de componentes do CTAT para incluir em um grupo. Quaisquer componentes do CTAT que são selecionados antes de abrir o diálogo **New Group** são adicionados automaticamente à lista. (Para maiores informações, leia a página [CTATGroupingComponent](https://github.com/CMUCTAT/CTAT/wiki/CTATGroupingComponent).)
  * **Multiple Choice**: Abre a caixa de diálogo **New Question**, que permite criar um grupo de botões de opção ou um grupo de caixas de seleção (*check boxes*).
  * **Stylesheet**: Insere uma referência a um arquivo externo de folha de estilo CSS.
  * **JS Script**: insere uma referência a um arquivo JavaScript externo.

* Help
   * **CTAT HTML Documentation**: Abre a documentação do CTAT em uma guia separada do navegador.
   * **Report a bug or ask a question**: Abre o fórum de usuários do CTAT nos Grupos do Google.

### Barra de ferramentas

A barra de ferramentas contém ícones nos quais você pode clicar como atalhos para as funcionalidades mais usadas.

![](https://camo.githubusercontent.com/66ce87c07b41ad76224a446e5e7de6a8450c9a36/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f736176652d69636f6e2e706e67) **Save**: Salva a interface. Se a for uma nova interface, solicita um pacote e um nome de arquivo.

![](https://camo.githubusercontent.com/a373230f8dc50b193e678bc4738724b57b54063e/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f756e646f2d69636f6e2e706e67) **Undo**: Desfaz a alteração mais recente na interface.

![]( https://camo.githubusercontent.com/dd847a92b658fc881b3e51842658d11f0618951e/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f7265646f2d69636f6e2e706e67) **Redo**: Refaz a última alteração desfeita pelo **Undo**.

![]( https://camo.githubusercontent.com/ad1d4e64b5d33045d415614df9d3a462134b1dc7/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f64656c6574652d69636f6e2e706e67) **Delete**: Apaga o(s) componente(s) selecionado(s) da interface.

![]( https://camo.githubusercontent.com/886a61cb35fe8414b6aaf86816bb5d280898f91f/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f636f70792d69636f6e2e706e67) **Copy**: Copia o(s) componente(s) selecionado(s) para a área de transferência.

![]( https://camo.githubusercontent.com/32212cc0e58fbb5ead505ed3d0659be22c78ea3a/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f70617374652d69636f6e2e706e67) **Paste**: Cola o(s) último(s) componente(s) copiado(s) da área de transferência para a interface.

![]( https://camo.githubusercontent.com/56d4ec114d0bee2012255f074559107a476bd694/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f66726f6e742d69636f6e2e706e67) **Bring to front**: Se um ou mais componentes estiverem na parte superior do componente selecionado, o componente selecionado será movido para cima dos outros componentes.

![]( https://camo.githubusercontent.com/67e416563d788b86ce3a219a925620a4c6428612/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f666f72776172642d69636f6e2e706e67) **Bring forward**: Se um ou mais componentes estiverem no topo do componente selecionado, o componente selecionado é movido acima do componente imediatamente sobre ele.

![]( https://camo.githubusercontent.com/97af80b9e6d53eaf234dadada88ea193f94689d4/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6261636b776172642d69636f6e2e706e67) **Send backward**: Se um ou mais componentes estiverem abaixo do componente selecionado, o componente selecionado é movido abaixo do componente imediatamente abaixo dele.

![]( https://camo.githubusercontent.com/0bd9643be40e26bffe0cab03f305df4bb198615f/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6261636b2d69636f6e2e706e67) **Send to back**: Se um ou mais componentes estiverem abaixo do componente selecionado, o componente selecionado é movido para baixo dos outros componentes.

![]( https://camo.githubusercontent.com/a55dbb96d98eb0fc86adb4c482aa87f68148f081/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6a732d69636f6e2e706e67) **Import JavaScript file**: Importa um arquivo JavaScript na interface.

![]( https://camo.githubusercontent.com/bf5a1ed41419ce458eed709716fd8e768322a195/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6373732d69636f6e2e706e67) **Import CSS file**: Importa um arquivo CSS (Cascading Style Sheet) na interface.

![]( https://camo.githubusercontent.com/5f81d1fd3273fbd38f8bc6c025e21894734cf225/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f677269642d69636f6e2e706e67) **Enable/Disable snap to grid**: Se ativada, os componentes serão automaticamente movidos para a junção de grade mais próxima quando adicionados ou movidos na interface.

![]( https://camo.githubusercontent.com/87e3251f8f5814ce9ffa1c544d2b090ca62ada97/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6c6173736f2d69636f6e2e706e67) **Lasso tool**: Quando ativada, o ponteiro do mouse muda para permitir que você mantenha pressionado um botão do mouse e arraste para selecionar vários componentes ao mesmo tempo. Quando o botão do mouse é solto, os itens são selecionados e essa ferramenta de laço fica desativada até que o ícone seja selecionado novamente.

![]( https://camo.githubusercontent.com/0fc5b17a7d9b703c269c8bc4f3ecf8d56b73b630/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6c61756e63682d69636f6e2e706e67) **Launch interface**: Abre a interface em uma nova janela para conectar às ferramentas de criação.

![]( https://camo.githubusercontent.com/d70a9e2f5ef6d0a6fe1037c2b8dffc19f89d08f2/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f68656c702d69636f6e2e706e67) **Help**: Abre a documentação do CTAT em uma nova guia ou janela do navegador.

### Paleta *Component*

A paleta de componentes contém uma lista de todos os itens que podem ser adicionados à sua interface no editor. A paleta tem três seções:

1. **CTAT Composite**: São componentes compostos por mais de um componente padrão do CTAT. Por exemplo, o *widget* de dicas é uma unidade composta por um [CTATHintWindow](https://github.com/CMUCTAT/CTAT/wiki/CTATHintWindow),   [CTATHintButton](https://github.com/CMUCTAT/CTAT/wiki/CTATHintButton) e um [CTATDoneButton](https://github.com/CMUCTAT/CTAT/wiki/CTATDoneButton), e é fornecido para facilitar.
2. **CTAT Standard**: São os componentes padrão do CTAT que suportam tutoria.
3. **HTML**: São os componentes HTML genéricos que não oferecem suporte para tutoria. Eles podem ser úteis para definir o layout ou a aparência da interface. Por exemplo, você pode usar um componente *HTML Image* para exibir um logotipo nas interfaces do seu tutor.

Clicar em um componente na paleta faz com que um novo componente seja inserido. Mova o ponteiro do mouse para o plano e clique novamente para soltar o componente. Para dois dos componentes compostos (**Grouping List** e **Multiple Choice**), clicar no nome na paleta abre uma janela de diálogo, permitindo que você defina os parâmetros iniciais necessários para o componente antes que ele seja adicionado.

> Nota: Outros componentes HTML podem ser adicionados à sua interface fora do *CTAT HTML Editor*, por exemplo, alternando o arquivo **interfaceName.html** gerado em um editor de texto. Lembre-se de que, se você modificar sua interface HTML fora do editor, não poderá ver essas alterações, e que as alterações feitas na interface pelo *CTAT HTML Editor* substituirão as alterações feitas em outros editores.

### Painel *Properties*

Este painel permite definir várias propriedades para definir e estilizar seus componentes. As configurações disponíveis dependem do componente atualmente selecionado. Nem todas as configurações são apropriadas para todos os componentes.

As propriedades são agrupadas em seções:

* **Attributes**: Especifica o nome do identificador do componente (o atributo `id`) e, para componentes do CTAT, quaisquer configurações que inicializem o componente e controlem as tutorias.
* **Colors / Background**: Especifica a cor do primeiro plano e do plano de fundo (ou imagem) do componente. Para componentes baseados em texto, o primeiro plano (*foreground*) refere-se à cor do texto.
* **Border**: Especifica a borda do componente.
* **Font**: Especifica a fonte do texto do componente.
* **Margins / Padding**: Especifica as margens e o preenchimento para controlar o espaço ao redor do componente.
* **Position / Size**: Especifica a posição, largura e  altura do componente.

Observe o sinal de menos no canto superior direito de cada seção. Clicar no sinal de menos recolhe essa seção. Se uma seção for recolhida , um sinal de mais será exibido. Clicar no sinal de mais expande a seção.

### Barra de status

A barra de status abaixo da área do plano fornece informações úteis enquanto você trabalha na sua interface. Ele é dividido nas quatro seções a seguir, da esquerda para a direita:

1. Mensagens do sistema, como notificações quando um pacote é criado ou arquivos são carregados.
2. O pacote, a pasta e o nome do arquivo da interface atual, por exemplo, "MyFractionAddition/HTML/fractionAddition".
3. O tipo do componente atualmente sob o ponteiro do mouse, como "CTAT Text Input" ou "Background".
4. As coordenadas `x,y` do ponteiro do mouse no palco, em relação ao plano de fundo.