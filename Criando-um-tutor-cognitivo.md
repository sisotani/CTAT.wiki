# Criando um tutor cognitivo para adição de frações

## Índice

1. [As ferramentas Jess do CTAT](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#as-ferramentas-jess-do-ctat)
2. [Examinando a Memória de Trabalho](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#examinando-a-mem%C3%B3ria-de-trabalho)
3. [Examinando templates, fatos e regra de produção no Eclipse](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#examinando-templates-fatos-e-regras-de-produ%C3%A7%C3%A3o-no-eclipse)
   1. [Tipos de memória de trabalho (templates)](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#tipos-de-mem%C3%B3ria-de-trabalho-templates)
   2. [Declaração de fatos e atribuições de slots](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#declara%C3%A7%C3%B5es-de-fatos-e-atribui%C3%A7%C3%B5es-de-slots)
   3. [Regras de produção](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#regras-de-produ%C3%A7%C3%A3o)
4. [A árvore do conflito](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#a-%C3%A1rvore-do-conflito)
5. [Crie um novo problema](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#crie-um-novo-problema)
6. [Escrevendo uma regra de produção para uma nova estratégia](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#escrevendo-uma-regra-de-produ%C3%A7%C3%A3o-para-uma-nova-estrat%C3%A9gia)
   1. [Escreva a regra](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#escreva-a-regra)
   2. [Pseudocódigo / versão em inglês](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#pseudoc%C3%B3digo--vers%C3%A3o-em-ingl%C3%AAs)
   3. [Versão do código em Jess](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#vers%C3%A3o-do-c%C3%B3digo-em-jess)
7. [Avaliar e testar a regra](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#avaliar-e-testar-a-regra)
8. [Janela *Why not*](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#janela-why-not)
9. [Conclusão](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-cognitivo#conclus%C3%A3o)

Neste tutorial, você aprenderá a criar e modificar regras de produção para um tutor de adição de frações. Você usará as ferramentas Jess do CTAT juntamente com os materiais de adição de frações fornecidos no software para analisar e modificar seu modelo cognitivo.

> Nota: Os tutores em Jess dependem de um modelo rastreador baseado em Java. Ele está incluído no ambiente do Authoring Tools e no Serviço de Tutoria Java. Um modelo rastreador baseado em JavaScript ainda não está disponível.

### Pré-requisitos:

- CTAT 4.2+
- O exemplo de adição de frações que contém arquivos de interface, BRD e Jess.
  - Copie o exemplo em Jess do tutor FractionAddition para a sua pasta **CTAT Workspace**:
    - Se você tem o CTAT 4.3 ou posterior, copie a pasta **HTML FractionAddition** do diretório de sua instalação `Cognitive Tutor Authoring Tools\Projects\` para `CTAT\FractionAddition`, ou
    - Baixe o exemplo: [FractionAddition.zip](http://ctat.pact.cs.cmu.edu/downloads/examples/FractionAddition.zip) e descompacte o arquivo em seu **CTAT Workspace**.
  > Nota: Se você criou sua própria interface de adição de frações seguindo as etapas do tutorial [Construindo uma interface de estudante em HTML para adição de frações](https://github.com/ravilapieri/CTAT/wiki/Construindo-uma-interface-de-estudante-em-HTML), você pode usá-la ao invés da incluída no exemplo.
- (Opcional) Eclipse com plug-in para edição em Jess para edição de regras de produção. O Eclipse deve ser configurado de acordo com o [instruções de configuração](https://github.com/CMUCTAT/CTAT/wiki/Configuring-Eclipse-for-production-rule-editing).

## As ferramentas Jess do CTAT

O CTAT fornece um conjunto de ferramentas Jess para compor um modelo cognitivo e tutor. Nesta parte do tutorial, examinaremos um modelo completo para adição de frações usando as seguintes ferramentas:

- Working Memory Editor (editor de memória de trabalho)
- Conflict Tree (árvore do conflito)
- Janela *Why Not?*
- Eclipse

### Vamos começar inicializando essas ferramentas, bem como o Eclipse:

1. Inicie o **CTAT for HTML and Flash**.
2. Defina o tipo de tutor para **Cognitive Tutor (Jess)**. As janelas de ferramentas para Jess serão abertas. (Se as janelas de ferramentas para Jess não estiverem visíveis, selecione **Window > Restore Default View**)

![Figura 1. As ferramentas Jess do CTAT.]( https://camo.githubusercontent.com/05e137388a71870dc0eda3b9f5b76bde1ad5613d/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f637461742d6a6573732d77696e646f77732e706e67)
###### Figura 1. As ferramentas Jess do CTAT.

3. Abra a interface do estudante clicando em **File > Launch HTML Interface...**  e selecione o arquivo *FractionAddition.html* no diretório HTML do seu pacote.
4. Abra o grafo de comportamento "1-3plus2-3.brd" da pasta FinalBRDs do seu pacote clicando em **File > Open Graph**.
5. Verifique a pasta **Cognitive Model Folder** na janela *WME Editor*. O caminho completo da pasta atual é exibido ao passar o mouse sobre o texto "Cognitive Model Folder" na parte superior da janela.

   > Nota: Por padrão, a pasta *Cognitive Model* é definida para você sempre que um grafo de comportamento é aberto (o CTAT procura uma pasta "CognitiveModel" no seu pacote). Ela contém o arquivo de regras de produção (productionRules.pr), modelos de memória de trabalho (wmeTypes.clp) e o arquivo de memória de trabalho para o grafo de comportamento que você está usando (1-3plus2-3.wme).

6. Inicialize o Eclipse se você já configurou o plug-in para edição em Jess.

## Examinando a memória de trabalho

A janela **Working Memory Editor** é uma das ferramentas para Jess disponíveis no CTAT. Pode ser usada para inspecionar e modificar o conteúdo da memória de trabalho de um modelo cognitivo ou uma coleção de fatos.

Quando você abre o grafo "1-3plus2-3.brd" no modo Jess, os arquivos do modelo cognitivo são carregados e a memória de trabalho é preenchida para esse problema. Serão exibidas algumas mensagens informando que os arquivos Jess foram carregados com sucesso:

```
*****Engine Cleared*****
Reading wmeTypes.clp (C:\Users\user1\CTAT\FractionAddition\CognitiveModel\wmeTypes.clp)
Reading productionRules.pr (C:\Users\user1\CTAT\FractionAddition\CognitiveModel\productionRules.pr)
Reading 1-3plus2-3.wme (C:\Users\user1\CTAT\FractionAddition\CognitiveModel\1-3plus2-3.wme)
```

> Note que o arquivo "1-3plus2-3.wme" foi carregado com sucesso pois possuiu o mesmo nome do grafo de comportamento em execução.

A janela **Working Memory Editor** mostra os "fatos" ou o conteúdo da memória de trabalho para o problema atual. Você perceberá que alguns desses fatos espelham o conjunto de componentes na interface do estudante. Por que a memória de trabalho espelharia a interface? A estrutura de um problema frequentemente segue a interface (embora nem sempre). Este conceito deve se tornar mais claro à medida que você avança no tutorial.

Na memória de trabalho há sempre um fato principal chamado `problem` (problema), e todos os outros estão conectados a ele. Por exemplo, o fato `problem` tem um slot chamado `given-fractions` (frações dadas) que contém fatos correspondentes aos componentes *CTATTextInput* na interface. Os componentes *CTATTextInput* são representados na memória de trabalho pelo template e fatos do `textField`.

![Figura 2. Working Memory Editor mostrando template e fatos de frações.]( https://camo.githubusercontent.com/024efe6d99ecac12da4baa33be55457d9cab6a16/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f776f726b696e672d6d656d6f72792d656469746f722d6672616374696f6e2e706e67)
###### Figura 2. *Working Memory Editor* mostrando template e fatos de frações.

Porém, componentes *CTATTextInput* sozinhos não são úteis em um modelo cognitivo. O mais importante é o conceito *fração*, ou seja, uma coleção de fatos `textField` em uma unidade que representa uma fração. Para criá-las, estendemos a memória de trabalho para incluir um tipo de template para frações. Você pode visualizar o problema atual expandindo o template e clicando nos vários fatos de fração no painel superior (consulte a **Figura 2**). Esses fatos contêm referências aos componentes na interface. Para encontrar um valor específico, precisamos seguir essas referências para o componente *CTATTextInput*.

Por exemplo, como o estado inicial para o problema 1/3 + 2/3 tem 1, 3, 2 e 3 inseridos nos componentes *CTATTextInput* da interface, você pode visualizar esses valores no *Working Memory Editor* clicando no template do *textField*, e nos fatos dentro dele (por exemplo, firstNumGiven, firstDenGiven). Esses fatos são referenciados a partir de vários fatos fracionários. Dentro do *fraction template*, clique em given-fraction1; este slot de numerador tem um valor de "<Fact-4>", que o correlaciona com o componente de interface firstNumGiven (que por sua vez contém o valor de "1").

> Dica: Um clique com o botão direito do mouse (Windows) ou CTRL + clique (Mac) sobre um fato no *slot value* leva você até o fato no Working Memory Editor. Pressionando CTRL- [ você volta ao fato anterior.

Você pode fazer bastante com o **Working Memory Editor** além de apenas visualizar os fatos. Você pode editar o estado inicial e salvá-lo a partir do WME (útil quando o estado inicial que as ferramentas geram para você não é suficiente).

## Examinando templates, fatos e regras de produção no Eclipse

O *Working Memory Editor* visualiza a memória de trabalho e torna os fatos que ela contém facilmente acessíveis. Mas onde está armazenado este conjunto inicial de dados? E se quisermos fazer uma revisão maior e mais poderosa da memória de trabalho ou dos tipos de fatos?

> Nota: Se você não estiver usando o editor para Jess no Eclipse, poderá usar um editor de texto simples. A edição de arquivos Jess no Eclipse é recomendada, mas não obrigatória.

### Tipos de memória de trabalho (templates)

Os tipos (ou templates) para fatos são armazenados no arquivo **wmeTypes.clp**, que pode ser gerado no CTAT durante a criação de um problema. Podemos abrir o arquivo no Eclipse para ver seu conteúdo. Esse arquivo foi modificado para incluir novos templates para adição de frações, como `add-fractions-goal`, `convert-fraction-goal` e `fraction`. O tipo `problem` também foi alterado e passou a consistir em `given-fractions`, `converted-fractions` e `answer-fractions`. Referimos a este processo como *augmenting working memory* (ampliação da memória de trabalho).

No Eclipse, todas as instruções de template ficam recolhidas por padrão. Você pode expadi-las clicando no ícone "+" ao lado do início de cada instrução de template.

### Declarações de fatos e atribuições de slots

O conjunto inicial de variáveis e fatos usados na memória de trabalho é definido em um arquivo chamado *{problem-name}.wme*. Este arquivo deve ter o mesmo nome do arquivo BRD que o acompanha.

Abra o arquivo no IDE Eclipse para ver seu conteúdo. Embora a abrangência na sintaxe da linguagem Jess esteja além do escopo deste tutorial, você deve observar as declarações de fatos para os vários tipos de fração e as atribuições de slots para cada uma delas.

> Nota: Se você não estiver usando o editor para Jess no Eclipse, poderá usar um editor de texto simples. A edição de arquivos Jess no Eclipse é recomendada, mas não obrigatória.

Assim como o wmeTypes.clp, o arquivo .wme pode ser gerado pelo CTAT para auxiliar na modelagem cognitiva. Veremos mais adiante que também é útil modificar a lista de fatos que aparecerão na memória de trabalho.

### Regras de produção

Agora que exploramos os dois principais arquivos Jess que sustentam a memória de trabalho, podemos nos aprofundar no cerne do modelo cognitivo: o arquivo de regras de produção.

Arquivos de regras de produção nos tutores do CTAT têm o nome *productionRules.pr* e residem no mesmo diretório que o restante dos arquivos de modelo cognitivo. Você pode abrir um arquivo de regras de produção selecionando-o no IDE Eclipse.

> Dica: Se o arquivo não abrir, tente atualizar o programa. Selecione o projeto no Eclipse que contém os arquivos do CTAT e pressione F5 no teclado.

As regras de produção para adição de frações são prefaciadas pelo nome e por uma versão em inglês da regra em Jess. Esta versão é um pseudocódigo, ou uma descrição algorítmica do que a regra faz. Ela possui duas partes: **IF** (se) e **THEN** (então). **IF** corresponde ao lado esquerdo (LHS) da regra; **THEN** corresponde ao lado direito (RHS). Boas versões de regras ajudam não apenas durante a criação e depuração, mas também quando alguém que não está familiarizado e tenta entendê-la. 

Revisitaremos o arquivo de regras de produção depois de experimentar o tutor de adição de frações.

## A árvore do conflito

Quando o aluno executa uma etapa na interface, o algoritmo de rastreamento de padrão procura uma sequência de ativações de regras que produza a mesma ação que o aluno. Esta pesquisa é representada visualmente na **Conflict Tree** (árvore de conflito).

A árvore do conflito pode ser melhor entendida por demonstração. Então, vamos inserir um valor na interface e examinar a janela *Conflict Tree*:

1. Com o problema 1/3 + 2/3 aberto, defina o CTAT para o modo **Test Tutor**. Certifique-se também de que tutor está definido como **Cognitive Tutor (Jess)**.

2. Na parte inferior da interface, insira o valor "3" como o numerador da fração de resposta.

![Figura 3. *Conflict Tree* após inserir o numerador da fração de resposta.]( https://camo.githubusercontent.com/b757ec0a69be98cae9770c4b92bf8c3a42c8619f/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6a6573732d636f6e666c6963742d747265652e706e67)
###### Figura 3. *Conflict Tree* após inserir o numerador da fração de resposta.

O número 3 deve ficar verde, pois 3 é um numerador válido para a fração de resposta. Na janela *Conflict Tree*, um número de linhas deve aparecer como mostrado na Figura 3.

Podemos ver que a regra de mesmos denominadores disparou a sequência, já que é o primeiro item na cadeia principal. Mas por que essa regra? Quais foram seus efeitos? Podemos descobrir clicando em **same-denominators**.

Ao clicar na regra **same-denominators**, uma nova janela colorida chamada **Why Not?** é aberta. O texto verde acima da tabela *Name/Value* informa que o LHS da regra foi bem sucedido. Na metade superior da janela, a definição da regra é exibida, com as variáveis destacadas. Passe o cursor do mouse sobre a variável **?d**. Uma dica informa que o valor é 3. As linhas 5 e 6 da regra representam um padrão que testa se ambos os denominadores são o mesmo valor. (Nós vamos explicar adiante a janela "Why not" com mais detalhes.)

Qual foi o efeito da ativação desta regra? Podemos analisar o lado direito da regra (o código em Jess após o delimitador  **=>**) e perceber que um novo sub-objetivo foi criado: **add-fractions-goal**. Este objetivo agora está visível no *Working Memory Editor* sob o template `add-fractions-goal`.

A cadeia de ativação de regras não parou por aí. Como você pode ver na janela *Conflict Tree*, a regra **add-numerators** também foi ativada. Além disso, três símbolos de verificação verdes apareceram à esquerda do nome da regra nas colunas S, A e I (Selection, Action e Input). Clicar em qualquer um desses símbolos mostra mais informações sobre o modelo durante a etapa anterior: a previsão da regra e o valor inserido pelo aluno. De acordo com a regra *add-numerators*, o modelo previu uma entrada de 3 no componente ansNum1 e o aluno (você, nesse caso) inseriu 3 no mesmo componente.

Vamos inserir um valor incorreto para ver o que o modelo faz. Digite 4 como o denominador da fração de resposta. O valor ficará vermelho e a *Conflict Tree* será atualizada com novas informações. Símbolos de verificação verdes aparecerão à esquerda da primeira regra de *copy-answer-denominator* nas colunas S e A, e um X vermelho aparecerá na coluna I. Se você clicar em qualquer um deles, verá que o modelo previu a entrada 3, mas inserimos 4, uma incompatibilidade clara.

Substitua o denominador incorreto na interface com o valor correto, 3. Três verificações verdes aparecem ao lado da regra *copy-answer-denominator*; o modelo corresponde à entrada do aluno.

Também podemos ver como as dicas são definidas para um problema. Clique no *Hint Button* para ver uma dica. Neste ponto do tutor, se clicarmos no nome da regra na *Conflict Tree*, vemos que a dica é definida no RHS da regra (ele ainda faz referência a algumas variáveis).

Quando você terminar de explorar as ferramentas para esse problema, poderá fechar a interface e o grafo. Clique em "No" no prompt para salvar o grafo.

> Dica: Você notará que links são adicionados ao grafo quando você insere uma entrada na interface do estudante que corresponde a uma regra. Um grafo para um modelo cognitivo não requer links, mas eles podem ser úteis quando você está testando um problema.

## Crie um novo problema

Agora estamos prontos para criar um novo problema de adição de frações. Vamos criar um novo BRD para o problema 1/4 + 3/8, bem como um novo arquivo WME. Para fazer isso, podemos usar um arquivo .WME de um problema existente como um modelo.

1. No Windows Explorer ou no Finder, duplique o arquivo **1-4plus3-16.wme** e salve-o no mesmo diretório (`\FractionAddition\CognitiveModel`).
2. Dê ao arquivo duplicado o nome de **1-4plus3-8.wme**.
3. Abra o novo arquivo no Eclipse.
4. Modifique a **?var11** para secDenGiven e valor 8:

```
; MAIN::textArea
(modify ?var11
    (name secDenGiven)
    (value 8)
)
```

5. Salve e feche o arquivo.

Agora podemos criar um novo problema no CTAT:

1. Clique em **File > New > New Graph**.
2. Com a nova janela *Graph* selecionada, abra a interface do estudante novamente selecionando **File > Launch HTML Interface...** (Se você ainda tem a interface aberta para o problema 1/3 + 2/3, você pode fechá-la.)
3. Na interface do estudante, insira as frações 1/4 e 3/8 como *given fractions*.
   > Certifique-se de sair do último campo após inserir as informações, ou ele não será salvo como parte do estado inicial!
4. No CTAT, clique em **Graph > Create Start State**.
5. Digite o nome **1-4plus3-8**.
6. Clique em **File > Save Graph As** e nomeie o grafo como **1-4plus3-8**.

Agora você deve ter um problema funcionando para 1/4 + 3/8. Você pode testar o modelo no modo **Test Tutor** para verificar o funcionamento.

## Escrevendo uma regra de produção para uma nova estratégia

Agora vamos descobrir uma fraqueza do modelo atual e criar uma nova regra de produção para resolvê-la.

1. Converta a primeira fração, 1/4, digitando 2 para o numerador e 8 para o denominador
2. Pule para a fração de resposta e digite 5 (o numerador correto) como mostrado na **Figura 4**. O modelo considera essa entrada incorreta.

![Figura 4: O modelo atual requer que todas as frações sejam convertidas, mesmo que já se tenha o LCD como seu denominador.]( https://camo.githubusercontent.com/b56f485514fc1915558c53b9e06abc1454e08cf7/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f312d342b332d385f6572726f722e706e67)
###### Figura 4: O modelo atual requer que todas as frações sejam convertidas, mesmo que já se tenha o LCD como seu denominador.

O que aconteceu? O modelo atual não tem entendimento de frações onde um denominador é múltiplo do outro. Em vez disso, ele entende 1/4 e 3/8 como duas frações que precisam ser convertidas!
Vamos agora criar uma nova regra chamada um **one-denominator-mutiple-of-other** (um denominador múltiplo do outro).

### Escreva a regra

O primeiro passo na criação da regra **one-denominator-mutiple-of-other** é começar usando uma similar que já existe como um modelo. A regra mais semelhante em productionRules.pr é **determine-lcd**. No Eclipse, copie essa regra inteira para o espaço abaixo dela. Em seguida, modifique o nome da regra para ser nossa nova regra **one-denominator-mutiple-of-other**. Faça isso no comentário na parte superior da regra e na linha que começa com **(defrule**.

### Pseudocódigo / versão em inglês

Em seguida, modificamos a versão em inglês para corresponder à funcionalidade desejada da nova regra. Usamos os recursos de correspondência de padrões em Jess para definir uma regra de pseudocódigo sucinta:

```
;; ONE-DENOMINATOR-MULTIPLE-OF-OTHER
;; IF there are no subgoals
;; and F1 is one of the given fractions
;; and F2 is the other given fraction
;; and D1 is the denominator of F1
;; and D2 is the denominator of F2
;; and D1 is a multiple of D2
;; THEN
;; Set a subgoal to convert F2 to denominator D1
;; Set a subgoal to add F1 and the converted fraction
```

As principais diferenças são:

* frações são agora variáveis;
* A abrangência da regra é um pouco maior para compensar a regra excessivamente geral *determine-lcd*;
* testamos que os denominadores não são iguais entre si;
* usando a operação mod, testamos que um dos denominadores se divide uniformemente no outro sem nenhum resto;
* apenas uma fração deve ser convertida; e
* as duas frações a serem adicionadas são a fração com o denominador maior e a nova fração convertida

### Versão do código em Jess

Agora você vai escrever o novo código em Jess para a regra copiando e colando.

```
(defrule one-denominator-multiple-of-other
       (declare (salience 200))
       ?problem <- (problem
          (given-fractions $? ?f1 $?)
          (subgoals))
       ?problem <- (problem (given-fractions $? ?f2 $?))
       (test (not (eq ?f1 ?f2)))
       ?f1 <- (fraction (denominator ?denom1))
       ?f2 <- (fraction (denominator ?denom2)
           (has-converted-form ?conv))
       ?denom1 <- (textField (value ?d1&:(neq ?d1 nil)))
       ?denom2 <- (textField (value ?d2&:(neq ?d2 nil)))
       (test (= 0 (mod ?d1 ?d2)))
    =>
       (bind ?sub1 (assert (convert-fraction-goal  (fraction ?f2) 
          (denominator-value ?d1))))
       (bind ?sub2 (assert (add-fractions-goal (fractions ?f1 ?conv))))
       (modify ?problem (subgoals ?sub1 ?sub2))
       (construct-message
          "[ What denominator could you use to add the two fractions? ]"
          "[ Since " ?d1 " is a multiple of " ?d2 ", use " ?d1 " as the 
          denominator of the sum fraction.  ]"
          ))
```

## Avaliar e testar a regra

Salve sua nova regra selecionando **File > Save** no Eclipse.

No CTAT, recarregue o arquivo de regras de produção modificado clicando em **Graph > Jump to Start State**. O CTAT avalia a validade do arquivo sempre que você entrar novamente no estado inicial do grafo.

Com ajanela *Conflict Tree* e a interface do estudante visíveis, você está pronto para testar sua regra. Como antes, insira 2 como o numerador da fração convertida. A entrada deve ficar verde, mas mais importante, a árvore do conflito deve mostrar que a regra **one-denominator-mutiple-of-other** que você acabou de adicionar foi ativada.

Continue resolvendo o problema, pausando para examinar a *Conflict Tree* após cada etapa. Certifique-se de ignorar a conversão da segunda fração, pois esse é o caso de teste que produziu um erro no modelo anterior.

## Janela *Why Not*

Muitas vezes, ao testar suas regras de produção, uma regra específica que você espera funcionar não terá êxito. Neste caso, podemos invocar a janela "Why not" (Por quê não?) para nos dar mais informações. Na seção anterior, tínhamos um modelo funcional em que todas as regras que esperávamos funcionar eram bem sucedidas. Vamos expandir esse modelo com um erro lógico.

No Eclipse, substitua o operador de módulo **mod** por **/** (o operador para divisão) na regra **one-denominator-mutiple-of-other**. Salve seu arquivo de regras de produção e retorne ao estado inicial.

Em seguida, teste o modelo com falha inserindo 2/8 para a primeira fração convertida e 5 como o numerador da fração de resposta. Você irá notar que a entrada ficou vermelha e a regra **one-denominator-mutiple-of-other** não funciona. Mas por que não?

Para iniciar a janela **Why Not?**, primeiro clique em **Chain** no topo da Conflict Tree para mostrar uma lista de todas as regras de produção no modelo. Nós então selecionamos **one-denominator-multiple-of-other** desta lista (veja a **Figura 5**).

![Figura 5. Janela Why not? da árvore do conflito.]( https://camo.githubusercontent.com/fa5453abeaab39e644f10285383109c5700483cc/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6a6573732d636f6e666c6963742d7768796e6f742e706e67)
###### Figura 5. Janela *Why not?* da árvore do conflito.

A janela Why not? aparece com o seguinte texto em vermelho:

```
In line 9: (= 0 (/ ?d1 ?d2)) did not return TRUE.
```

Isso significa que o teste nesta linha retornou falso, portanto, a regra não pôde ser ativada completamente. Isso faz sentido, pois um denominador dividido pelo outro denominador igual produziria 1, não 0. Podemos ver que nessa operação o valor de retorno foi FALSO; passar o mouse sobre a parte destacada da regra na metade superior da janela nos mostra isso. Esta informação também é exibida na última linha da janela *Why Not?*.
 
![Figura 6. Why not? Regra *one-denominator-mutiple-of-other* (um denominador múltiplo de outro)](https://camo.githubusercontent.com/183ceef3f5c707024bb34154c8b2da25a9f82216/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6a6573732d7768796e6f742d64657465726d696e655f72662e706e67)
###### Figura 6. Why not? Regra *one-denominator-mutiple-of-other* (um denominador múltiplo de outro)

Restaure suas regras de produção iniciais para usar o operador **mod**. Teste se funcionam novamente retornando ao estado inicial e avaliando o tutor no modo **Test Tutor**.

## Conclusão

Isto conclui o tutorial do Tutor Cognitivo. Se desejar, você pode expandir o modelo de adição de frações para considerar diferentes estratégias de solução de problemas ou equívocos de alunos.