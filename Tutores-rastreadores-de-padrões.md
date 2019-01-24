# Tutores rastreadores de padrões

## Índice
1. [Visão geral](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#vis%C3%A3o-geral)
2. [Demonstrar](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#demonstrar)
3. [Generalizar](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#generalizar)
   1. [Correspondência de entrada](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#correspond%C3%AAncia-de-entrada)
   2. [Ações executadas pelo estudante e pelo tutor](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#a%C3%A7%C3%B5es-executadas-pelo-estudante-e-pelo-tutor)
   3. [Ordenação de restrições](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#ordena%C3%A7%C3%A3o-de-restri%C3%A7%C3%B5es)
   4. [Etapas opcionais e mínimo/máximo de transversais](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#etapas-opcionais-e-m%C3%ADnimom%C3%A1ximo-de-transversais)
4. [Anotar](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#anotar)
   1. [Dicas](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#dicas)
   2. [Comentários](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#coment%C3%A1rios)
   3. [Habilidades](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#habilidades)
5. [Testar](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#testar)

## Visão geral

Esta seção irá guiá-lo pelas principais fases de criação de um tutor rastreador de padrões (*example-tracing tutor*) no CTAT. Para um tutorial completo baseado em exemplos, consulte [Criando um tutor rastreador de padrões para adição de frações](https://github.com/sisotani/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es).

Existem quatro fases principais para a criação de um tutor rastreador de padrões:

1. **Demonstrar**: Na interface de estudante, defina o estado inicial e demonstre exemplos de comportamento correto e incorreto para cada problema. Formas alternativas de resolver um problema são registradas como caminhos separados no grafo.

2. **Generalizar**: Defina maneiras para que o grafo do problema possa reconhecer um intervalo mais amplo de comportamento. Os métodos para isso incluem a especificação de restrições de ordenação, para que os alunos possam resolver um problema em ordens diferentes daquelas em que ele foi demonstrado; melhorando a “correspondência”, para generalizar as condições sob as quais uma etapa demonstrada é correspondida; e marcando determinados passos (links) no grafo como opcional.

3. **Anotar**: Defina dicas para ações corretas do aluno, feedback para erros e mensagens de sucesso para ações corretas. Associe componentes de instrução, partes do conhecimento adquirido com etapas no grafo, e visualize uma matriz de componentes de conhecimento por problema.

4. **Testar**: Use o tutor, desempenhando o papel de estudante tentando resolver o problema. Se possível, coloque o tutor em uso com um usuário (ou um número de usuários) para obter o feedback com antecedência e frequência.

> Nota: Ao trabalhar com um tutor rastreador de padrões, defina o *Tutor Type* para **Example-tracing Tutor**.

## Demonstrar

A criação de um único problema é feita demonstrando (executando) ações de solução de problemas. Durante essa fase de criação, você normalmente terá o grafo mostrado no CTAT, juntamente com uma interface de estudante com a qual você irá interagir.

### Para definir um estado inicial do problema (o *start state*):

1. Selecione **File > New > New Graph**.
2. Defina o *Author Mode* para **Set Start State**.
3. Na interface do aluno, insira valores e/ou manipule a interface para representar o estado inicial desse problema.
4. Selecione **Graph > Create Start State**.

Depois de criar um estado inicial, você pode demonstrar as etapas de solução de problemas.

### Para demonstrar as etapas de solução de problemas:

1. Defina o *Author Mode* para **Demonstrate**.
2. Interaja com a interface de estudante. Cada ação será registrada como uma etapa no grafo de comportamento exibido na janela *Graph*.

### Para definir um estado arbitrário como o estado inicial do aluno:

1. Clique com o **Botão direito do mouse** (Windows) ou **CTRL + Clique** (Mac) em um estado no grafo de comportamento que represente o ponto no problema em que o aluno deve começar a trabalhar.
2. Selecione **Start State**. Esse estado, como aparece na interface do aluno, será o *start state* que o aluno visualizará quando iniciar o problema.
   > Dica: Definir um estado diferente do primeiro estado no grafo (para ser o "start state") pode ser usado para fornecer problemas parcialmente desenvolvidos ou para executar etapas não orientadas que modificam a interface de estudante. (Leia   [Interfaces Dinâmicas](https://github.com/CMUCTAT/CTAT/wiki/Dynamic-Interfaces) para saber mais sobre como definir etapas não supervisionadas.

Geralmente, você demonstrará um caminho de solução correto e preferível, e revisará os estados no grafo para adicionar equívocos comuns na forma de ações incorretas e subótimas, bem como caminhos corretos alternativos. Para pular para um estado no grafo, clique no nó do estado desejado.

> Nota: Ao demonstrar as etapas, os links são sempre adicionados ao estado atual (o estado no grafo com o texto em negrito e contorno).

No modo *Demonstrate*, todas as etapas são inicialmente criadas como links de "Correct Action" (ação correta). Para marcar uma ação como incorreta ou abaixo do ideal, clique com o botão direito no rótulo do link e selecione a opção no menu **Change Action Type**.

O último passo de uma demonstração deve ser a etapa de conclusão, isto é, um passo em que o aluno sinaliza a conclusão do problema pressionando o botão *Done*.

Salve seu grafo selecionando a opção **File > Save Graph As**.

## Generalizar

Você pode generalizar um grafo completo para considerar várias estratégias de solução de problemas, bem como uma variedade de entradas e ordem de etapas. Ao generalizar, você está adicionando flexibilidade a uma única estrutura de grafo para permitir uma maior variedade de comportamentos dos alunos.

Generalizar um grafo de comportamento permite:

* Especificar um intervalo ou conjunto de valores de entrada para corresponder em uma determinada etapa;
* Habilitar o tutor para executar algumas etapas;
* Restringir a ordem em que as etapas devem ser executadas pelo aluno.

### Correspondência de entrada

Em um tutor rastreador de padrões, cada ação executada pelo aluno é comparada com conjunto de ações descritas no grafo. Especificamente, o tutor compara a "selection" (nome do componente), "action" (tipo de interação) e o "input" (valor inserido) do aluno com aqueles nos links do grafo. As restrições de ordenação do grafo determinam se essa comparação é feita com todos os links ou um subconjunto específico de links (consulte [Ordenação de Restrições](https://github.com/sisotani/CTAT/wiki/Tutores-rastreadores-de-padr%C3%B5es#ordena%C3%A7%C3%A3o-de-restri%C3%A7%C3%B5es)).

Você normalmente editará a correspondência de entrada do aluno para corresponder a um intervalo mais amplo (ou seja, além da entrada que você demonstrou), mas também pode generalizar a correspondência na seleção e na ação do componente.

#### Para editar a correspondência de entrada do aluno:

* Clique duas vezes no rótulo de um link no grafo.

![Caixa de diálogo Edit Student Input Matching]( https://camo.githubusercontent.com/75cd54c55d95a809c1cd2a5d0d1a4ecc2bf0eb55/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469745f7361692d65786163742d6d617463682e706e67)
##### Figura 1: Caixa de diálogo *Edit Student Input Matching*.

Quando o CTAT compara uma ação do aluno com aquela definida em um link, ele pode fazê-lo com precisão (uma correspondência exata) ou por outro método (por exemplo, uma expressão regular, um intervalo, caracteres-curinga ou outro valor). O tipo de comparação é especificado em cada link no grafo. Por padrão, o tipo de comparação é uma correspondência exata. Outros tipos de correspondência de entrada podem ser especificados para um link.

#### *Exact Match* (combinação exata) 

O tipo de correspondência padrão. Requer que a seleção, a ação e a entrada do aluno correspondam exatamente ao especificado no link.

#### *Any Match* (qualquer combinação)

Qualquer valor de entrada para a seleção e ação especificadas é considerado uma correspondência.

#### *Range Match* (intervalo de combinação)

Um valor dentro do intervalo numérico especificado é considerado uma correspondência. Inclui os valores mínimo e máximo (por exemplo, o intervalo 0-100 corresponderia às entradas 0, 2, 10, 12 ou 100).

#### *Wildcard Match* (combinação através de um caracteres-curinga)

Um valor que corresponda a um caractere-curinga padrão será considerado uma combinação válida. Um *wildcard* indica qualquer número de caracteres. Caracteres especiais, como `{`, `\` ou `&` devem ser evitados; para estes, use uma correspondência de expressão regular. Uma expressão de caracteres-curinga pode ser usada para seleção, ação e/ou entrada.
* Exemplo 1: "* _text" corresponderia a "_text", " this_text " ou "123abc_text".
* Exemplo 2: "abc*xyz" corresponderia a "abcxyz" ou "abc123xyz".

#### *Regular Expression Match* (combinação através de uma expressão regular)

Um valor que corresponda a uma expressão regular será considerado uma combinação válida. Use o mecanismo de expressões regulares do Java. Uma expressão regular pode ser usada para seleção, ação e/ou entrada. A correspondência através de uma expressão regular é o tipo mais poderoso de combinação no CTAT.

Abaixo estão seis exemplos que ilustram algumas das convenções de expressões regulares. Para uma referência completa e tutorial, consulte o [Tutorial de expressões regulares em Java, da Oracle](http://docs.oracle.com/javase/tutorial/essential/regex/).

* *Exemplo 1*: A expressão regular `^cat$` corresponderia a "cat", mas não "a cat", "cat one" ou "Cat"; o caractere `^` especifica o início de uma linha e `$` especifica o final de uma linha.
* *Exemplo 2*: A expressão regular `animal.` iria coincidir com "animals" ou "animale", mas não "animal" ou "animales"; o caractere `.` representa qualquer caractere único.
* *Exemplo 3*: A expressão regular `[THK]im` combinaria com "Tim", "Him" ou "Kim", mas não com "Jim"; qualquer caractere único do conjunto entre os colchetes pode ser usado.
* *Exemplo 4*: A expressão regular `a{3}` corresponderia "aaa" ou "aaaaaa" (*a{3}* duas vezes), mas não "aa"; o número entre as chaves especifica o número de vezes que o caractere precedente deve ocorrer para corresponder.
* *Exemplo 5*: A expressão regular `.*hello` corresponderia a "hi hello", "xhello", ou "hello"; o caractere `*` representa zero ou mais ocorrências de caractere precedente e `.` representa qualquer caractere.
* *Exemplo 6*: A expressão regular `\d\w\W` corresponderia a "0z!" ou "09@", mas não a "b1+" ou "4!!" ; `\d` representa um dígito (0-9), `\w` representa um caractere de palavra (a-zA-Z_0-9) e `\W` representa um caractere que não forma palavras.

#### *Formula Match* (fórmula para combinações)

É uma expressão que pode calcular um valor (ou conjunto de valores), usada para testar a entrada do aluno. Leia [Generalizando um tutor de tutor rastreador de padrões com fórmulas](https://github.com/CMUCTAT/CTAT/wiki/Using-Formulas).

### Ações executadas pelo estudante e pelo tutor

A maioria das etapas em um grafo de comportamento correspondem às ações que o aluno deve executar ao utilizar o tutor. Em certos casos, você pode querer que o próprio tutor realize ações na interface; essas serão as etapas executadas pelo tutor (também referidas como "tutor-performed actions" ou TPAs).

Existem dois tipos de etapas executadas pelo tutor: *evaluated* (avaliada) e *unevaluated* (não avaliada).

* Utilize as etapas "evaluated" quando quiser que o tutor insira dados como se fosse o aluno. Por exemplo, dado um tutor de adição de fração que requer a conversão de duas frações para usar o mínimo denominador comum, se o aluno inserir o denominador correto para a primeira conversão, o tutor poderá inserir o denominador correto para a segunda conversão.
* Utilize as etapas "unevaluated" quando quiser que o tutor execute ações na interface de estudante. Por exemplo, talvez você queira ocultar inicialmente um grupo de componentes da interface e mostrá-los somente quando o aluno atingir um determinado ponto do problema.

No diálogo **Edit Student Input Matching**, defina o "Actor" para **Tutor** (para os TPAs avaliados) ou **Tutor (unevaluated)** (para TPAs não avaliados).

![Configurando o Actor para etapas executadas pelo tutor.](https://camo.githubusercontent.com/e5d3b5a2f969819562b8459785b7d546135c8e3a/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469745f7470612d6163746f72732e706e67)
##### Figura 2: Configurando o *Actor* para etapas executadas pelo tutor.

As etapas executadas pelo tutor são abordadas com mais detalhes em [Interfaces Dinâmicas](https://github.com/CMUCTAT/CTAT/wiki/Dynamic-Interfaces).

### Ordenação de restrições

Em uma atividade de tutor, você pode especificar quais etapas de solução de problemas surgem antes de outras etapas. Em que ordem (se houver) as etapas corretas devem ser concluídas pelo aluno?

Você pode especificar restrições de ordenação no CTAT agrupando as etapas e especificando se cada grupo de etapas pode ser concluído em qualquer ordem ou ordem sequencial. Além disso, você pode aninhar grupos de etapas. Usando essas ferramentas básicas, você pode construir restrições complexas de ordem de etapas em seu tutor.

O exemplo mais básico de uma restrição de ordenação é quando todas as etapas de um problema ou atividade formam um único grupo de etapas e esse grupo é *ordered* (ordenado) ou *unordered* (não ordenado). Quando você cria um novo grafo de comportamento, todas as etapas são consideradas parte desse grupo por padrão.

A janela *Group Editor* (mostrada abaixo à esquerda) é usada para criar grupos e especificar restrições de ordenação.

![A janela Group Editor.](https://camo.githubusercontent.com/9a5e1376fb5445ad7297251c9c4d4141ed32e7ef/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f637461742d67726f75702d656469746f722e706e67)
##### Figura 3: A janela *Group Editor*.

#### Para criar um grupo de etapas (links):

1. Selecione links do grafo de comportamento segurando CTRL ou SHIFT e clicando em cada um dos links (as setas). (Como alternativa, você pode clicar e arrastar para desenhar uma caixa delimitadora em torno dos links desejados.)
2. No *Group Editor*, clique em **Create Group**. Digite um nome para o seu grupo.

#### Para adicionar ou remover links de um grupo:

1. No *Group Editor*, selecione o grupo para modificar.
2. Selecione links no grafo de comportamento para adicionar ou remover.
3. No *Group Editor*, clique em **Add/Remove Links**.

No editor de grupos você também pode renomear um grupo, excluir um grupo ou escolher se ele deve ser visualizado no grafo de comportamento (*Displayed On Graph*).

> Nota: A exclusão de um grupo coloca seus links no grupo acima dele; ele não exclui etapas do grafo de comportamento.

#### Ordenado ou Desordenado

Um grupo de etapas pode ser ordenado ou não.

**Ordered (ordenado)**: O aluno deve executar toda a série de etapas na ordem em que aparecem no grafo, desde o nó do estado inicial até a etapa final, para que o comportamento de solução de problemas seja considerado correto.
**Unordered (não ordenado)**: o aluno pode executar as etapas em qualquer ordem para que o comportamento seja considerado correto.

Grupos ordenados e não ordenados são visualizados no grafo de comportamento atual como retângulos e ovais, respectivamente.

![Visualização do grafo de comportamento das restrições de ordenação em grupos de etapas.](https://camo.githubusercontent.com/de32d9065e57d076b48ee8610e511431d542d72a/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f67726f7570732d626f7865732e706e67)
##### Figura 4: Visualização do grafo de comportamento das restrições de ordenação em grupos de etapas.

Um grupo de etapas é "reenterable” (reentrável) ou "not reenterable” (não reentrável). "Reenterable" significa que, uma vez que o aluno comece a trabalhar em uma etapa do grupo, o aluno pode "sair" desse grupo de etapas para trabalhar em outras pessoas, retornando a ele (reinserindo-o) mais tarde. Se um grupo for "not reenterable”, o aluno   deve completar esse grupo de etapas depois que ela iniciar.

Outra maneira de pensar sobre "not reenterable” é a frase "você começa, você terminar": se você começar a trabalhar sobre este grupo de passos, você tem que terminar trabalhando em todos, se eles antes que você possa seguir em frente.

Experimente as restrições de ordenação em seu tutor, modificando as configurações *ordered/unordered* e *reenterable* para cada grupo.

Tente combinar restrições de pedidos com [etapas opcionais]( https://github.com/CMUCTAT/CTAT/wiki/Example-tracing-Tutors#optional-steps-and-minimum-maximum-traversals), [fórmulas](https://github.com/CMUCTAT/CTAT/wiki/Using-Formulas), e/ou outros tipos de [correspondência de entrada do aluno](https://github.com/CMUCTAT/CTAT/wiki/Example-tracing-Tutors#input-matching).

### Etapas opcionais e mínimo/máximo de transversais

Você pode definir um número mínimo e / ou máximo de vezes que uma etapa deve ser executada por um aluno. O CTAT refere-se a esses eventos como "travessias" - isto é, uma partida bem sucedida, pelo tutor, na ação de um aluno.
Por padrão, os percursos mínimos e máximos para uma etapa são definidos como "1": o aluno deve executar a etapa uma vez, mas não mais de uma vez. Você pode usar esse recurso para designar uma etapa como opcional, definindo suas travessias mínimas necessárias para "0".

Os percursos mínimos e máximos podem ser definidos em qualquer etapa de ação correta ou sub-ótima em um tutor rastreador de padrões.

#### Para definir percursos mínimos e máximos:

1. Clique no rótulo de ação de um link em um grafo de comportamento e selecione **Set min/max traversals**.
2. Modifique os valores e pressione Ok.
Teste seu tutor para ver se a mudança tem o efeito desejado no comportamento do seu tutor.

## Anotar

Grafos de comportamento podem ser anotados com dicas, feedback e habilidades.

### Dicas

Quando um aluno solicita uma dica, a primeira dica (de nível superior) do link relevante é exibida. Um link pode ter vários níveis de dicas, onde cada solicitação de sugestão sucessiva do aluno exibe o próximo nível de sugestão.

> Dica: A última sugestão é comumente de baixo para fora, uma sugestão que informa o estudante da resposta correta para que eles possam continuar. Essa abordagem, no entanto, pode facilitar o "jogo" dos alunos do sistema de tutoria, clicando na dica final de cada etapa do problema.

> Nota: Apenas os links de ação corretos podem ter dicas associadas a eles. Se você alternar o tipo de ação de um link de ação correto para um dos outros tipos, você será solicitado a escolher o que fazer com as dicas existentes - você pode convertê-las em mensagens com erros (bug) ou removê-las do link.

#### Para definir dicas para um link de ação correta:

1. Clique em um link de ação correta na janela *Graph*.
2. Selecione **Edit Hint and Success Messages**.
3. Insira as dicas nas áreas de texto da mensagem de dicas. Como alternativa, você pode copiar dicas de outro link ou regra selecionando o link ou o nome da regra nas caixas suspensas na parte inferior da tela da caixa de diálogo **Edit Hint and Success Messages**.
4. (Opcional) Clique **Add Hint Level** para definir mais de três níveis de sugestões.
5. Clique em *Done*.

![](https://camo.githubusercontent.com/2045df7362d738194d60368ea48130ea30b34c51/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469745f68696e745f616e645f737563636573735f6d657373616765732e706e67)
##### Figura: Diálogo *Edit Hint and Success Messages*.

### Comentários

O feedback para uma ação do aluno pode ser especificado em todos os tipos de links. É dado depois que uma ação do aluno é 
avaliada pelo tutor.

Para links de ação corretos, o feedback é uma mensagem de sucesso. Para uma ação incorreta ou sub-ótima, o feedback é uma mensagem de erro ("buggy").

#### Para definir uma mensagem de sucesso:

1. Clique em um link de ação correta na janela *Graph*.
2. Selecione **Edit Hint and Success Messages**.
3. Clique em **More Options**.
4. Digite uma mensagem de sucesso na área de texto **Please Edit Success Message**.
5. (Opcional) Escolha se a mensagem de sucesso deve ou não ser copiada para links com **a)** a mesma seleção/ação/ entrada, e/ou **b)** a mesma regra de produção.
6. Clique em *Done*.

#### Para definir uma mensagem de “buggy” (erro):

1. Clique em um link de ação incorreto ou sub-ótimo na janela *Graph*.
2. Selecione **Edit Bug Message**.
3. Digite uma mensagem de erro (bugs) na área de texto da caixa de diálogo. Como alternativa, você pode copiar a mensagem com bugs de outro link no grafo, selecionando a descrição do link na caixa suspensa.
4. (Opcional) Escolha se deseja ou não copiar a mensagem com bugs para todos os links com a mesma seleção/ação/entrada.
5. Clique em OK.

![]( https://camo.githubusercontent.com/c7ae034853df17e34cd120fb7c39f5909048c905/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469745f62756767795f6d6573736167652e706e67)

### Habilidades

Cada link em um grafo de comportamento pode ter qualquer número de rótulos de *skills* (habilidades) associadas a ele. Um rótulo de habilidade é uma tag usada para descrever um conhecimento adquirido associado a uma etapa (link) no grafo. 

Quando aplicados consistentemente a etapas de um problema, os rótulos de habilidades facilitam muitos tipos de análise sobre os dados gerados pelo uso do tutor pelos alunos. Tal análise baseada em componentes do conhecimento pode ser realizada usando o **PSLC DataShop**, uma aplicação web que facilita o aprendizado de pesquisas científicas através de relatórios e consultas avançadas. Usando o DataShop você pode facilmente produzir curvas de aprendizado e outros relatórios a partir de dados de log codificados com rótulos de componentes de conhecimento.

Para coletar esses dados para análise posterior, o registro deve ser ativado para o tutor. Leia [Log e Implantação](https://github.com/CMUCTAT/CTAT/wiki/Logging-Documentation) para obter instruções sobre como configurar e ativar o registro, incluindo o registro no PSSDataShop .

> Nota: Se os rótulos do componente de conhecimento não estiverem visíveis no grafo, clique em **Graph > Show Skill Labels**.

#### Para associar um componente de conhecimento (habilidade) a uma etapa:

1. Clique uma vez na habilidade padrão ("unnamed") ou em outra habilidade existente que você gostaria de alterar.
2. Selecione **Edit Skill Name**.
3. No diálogo **Edit Skill Name** (figura abaixo), insira um novo nome de habilidade na caixa suspensa ou selecione um nome de habilidade existente no menu suspenso.
4. (Opcional) Digite um novo nome de conjunto de habilidades ou selecione um existente no menu suspenso.
5. Clique OK.

![Diálogo Edit Skill Name]( https://camo.githubusercontent.com/87ba48e16055d069427da987971145d702e9adfc/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469745f736b696c6c5f6e616d655f6775692e706e67)
##### Figura: Diálogo *Edit Skill Name*

#### Para desassociar um componente de conhecimento de uma etapa:

1. Clique uma vez no componente de conhecimento que você deseja desassociar da etapa.
2. Selecione **Delete Skill Name from Link**. Você será perguntado se deseja ou não excluir o nome da habilidade.
3. Clique em *Yes* para remover o nome da habilidade do link; Para deixar a associação de habilidades como está, clique em *No*.

Com os rótulos dos componentes de conhecimento aplicados, você pode visualizar uma matriz de uso do componente de conhecimento por problema.

#### Para visualizar uma matriz de componente de conhecimento:

1. Selecione **Windows > Skill Matrix**.
2. Selecione um diretório contendo problemas para digitalizar.
3. Clique **Open** para exibir a matriz de habilidades para os problemas que você selecionou.

A *Skill Matrix* (matriz de habilidades, foto abaixo) mostra nomes de problemas verticalmente ao longo do lado esquerdo da tabela e nomes de habilidades horizontalmente na parte superior. Como os nomes das habilidades geralmente são longos, identificadores abreviados são usados (S1, S2 ...) para representar habilidades; estes são definidos abaixo da tabela. Os números na tabela são contagens do número de vezes que cada habilidade aparece em cada problema.

![Skill Matrix](https://camo.githubusercontent.com/e0d08a199e6a75262ac60d4b50f16b871c95e8bb/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f736b696c6c5f6d61747269782e706e67)
##### Figura: Skill Matrix (Matriz de Componentes de Conhecimento)

## Testar

A qualquer momento durante a criação do tutor, você pode testar o comportamento do seu tutor rastreador de padrões. Para fazer isso, verifique se **Tutor Type** está definido como *Example-tracing Tutor* e o **Author Mode** é Test Tutor (veja a figura abaixo).

![Tutor Type e Author Mode para testar um tutor rastreador de padrões](https://camo.githubusercontent.com/1dc8639bc9331841bf7733c90d7a88ee25e34aab/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f65742d74742e706e67)
##### Figura: *Tutor Type* e *Author Mode* para testar um tutor rastreador de padrões

Neste modo, você pode usar o tutor, desempenhando o papel de um aluno tentando resolver um problema. Comentários, sugestões e outras mensagens serão ativadas.

Para pular para um estado do problema - parcialmente resolvido, por exemplo - clique em um nó no grafo de comportamento. A interface do aluno será atualizada para refletir esse estado. Você pode então continuar testando o tutor daquele estado.

Para redefinir o problema, clique no estado inicial do grafo de comportamento (o primeiro nó no grafo).

Mudar o feedback do tutor e as mensagens de dicas pode ser feito no modo **Test Tutor**. Para demonstrar um novo comportamento para o problema, você precisará alternar para o modo **Demonstrate**.