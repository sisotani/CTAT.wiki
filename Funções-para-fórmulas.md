# Funções para fórmulas

O CTAT define funções que podem ser usadas em fórmulas para combinar a entrada do aluno e personalizar as mensagens de dicas e erros em tutores rastreadores de padrões. Essas fórmulas podem ser usadas na caixa de diálogo **Edit Student Input Matching**, conforme mostrado no exemplo abaixo:

![](https://camo.githubusercontent.com/1bff21b4360de0416f9a4324de135e0a71406a63/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469745f7361692d666f726d756c612d6c6173742d6576616c2e706e67)

Para obter mais informações sobre como usar funções, consulte [Generalizando um tutor rastreador de padrões com fórmulas](https://github.com/sisotani/CTAT/wiki/Usando-F%C3%B3rmulas). 

Abaixo estão as funções fornecidas pelo CTAT:

Pule para [A](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#algEquiv), [C](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#chooseRandomly), [D](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#deliverDelayedFeedback), [E](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#equals), [F](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#firstNonNull), [G](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#gcf), [H](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#hasValue), [I](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#ifThen), [L](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#last), [M](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#matchWithoutPrecision), [N](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#not), [O](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#or), [P](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#plural), [Q](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#quote), [R](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#regExMatch), [S](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#sum), [Funções matemáticas e de string](https://github.com/sisotani/CTAT/wiki/Fun%C3%A7%C3%B5es-para-f%C3%B3rmulas#fun%C3%A7%C3%B5es-matem%C3%A1ticas-e-de-string)

* [algEquiv](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#algEquiv)
* [algEquivTerms](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#algEquivTerms)
* [algEquivTermsSameOrder](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#algEquivTermsSameOrder)
* [algEval](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#algEval)
* [and](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#and)
* [assign](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#assign)
* [chooseRandomly](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#chooseRandomly)
* [concat](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#concat)
* [constantsConform](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#constantsConform)
* [constantsDollar](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#constantsDollar)
* [deliverDelayedFeedback](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#deliverDelayedFeedback)
* [equals](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#equals)
* [eval](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#eval)
* [firstNonNull](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#firstNonNull)
* [fmtDecimal](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#fmtDecimal)
* [fmtDollar](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#fmtDollar)
* [fmtNormal](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#fmtNormal)
* [gcf](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#gcf)
* [getDenominator](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#getDenominator)
* [getNumerator](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#getNumerator)
* [goToStartState](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#goToStartState)
* [greaterThan](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#greaterThan)
* [hasValue](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#hasValue)
* [ifThen](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#ifThen)
* [integerInRange](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#integerInRange)
* [isAlgValid](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#isAlgValid)
* [isInteger](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#isInteger)
* [isNumber](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#isNumber)
* [last](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#last)
* [lcm](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#lcm)
* [lessThan](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#lessThan)
* [matchWithoutPrecision](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#matchWithoutPrecision)
* [matchWithPrecision](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#matchWithPrecision)
* [memberOf](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#memberOf)
* [mod](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#mod)
* [modf](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#modf)
* [not](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#not)
* [or](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#or)
* [plural](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#plural)
* [printf](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#printf)
* [quote](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#quote)
* [regExMatch](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#regExMatch)
* [round](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#round)
* [runProcess](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#runProcess)
* [sum](https://github.com/sisotani/CTAT/wiki/Funções-para-fórmulas#sum)
* [Funções matemáticas e de string](https://github.com/sisotani/CTAT/wiki/Fun%C3%A7%C3%B5es-para-f%C3%B3rmulas#fun%C3%A7%C3%B5es-matem%C3%A1ticas-e-de-string)

## algEquiv

**algEquiv** (expressão1, expressão2)

* Argumentos:
  * expressão1  -  `<String>` Uma expressão algébrica
  * expressão2  - `<String>` Uma expressão algébrica
* Retorna: ``<Booleano>`` - Verdadeiro ou falso
* Descrição: Determine se duas expressões algébricas são equivalentes quando totalmente simplificadas.
Também pode ser chamado pelo código em Jess: `(algEquiv "expressão1" "expressão2")` .

**Exemplo de uso**

`algEquiv (entrada, "4x + 9")`

Retorna verdadeiro se a entrada do aluno for "9 + 4x" ou "9 + 2x + 2x".

Mais exemplos de comportamento, onde `==` e `!=` indica que a função Retorna verdadeiro ou falso, respectivamente:

*expressão1* |  | *expressão2*
---------------------- | ---- | ----------------------
2x + x - 3 + 5	| == | 2 * x + x + (-3) + 5
2x + x - 3 + 5	| == | x * 2 + 1x + 5 - 3
2x + x - 3 + 5	| == | 3x + 2
2 (x + x - 3) + 5 * 2 | == | 2 (x + 1x - 3) + 2 * 5
2 (x + x - 3) + 5 * 2 | == | (x + 1x - 3) 2 + 2 * 5
2 (x + x - 3) + 5 * 2 | == | (x + x * 1 - 3 * 1) 2 + 2 * 5
2 (x + x - 3) + 5 * 2 | == | 5 * 2 + (x + x + (-3)) 2

## algEquivTerms

**algEquivTerms** (expressão1, expressão2)

* Argumentos:
  * expressão1  -  `<String>` Uma expressão algébrica
  * expressão2  - `<String>` Uma expressão algébrica
* Retorna: ``<Booleano>`` - Verdadeiro ou falso
* Descrição: Determine se duas expressões algébricas são equivalentes quando simplificadas para termos discretos. Esta função irá declarar 2 expressões equivalentes se suas diferenças estiverem limitadas à ordem de operandos comutativos, parênteses redundantes e variantes notacionais (2x e 2x).
> Também pode ser chamado pelo código em Jess:  (algEquivTerms "expressão1" "expressão2")  Retorna VERDADEIRO ou FALSO.

**Exemplo de uso**

```algEquivTerms (entrada, "4x + 9")```

Retorna verdadeiro se a entrada do aluno for "9 + 4x", mas falsa se for "9 + 2x + 2x".

Mais exemplos de comportamento, onde `==` e `!=` indica que a função Retorna verdadeiro ou falso, respectivamente:

*expressão1* |  | *expressão2*
---------------------- | ---- | ----------------------
2x + x - 3 + 5 | == | 2 * x + x + (-3) + 5
2x + x - 3 + 5 | == | x * 2 + 1x + 5 - 3
2x + x - 3 + 5 | != | 3x + 2
2 (x + x - 3) + 5 * 2 | == | 2 (x + 1x - 3) + 2 * 5
2 (x + x - 3) + 5 * 2 | == | (x + 1x - 3) 2 + 2 * 5
2 (x + x - 3) + 5 * 2 | == | (x + x * 1 - 3 * 1) 2 + 2 * 5
2 (x + x - 3) + 5 * 2 | == | 5 * 2 + (x + x + (-3)) 2

## algEquivTermsSameOrder

**algEquivTermsSameOrder** (expressão1 , expressão2)

* Argumentos:
  * expressão1  -  `<String>` Uma expressão algébrica
  * expressão2  - `<String>` Uma expressão algébrica
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Determine se duas expressões algébricas são equivalentes quando simplificadas para termos discretos. Esta função irá declarar duas expressões equivalentes se suas diferenças forem limitadas à ordem do fator comutativo, parênteses redundantes e variantes notacionais (2x e 2x). Ao contrário dos algEquivTerms , isso exigirá que os adendos estejam na mesma ordem.
> Também pode ser chamado pelo código em Jess: `(algEquivTermsSameOrder "expressão1" "expressão2")` Retorna VERDADEIRO ou FALSO.

**Exemplo de uso**

```algEquivTermsSameOrder (entrada, "4x + 9")```

Retorna verdadeiro se a entrada do aluno for "x * 4 + 9", mas falso se for "9 + 4x" ou "2x + 2x + 9".
Mais exemplos de comportamento, onde `==` e `!=` indica que a função Retorna verdadeiro ou falso, respectivamente:

*expressão1* |  | *expressão2*
---------------------- | ---- | ----------------------
2x + x - 3 + 5 | == | 2 * x + x + (-3) + 5
2x + x - 3 + 5 | != | x * 2 + 1x + 5 - 3
2x + x - 3 + 5 | != | 3x + 2
2 (x + x - 3) + 5 * 2 | == | 2 (x + 1x - 3) + 2 * 5
2 (x + x - 3) + 5 * 2 | == | (x + 1x - 3) 2 + 2 * 5
2 (x + x - 3) + 5 * 2 | == | (x + x * 1 - 3 * 1) 2 + 2 * 5
2 (x + x - 3) + 5 * 2 | != | 5 * 2 + (x + x + (-3)) 2

## algEval

**algEval** (expressão1)

* Argumentos:
  * expressão1  -  `<String>` Uma expressão algébrica
* Retorna: ``<Número>`` - Resultado da avaliação da expressão
* Descrição: tentativa de avaliar uma expressão dada a tabela de variáveis e configurações específicas de BRD.
Também pode ser chamado pelo código em Jess: (algEval "expressão1”) Retorna um número.

**Exemplo de uso**

```algEval ("4x + 9")```

Retorna 41 se x = 8 na tabela de variáveis.

## and

**and** (condição 1 ,  condição2 ,  ...,  condiçãoN)
* Argumentos:
  * condição1  ...  condiçãoN  -  `<Booleano>`  Expressões que Retornam TRUE ou FALSE; todos os argumentos são opcionais
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Verifique se duas ou mais condições são verdadeiras. Retorna FALSE se alguma condição não for verdadeira. Como um caso especial, se nenhum argumento for dado, Retorna TRUE.

**Exemplo de uso**

```and (greaterThan(entrada, 0), lessThan(entrada, 100))```

Retorna verdadeiro se a entrada do aluno estiver entre 0 e 100.

## assign

**assign** (nome ,  valor)

* Argumentos:
  * nome  -  `<String>`  Um nome de variável
  * valor  - Um valor para atribuir à variável (opcional)
* Retorna: O valor da variável, se um é atribuído; caso contrário, o resultado é indefinido
* Descrição: Mecanismo para salvar valores na tabela de variáveis atual, específico para a interpretação em cujo contexto esta função é chamada.

**Exemplo de uso**

```assign (" myvar ", "blue")```

cria uma variável (se nenhuma existir) com o nome " myvar " e atribui o valor da string "blue".

```assign (" mynum ", 50)```

cria uma variável (se nenhuma existir) com o nome " mynum " e atribui o valor numérico 50.

```assign (" myvar ")```

remove uma variável (se houver) pelo nome " myvar ".

## chooseRandomly

**chooseRandomly** (arg1 ,  arg2 , ...,  argN)

* Argumentos:
  * arg1  ...  argN  - Valores para escolher. Pelo menos um argumento é necessário; argumentos adicionais são opcionais.
* Retorna: O valor escolhido aleatoriamente.
* Descrição: Escolha um dos dois ou mais valores de argumento aleatoriamente. Valores podem ser strings, números, variáveis etc.

**Exemplo de uso**

```chooseRandomly (" x", "y", "z ")```

Retorna "x", "y" ou "z".

## concat

**concat** (arg1 ,  arg2 , ...,  argN)
* Argumentos:
  * arg1  ...  argN  -  `<String>` Cordas para concatenar. Pelo menos um argumento é necessário; argumentos adicionais são opcionais.
* Retorna:  `<String>` - O resultado da concatenação de todos os argumentos como strings.
* Descrição: Concatene duas ou mais cadeias de caracteres em uma cadeia.

**Exemplo de uso**

```concat ("Você digitou", insira "pizzas".)```

Retorna "Você digitou 3 pizzas" se a entrada do aluno for 3.

## constantsConform

**constantsConform** (expr ,  pattern1 , ...,  patternN)

* Argumentos:
  * expr  -  `<String>`  Uma expressão aritmética com números
  * pattern1  ...  patternN  -  `<String>`  Expressões regulares; cada número deve corresponder a um ou mais padrões. Pelo menos um padrão é necessário; padrões adicionais são opcionais.
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Verifique se as constantes em uma expressão estão em conformidade com um ou mais padrões. Isso pode ser usado , por exemplo, para verificar se todos os valores numéricos em uma equação são números inteiros ou em dólares (d.dd).

**Exemplo de uso**

```constantsConform ("15 + 8 = x", "\ d +")```

```constantsConform ("24-x = 7,50", "[0-9] +", "[0-9] [.] [0-9] [0-9]")```

Retorna true se as constantes numéricas na expressão estiverem em conformidade com pelo menos um dos padrões.

## constantsDollar

**constantsDollar** (expr)

* Argumentos:
  * expr  -  `<String>`  Uma expressão aritmética
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Verifique se cada número em uma expressão é um valor inteiro ou um valor em dólares e centavos (d.dd).

**Exemplo de uso**

```constantsDollar ("25.00")```

Retorna verdadeiro.

```constantsDollar ("1,50 + 8")```

Retorna verdadeiro.

```constantsDollar ("1,5 + 8")```

Retorna falso.

## deliverDelayedFeedback

Envie quaisquer mensagens de feedback atrasadas.

## equals

**equals** (arg1 ,  arg2 , ...,  argN)

* Argumentos:
  * arg1  ...  argN  -  `<String>` ou ``<Número>``  Valores para comparar. Pelo menos um argumento é necessário; argumentos adicionais são opcionais.
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Verifique se dois ou mais valores são iguais.

**Exemplo de uso**

```equals (0, x, entrada)```

Retorna false se a variável "x" estiver definida como 0 mas a entrada do aluno for 1.

```equals ("adição", entrada)```

Retorna verdadeiro se a entrada do aluno for "adição".

## eval

Simplifique uma expressão.
Na maioria dos casos, é desnecessário usar a função eval explicitamente em fórmulas. Em vez disso, você pode usar a expressão em si como a fórmula, por exemplo, "input / 2".

**Exemplo de uso**

```eval (entrada / 2)```

Retorna 5 se a entrada do aluno for 10.

## firstNonNull

**firstNonNull** (arg1 , ...,  argN)

* Argumentos:
  * arg1  ...  argN  - Valores para pesquisar. Pelo menos um argumento é necessário; argumentos adicionais são opcionais.
* Retorna: O valor do argumento não nulo mais à esquerda. Se todos os valores forem nulos, será Retornado nulo .
* Descrição: Pesquise um ou mais valores de argumento para o primeiro valor não nulo.

**Exemplo de uso**

```firstNonNull (x, y, 0)```

Retorna 5 se a variável "y" estiver definida como 5 e a variável "x" não tiver valor definido.

## fmtDecimal

*fmtDecimal* (número, precisão)

* Argumentos:
  * número  -  ``<Número>``  Um número para formatar
  * precisão  -  `<Inteiro>`  Número de casas decimais (opcional)
* Retorna:  `<String>`  - Número formatado
* Descrição: Formate um número decimal para ter a precisão especificada. Se a precisão for zero, omite o ponto decimal (isto é, arredonda para inteiro). Se nenhuma precisão for especificada, a precisão será padronizada como 2.

**Exemplo de uso**

```fmtDecimal (entrada)```

Retorna 5,56 se a entrada do aluno for 5,559.

```equals (fmtDecimal (entrada, 3), "3.101")```

Retorna verdadeiro se a entrada do aluno, quando formatada em 3 casas decimais, for igual a 3.101.

## fmtDollar

**fmtDollar** (número ,  bandeiras)

* Argumentos:
  * número  -  `<Número>`  Um número para formatar
  * bandeiras  -  `<String>`  "Eu", "D" ou "ID" (Opcional)
* Retorna:  `<String>`  - Número formatado
* Descrição: formate um número decimal para ter 2 dígitos à direita do decimal. Se o  flags argument contém um "I", depois Retorna valores monetários inteiros sem o ".00" final. E se flags contém um "D" e, em seguida, o prefixo de um sinal de dólar. Se o  bandeiras  O argumento contém um "ID", em seguida, Retorna valores de dólar inteiro sem o ".00" à direita e prefixar um sinal de dólar.

**Exemplo de uso**

```concat ("Você digitou", fmtDollar (entrada), ".")```

Retorna "Você digitou 11.02". se a entrada do aluno for "11.015".

```concat ("Você digitou", fmtDollar (input, "D "), ".")```

Retorna "Você digitou $ 3.00". se a entrada do aluno for "3".

## fmtNormal

**fmtNormal** (número ,  precisão)

* Argumentos:
  * número  -  `<Número>`  Um número para formatar
  * precisão  -  `<Inteiro>`  Número de dígitos significativos (opcional)
* Retorna:  `<String>`  - Número formatado
* Descrição: Formate um número como uma calculadora: como um inteiro, se nenhuma parte fracionária; mais com até 6 dígitos à direita do ponto decimal, mas sem zeros à direita.

**Exemplo de uso**

```fmtNormal (entrada)```

Retorna 1,333333 se a entrada do aluno for 1,333333334.

```fmtNormal (entrada, 2)```

Retorna 9,46 se a entrada do aluno for 09,4559

## gcf

**gcf** (Número1 ,  Número2)
* Argumentos:
  * número 1  -  `<Número>`  Um número
  * número 2  -  `<Número>`  Um número
* Retorna:  `<Número>`  - Retorna o maior número que se divide uniformemente em ambos os números.
* Descrição: Obtenha o maior fator comum de 2 números.

**Exemplo de uso**

```gcf (entrada, 8)```

Retorna 4 se a entrada do aluno for 12.

## getDenominator

**getDenominator** (fração)
* Argumentos:
  * fração  -  `<String>`  Uma fração de cadeia formatada como " nnn / ddd "
* Retorna:  `<String>`  - Retorna o denominador em uma string de fração.
* Descrição: Obter o denominador de uma string de fração.

**Exemplo de uso**

```getDenominator ("13/687")```

Retorna "687".

```getDenominator ("3 4/5")```

Retorna "5".

## getNumerator

**getNumerator** (fração)
* Argumentos:
  * fração  -  `<String>`  Uma fração de cadeia formatada como " nnn / ddd "
* Retorna:  `<String>`  - Retorna o numerador em uma string de fração.
* Descrição: Obtenha o numerador de uma string de fração.

**Exemplo de uso**

```getNumerator ("13/687")```

Retorna "13".

```getNumerator ("3 4/5")```

Retorna "4".

## goToStartState

Retorna o grafo para o estado inicial.

## greaterThan

**greaterThan** (valor1 ,  valor2)

* Argumentos:
  * valor1  - `<String>` ou  `<Número>`  Um valor para comparar
  * valor2  -  `<String>`  ou  `<Número>`  Um valor para comparar
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Verifique se  valor1  é melhor que  valor2 . Retorna true se o primeiro valor for maior que o segundo , false caso contrário. Se os valores não puderem ser convertidos em números, serão comparados lexicograficamente, ignorando maiúsculas e minúsculas.

**Exemplo de uso**

```greaterThan (entrada, 9)```

Retorna verdadeiro se a entrada do aluno for "10".

## hasValor

**hasValor** (arg1 , ...,  argN)
* Argumentos:
  * arg1  ...  argN  - Variáveis para verificar. Pelo menos um argumento é necessário; argumentos adicionais são opcionais.
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Verifique se todos os argumentos têm um valor definido (não são nulos).

**Exemplo de uso**

```hasValor (link1.input, link3.input)```

Retorna true se o aluno inseriu entrada para link1 e link3.

## ifThen

**ifThen** (condição ,  thenValor ,  elseValor)

* Argumentos:
  * condição  -  `<Booleano>`  Uma declaração que Retorna TRUE ou FALSE
  * thenValor  - Valor para devolver se  condição  avalia como verdadeiro
  * elseValor  - Valor para devolver se  condição  avalia para falso
* Retorna: Retorna  thenValor  se o teste for verdadeiro,  elseValor  de outra forma.
* Descrição: Simule uma instrução if-then-else.

**Exemplo de uso**

```ifThen (greaterThan(entrada, 9), entrada - 10, 0)```

Retorna 2 se a entrada do aluno for 12 (ou seja, maior que 9) e Retorna 0 se a entrada do aluno for 5 (ou seja, não maior que 9).

## integerInRange

**integerInRange** (número ,  chão,  teto)

* Argumentos:
  * número  -  `<Número>`  Número para testar; irá converter para inteiro
  * chão  -  `<Número>`  Extremidade baixa do intervalo; irá converter para inteiro
  * teto  -  `<Número>`  High end do intervalo; irá converter para inteiro
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Verifique se um inteiro está dentro do intervalo especificado pelos argumentos, inclusive. Retorna falso se  número  é nulo. Retorna verdadeiro se  número  é maior que ou igual a  chão  e numero  é menor ou igual a  teto .

**Exemplo de uso**

```integerInRange (entrada, 0, 9,99)```

Retorna verdadeiro se a entrada do aluno for 0, 9,99 ou qualquer número entre eles.

## isAlgValid

**isAlgValid** (expressão)

* Argumentos:
  * expressão  -  `<String>`  Uma expressão algébrica
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Determine se o argumento é uma expressão algébrica válida.
 
**Exemplo de uso**

```isAlgValid (entrada)```

Retorna verdadeiro se a entrada do aluno for "3a + 2x + 4"; Retorna false se a entrada do aluno for "3y * + 2x + 4".

## isInteger

**isInteger** (valor ,  toStringOk)

* Argumentos:
  * valor  -  `<Número>`  Número para testar
  * toStringOk  -  `<Booleano>`  Permitir que o valor seja uma string (por exemplo, "25"); se falso, o valor deve ser numérico (opcional)
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: teste se o argumento é um inteiro. E se  toStringOk  não é especificado ,  toStringOk  O padrão é verdadeiro. Retorna true se o argumento puder ser interpretado como um inteiro, caso contrário, false.

**Exemplo de uso**

```isInteger (entrada)```

Retorna verdadeiro se a entrada do aluno for 3.0; Retorna falso se a entrada do aluno for 3.5.

```isInteger (x, falso)```

Retorna verdadeiro se x for 10; Retorna falso se x for "10".

## isNumber

**isNumber** (valor ,  toStringOk)

* Argumentos:
  * valor  -  `<Número>`  Número para testar
  * toStringOk  -  `<Booleano>`  Permitir que o valor seja uma string (por exemplo, "4.20"); se falso, o valor deve ser numérico (opcional)
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: teste se o argumento é um número. E se  toStringOk  não é especificado ,  toStringOk  O padrão é verdadeiro. Retorna true se o argumento puder ser interpretado comoum número, caso contrário, false.

 **Exemplo de uso**

```isNumber (x)```

Retorna verdadeiro se x for um valor inteiro ou decimal; Retorna false caso contrário.

```isNumber (entrada, true)```

Retorna verdadeiro se a entrada do aluno for, por exemplo, "6" ou 6.5; retorna falso se a entrada do aluno for 12x.

## last

**last** (arg1 , ...,  argN)

* Argumentos:
  * arg1  ...  argN  - Argumentos para avaliar. Pelo menos um argumento é necessário; argumentos adicionais são opcionais.
* Retorna: A avaliação do argumento  argN
* Descrição: avalia argumentos sequencialmente e retorna a avaliação do último argumento. Esta função pode ser usada quando você deseja executar algumas outras funções para seus efeitos colaterais, mas retorna um valor arbitrário.

**Exemplo de uso**

```last (assign (" firstName ", " fred "), entrada)```

atribua o valor String " fred " à variável firstName e retorne a entrada do aluno.

## lcm

**lcm** (número1 ,  Número2)
* Argumentos:
  * número 1  -  `<Número>`  Um número
  * número 2  -  `<Número>`  Um número
* Retorna:  `<Número>`  - Retorna o menor número que é um múltiplo de ambos os números.
* Descrição: obtenha o mínimo múltiplo comum de 2 números.

**Exemplo de uso**

```lcm (6, entrada)```

Retorna 12 se a entrada do aluno for 4.

## lessThan

**lessThan** (valor1 ,  valor2)

* Argumentos:
  * valor1  -  `<String>`  ou  `<Número>`  Um valor para comparar
  * valor2  -  `<String>`  ou  `<Número>`  Um valor para comparar
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Verifique se  valor1  é menos do que  valor2 . Retorna true se o primeiro valor for menor que o segundo , false caso contrário. Se os valores não puderem ser convertidos em números, serão comparados lexicograficamente, ignorando maiúsculas e minúsculas.

```lessThan (entrada, 10)```

Retorna false se a entrada do aluno for "10".

## matchWithoutPrecision

**matchWithoutPrecision** (valor ,  número)

* Argumentos:
  * valor  -  `<Número>`  Valor numérico para testar; se for mais preciso que Número, esse valor será arredondado antes de ser comparado a Número.
  * número  -  `<Número>`  Número para corresponder contra
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Verifique se  valor  fósforos  número  exatamente ou corresponde após o arredondamento se  valor  é mais preciso do que  número .

**Exemplo de uso**

```matchWithoutPrecision (entrada, 10)```

Retorna verdadeiro se a entrada do aluno for 9,99.

## matchWithPrecision

**matchWithPrecision** (valor ,  número)

* Argumentos:
  * valor  -  `<Número>`  Valor numérico para testar; se for mais preciso que Número, esse valor será arredondado antes de ser comparado a Número.
  * número  -  `<Número>`  Número para corresponder contra
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Verifique se  valor  fósforos  número  numericamente e também tem a mesma precisão.

**Exemplo de uso**

```matchWithPrecision (entrada, 0,5)```

Retorna verdadeiro se a entrada do aluno for 0.5 e Retorna falso se a entrada do aluno for 0.51.

## memberOf

**memberOf** (valor ,  arg1 , ...,  argN)
* Argumentos:
  * valor  - Valor para verificar.
  * arg1  ...  argN  - Valores para comparar com o primeiro argumento. Pelo menos um argumento é necessário; argumentos adicionais são opcionais.
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Verifique se o primeiro argumento  valor  é igual a qualquer um dos outros argumentos.

**Exemplo de uso**

```memberOf (entrada, x, y, z)```

Retorna verdadeiro se a entrada do aluno for "x", "y" ou "z".

## mod

**mod** (n ,  m)

* Argumentos:
  * n  -  `<Número>`  Dividendo; se não for um inteiro, será convertido em inteiro por arredondamento.
  * m  -  `<Número>`  Divisor (ou seja, módulo); se não for um inteiro, será convertido em inteiro por arredondamento.
* Retorna:  `<Número>`  - O restante de  n  dividido por  m
* Descrição: função Remainder.

**Exemplo de uso**

```mod (entrada, 4)```

Retorna 2 como o restante se a entrada do aluno for 9,99.

## modf

**modf** (n ,  m)

* Argumentos:
  * n  -  `<Número>`  Dividendo; se não for um inteiro, será convertido em inteiro por arredondamento.
  * m  -  `<Número>`  Divisor (ou seja, módulo); se não for um inteiro, será convertido em inteiro por arredondamento.
* Retorna:  `<Número>`  - O resto de ponto flutuante  n  dividido por  m
* Descrição: função Remainder.

**Exemplo de uso**

```modf (entrada, 5)```

Retorna 0,3 se a entrada do aluno for 10.3.

## not

**not** (condição)

* Argumentos:
  * condição  -  `<Booleano>`  Uma declaração que Retorna TRUE ou FALSE
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Função para simular um operador de negação. Retorna verdadeiro se  condição  é falso, falso se  condição  é verdade.

**Exemplo de uso**

```not (equals (entrada, 10))```

Retorna verdadeiro se a entrada do aluno não for 10 (isto é, o  é igual a  função Retorna falso).

## or

**or** (condição1 , ...,  condiçãoN)

* Argumentos:
  * condição1  ...  condiçãoN  -  `<Booleano>`  Instruções que Retornam VERDADEIRO ou FALSO. Pelo menos uma condição é necessária; condições adicionais são opcionais.
* Retorna:  `<Booleano>`  - Verdadeiro ou falso
* Descrição: Retorna verdadeiro se qualquer condição for verdadeira, caso contrário, false.

**Exemplo de uso**

```or (equals (entrada, 10), equals (entrada, 5))```

Retorna verdadeiro se a entrada do aluno for 10 ou 5.

## plural

**plural** (contar ,  palavra)

* Argumentos:
  * contagem  -  <Inteiro>  Um valor especificando se deve ou não pluralizar a palavra. Se contar <2, retorne  palavra , caso contrário, Retornar a forma plural de  palavra .
   * palavra  -  `<String>`  Uma linha
   * suffixToStrip  -  `<String>`  Caracteres a serem removidos do final da palavra (Opcional)
   * suffixToAdd  -  `<String>`  Caracteres para adicionar ao final da palavra (opcional)
* Retorna:  `<String>`  - Forma singular ou plural de uma palavra
* Descrição: Sob o controle de uma determinada contagem, retorne a forma singular ou plural de uma palavra. Se a contagem dada for maior que uma, torne a palavra dada no plural adicionando um "s". Se a contagem dada for maior que um e um sufixo para remover e adicionar for especificado, torne a palavra dada plural removendo um dado sufixo e anexando um diferente.

**Exemplo de uso**

```plural (2, "apple")```

Retorna "maçãs" como a forma plural de "maçã".

```plural (2, "datum", "um", "a")```

Retorna "data" como a forma plural de "datum".

## printf

Formate uma cadeia com argumentos opcionais inseridos, usando especificadores de formato "%" de estilo C.

**Exemplo de uso**

```printf ("Você tem% d% s.", valor1 + valor2, "livros")```

Retorna "Você tem 6 livros". quando valor1 é 2 e valor2 é 4.

## quote

**quote** (texto)

* Argumentos:
  * texto  -  `<String>`  Uma corda para citar
* Retorna:  `<String>`  - Retorna string, cotado.
* Descrição: cite uma determinada string. Aspas duplas incorporadas são evitadas por barras invertidas.

**Exemplo de uso**

```concat ("Quantos", quote(entrada), "cachorros?")```

Retorna "Quantos" grandes "cachorros"? quando a entrada do aluno é "grande".

## regExMatch

**regExMatch** (padrão ,  teststr ,  bandeiras)

* Argumentos:
  * padronizar  -  `<String>`  Uma expressão regular
  * teststr  -  `<String>`  Uma string para testar
  * bandeiras  -  `<String>`  Letras sem maiúsculas e minúsculas para sinalizadores para padrões de expressão regular (Opcional)
* Retorna:  `<Booleano>`  - Verdadeiro ou falso.
* Descrição: testa se uma expressão regular aceita uma sequência de teste.

Bandeiras
*' i ': CASE_INSENSITIVE;
* 'm': MULTILINA;
* 'u': UNICODE_CASE;

**Exemplo de uso**

```regExMatch (" x | y ", entrada, " i ")```

Retorna verdadeiro se a entrada do aluno for "x", "X", "y" ou "Y".

## round

**round** (n)

* Argumentos:
  * n  -  `<Número>`  Um número.
* Retorna:  <Inteiro>  Um inteiro.
* Descrição: arredonda um número para o inteiro mais próximo.

**Exemplo de uso**

```round (entrada)```

Retorna 3 se a entrada do aluno for 2.59.

## runProcess

Classe experimental para executar um processo externo.

## sum

**sum** (arg1 , ...,  argN)

* Argumentos:
  * arg1  ...  argN  -  `<Número>`  Números para adicionar. Pelo menos um argumento é necessário; argumentos adicionais são opcionais.
* Retorna:  `<Número>`  - a soma de todos os argumentos
* Descrição: Adicione dois ou mais valores e retorne o resultado.

**Exemplo de uso**

```sum (entrada, valor1)```

Retorna 10 se a entrada do aluno for "4" e o valor 1 for 6.

## Funções matemáticas e de string

O CTAT suporta funções básicas de Matemática e Strings comumente definidas em Java e JavaScript. Propriedades e constantes, como Math.PI , geralmente não são suportados , embora alguns possam funcionar em JavaScript. Por conveniência, os links para a documentação do Java são fornecidos abaixo:
* [java.lang.Math]( http://docs.oracle.com/javase/7/docs/api/java/lang/Math.html)
* [java.lang.String]( http://docs.oracle.com/javase/7/docs/api/java/lang/String.html)

**Exemplo de uso**

```equals (entrada, Math.sqrt (valor1))```

Retorna verdadeiro se a entrada do aluno for "5" e o valor 1 for 25.

```String.toLowerCase (entrada)```

Retorna "e" se a entrada do aluno for "E".