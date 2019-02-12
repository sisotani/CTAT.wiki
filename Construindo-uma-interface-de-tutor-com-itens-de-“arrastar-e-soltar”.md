# Construindo uma interface de tutor com itens de “arrastar e soltar”

## Índice

1. [Introdução](https://github.com/sisotani/CTAT/wiki/Construindo-uma-interface-de-tutor-com-itens-de-%E2%80%9Carrastar-e-soltar%E2%80%9D#introdu%C3%A7%C3%A3o)
2. [Adicione os componentes de "arrastar e soltar" (*DragNDrop*)](https://github.com/sisotani/CTAT/wiki/Construindo-uma-interface-de-tutor-com-itens-de-%E2%80%9Carrastar-e-soltar%E2%80%9D#adicione-os-componentes-de-arrastar-e-soltar-dragndrop)
3. [Adicione um botão de submissão](https://github.com/sisotani/CTAT/wiki/Construindo-uma-interface-de-tutor-com-itens-de-%E2%80%9Carrastar-e-soltar%E2%80%9D#adicione-um-bot%C3%A3o-de-submiss%C3%A3o)
4. [Crie os itens que serão arrastados](https://github.com/sisotani/CTAT/wiki/Construindo-uma-interface-de-tutor-com-itens-de-%E2%80%9Carrastar-e-soltar%E2%80%9D#crie-os-itens-que-ser%C3%A3o-arrastados)
5. [Conclua e teste a interface](https://github.com/sisotani/CTAT/wiki/Construindo-uma-interface-de-tutor-com-itens-de-%E2%80%9Carrastar-e-soltar%E2%80%9D#conclua-e-teste-a-interface)

### Introdução

Neste tutorial, você aprenderá como criar uma interface de estudante para manipular itens usando o [*CTATDragNDrop*](https://github.com/CMUCTAT/CTAT/wiki/CTATDragNDrop) (componente de "arrastar e soltar"). Um componente deste tipo pode ser *tutored* (tutorado) ou *untutored* (não tutorado). Se o elemento estiver configurado como *tutored*, os itens soltos nele pelo aluno serão avaliados como corretos ou incorretos imediatamente. Isso pode ser interessante se a etapa correta exigir que apenas um item seja movido para o componente de destino. Mas se a etapa correta exigir a movimentação de mais de um item, preferencialmente você usará componentes *untutored* com um botão de submissão, para avaliar se os itens estão juntos.

Para esse tipo de tutor, que requer a movimentação de mais de um item, você criará uma interface que usa componentes de arrastar e soltar definidos como *untutored*, junto a um botão de submissão semelhante ao mostrado abaixo. A parte *tutored* da interface conterá dois componentes de "arrastar e soltar", um botão de submissão e três campos de texto. Esses campos de texto serão os itens arrastáveis. A interface também conterá um widget de dicas e campos de texto para *labels* (rótulos) e instruções ao aluno.

![](https://camo.githubusercontent.com/f783a81213fc4b1fbd0e3512f3903507082d3485/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f646e642d7475746f7269616c2e706e67)
##### Figura: Interface do tutor para classificação de números ímpares, construída com itens de "arrastar e soltar". 

### Adicione os componentes de "arrastar e soltar" (*DragNDrop*)

No editor, em uma nova interface, adicione o primeiro componente *DragNDrop*. Ele será o *container* inicial para os itens. No painel **Properties**:

1. Defina o **ID** (identificador) como"source".
2. Desmarque a opção **Tutored**.
3. Defina o **Group Name** como "group1".

![](https://camo.githubusercontent.com/1ea4249c3a212509a4d10f0c092e71679456a606/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f646e642d617474726962757465732d7475746f7269616c2e706e67)
##### Figura: Atributos para o primeiro componente de "arrastar e soltar".

Adicione um segundo componente de "arrastar e soltar". Este será o *container* de destino para os itens que serão movidos. No painel *Properties*:

1. Defina o **ID** (identificador) como "destination".
2. Desmarque a opção **Tutored**.
3. Defina o **Group Name** como "group1".

> Nota: Os componentes de "arrastar e soltar" **devem** ter o mesmo *Group Name* (nome do grupo), para que os itens sejam arrastados de um para o outro.

### Adicione um botão de submissão

Adicione à interface um botão de submissão abaixo do segundo componente *DragNDrop*. Este botão será associado ao segundo item de "arrastar e soltar", para que a avaliação do conteúdo ocorra somente quando o aluno clicar em enviar. 

No painel *Properties*:

1. Defina o **ID** (identificador) como "submit",
2. Defina o **Label** como “check".
3. Defina o **Target ID** como "destination".

O **Target ID** deve ser definido para o componente de "arrastar e soltar" no qual os itens serão deslocados. Pode haver mais de dois componentes controlados pelo mesmo botão de submissão. Por exemplo, se você adicionar um terceiro componente de "arrastar e soltar" para ser o destino de números pares, o **Target ID** seria definido por uma lista (separada por vírgulas) de *Targets IDs*, por exemplo, "destEven, destOdd".

### Crie os itens que serão arrastados

Adicione três componentes de *Text Field* (campo de texto) à interface. No painel *Properties* de cada um:

1. Defina o **ID** como "item1", "item2", "item3", respectivamente.
2. Desmarque a opção **Tutored**.
   > Nota: Componentes do CTAT contidos em um item *DragNDrop* devem ser **sempre** *untutored*.

Adicione os três campos de texto ao primeiro componente de "arrastar e soltar":

1. Clique duas vezes em cada campo de texto para definir seu texto como "um", "dois" e "três", respectivamente, e dimensione cada um para ajustar o texto.
2. Arraste cada campo de texto para o primeiro componente *DragNDrop* criado.

Os campos de texto agora são itens arrastáveis, contidos no primeiro componente ("source").

### Conclua e teste a interface

Conclua a interface adicionando um widget de dicas e campos de texto a serem usados como a descrição do problema e rótulo, acima do componente *destination*, conforme mostrado na interface de exemplo acima. Agora você pode iniciar sua interface de tutor para se conectar às ferramentas de criação e criar um grafo de comportamento.