# Criando uma lista de agrupamento

## Índice

1. [Introdução](https://github.com/sisotani/CTAT/wiki/Criando-uma-lista-de-agrupamento#introdu%C3%A7%C3%A3o)
2. [Defina uma lista de agrupamento](https://github.com/sisotani/CTAT/wiki/Criando-uma-lista-de-agrupamento#defina-uma-lista-de-agrupamento)
3. [Edite uma lista de agrupamento](https://github.com/sisotani/CTAT/wiki/Criando-uma-lista-de-agrupamento#edite-uma-lista-de-agrupamento)

## Introdução

Os componentes da interface podem ser agrupados para que funcionem como uma unidade. Isso é especialmente útil quando você deseja ocultar ou mostrar alguns componentes da interface com base nas ações realizadas pelos alunos em seu tutor. Você pode criar um grupo de componentes de duas maneiras: colocando componentes em um *container* de agrupamento ou criando uma lista de componentes a serem agrupados. Usar o componente [*Group Container*](https://github.com/CMUCTAT/CTAT/wiki/CTATGroupingComponent) para criar um grupo físico faz sentido quando os componentes estão próximos um do outro. Quando eles não estão próximos um do outro (ou quando você preferir não usar um *container*), é possível usar a caixa de diálogo *Grouping List* para definir um grupo lógico.

## Defina uma lista de agrupamento

Para adicionar componentes a uma **Grouping List**:

1. Selecione todos os componentes que você deseja adicionar ao grupo.
2. Depois, na paleta *Components*, clique em **Grouping List**. Isso abrirá uma caixa de diálogo listando todos os componentes que foram selecionados.
3. Digite um nome para o grupo no campo **Group ID** (por exemplo, "group2").
4. Clique no botão **Save Group**.

![]( https://camo.githubusercontent.com/d23c0bf52e8e02b9a34ff01847bf205b6188383d/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f67726f75702d6c6973742d6469616c6f672e706e67)
##### Figura: Caixa de diálogo na criação de uma *Grouping List*.

## Edite uma lista de agrupamento

Uma *grouping list* não possui representação visual na interface do seu tutor, mas você pode visualizar e modificar seus grupos a partir do menu **View**.

Para visualizar, editar ou excluir um grupo:

1. No menu **View**, clique na opção **Groups**. Os nomes dos grupos definidos serão exibidos em um submenu.
2. No submenu, mova o mouse sobre o nome do grupo que você deseja visualizar (por exemplo, "group2"). O fundo dos componentes da interface contidos no grupo ficarão verde, como mostrado abaixo na figura.
3. No submenu, clique no nome do grupo para abrir a caixa de diálogo **Edit Group**.

![]( https://camo.githubusercontent.com/05ada3e0acd64683d9a624f18a7c24806b08ecfc/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f67726f75702d6c6973742d766965772e706e67)
##### Figura: Visualizar ou editar uma *Grouping List*.

Na caixa de diálogo **Edit Group** você pode excluir ou adicionar componentes ao grupo, assim como excluí-lo por inteiro.

> Nota: Excluir um componente do grupo ou excluir uma *Grouping List* não apaga nenhum dos componentes da interface.