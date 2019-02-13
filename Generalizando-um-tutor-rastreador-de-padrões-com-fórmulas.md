# Generalizando um tutor rastreador de padrões com fórmulas

## Índice

1. [O que são fórmulas e quando são úteis?](https://github.com/sisotani/CTAT/wiki/Usando-F%C3%B3rmulas#o-que-s%C3%A3o-f%C3%B3rmulas-e-quando-s%C3%A3o-%C3%BAteis)
2. [Escrevendo uma fórmula](https://github.com/sisotani/CTAT/wiki/Usando-F%C3%B3rmulas#escrevendo-uma-f%C3%B3rmula)
   1. [Configurando o tipo de correspondência para um link](https://github.com/sisotani/CTAT/wiki/Usando-F%C3%B3rmulas#configurando-o-tipo-de-correspond%C3%AAncia-para-um-link)
   2. [Referindo-se a outros links e componentes](https://github.com/sisotani/CTAT/wiki/Usando-F%C3%B3rmulas#referindo-se-a-outros-links-e-componentes)
   3. [Operadores](https://github.com/sisotani/CTAT/wiki/Usando-F%C3%B3rmulas#operadores)
   4. [Tipos de retorno](https://github.com/sisotani/CTAT/wiki/Usando-F%C3%B3rmulas#tipos-de-retorno)
   5. [Verificação de sintaxe](https://github.com/sisotani/CTAT/wiki/Usando-F%C3%B3rmulas#verifica%C3%A7%C3%A3o-de-sintaxe)
3. [Testando uma fórmula](https://github.com/sisotani/CTAT/wiki/Usando-F%C3%B3rmulas#testando-uma-f%C3%B3rmula)
4. [Fórmulas para dicas e feedback de erro](https://github.com/sisotani/CTAT/wiki/Usando-F%C3%B3rmulas#f%C3%B3rmulas-para-dicas-e-feedback-de-erro)
5. [Escrevendo sua própria função](https://github.com/sisotani/CTAT/wiki/Usando-F%C3%B3rmulas#escrevendo-sua-pr%C3%B3pria-fun%C3%A7%C3%A3o)

Nesta seção apresentaremos o conceito e o uso de "fórmulas", expressões poderosas que definem o modo como os tutores rastreadores de padrões (*exemple-tracing tutors*) do CTAT correspondem à entrada do aluno.

## O que são fórmulas e quando são úteis?

Uma fórmula é uma expressão definida para uma etapa em um tutor rastreador de padrões que permite calcular um valor (ou conjunto de valores) que deve ser usado para testar a entrada do aluno.

A correspondência de fórmulas é uma extensão dos métodos de comparação existentes. Um tutor rastreador de padrões trabalha comparando a entrada inserida pelo aluno com a entrada registrada nas etapas de um grafo de comportamento, que você cria por demonstração. Com a janela **Edit Student Input Matching**, você pode alterar essa correspondência "exata" para ser mais flexível: você pode especificar uma correspondência em um intervalo (por exemplo, "1-10", que corresponde a "6"), uma correspondência "qualquer" (ou seja, qualquer valor de entrada servirá como resposta), uma correspondência através de caractere-curinga (por exemplo, "carro*", que corresponde a "carros" e "carro") ou uma correspondência através de uma expressão regular (por exemplo, "[THK]im ", que corresponde a "Tim", "Him" e "Kim"). Com uma correspondência de fórmula, a comparação é entre a entrada inserida pelo aluno e a avaliação de uma fórmula, como "link1.authorInput + 5" (isso equivale ao valor que o autor inseriu no Link 1 do grafo, mais 5).

Um combinador de fórmulas é o tipo de combinador mais poderoso no CTAT porque pode combinar os valores de entradas em outros links, entradas inseridas pelo aluno e o conteúdo dos componentes da interface (como campos de texto). Sempre que você quiser avaliar a correção com base nessas características, considere escrever uma fórmula.

Fórmulas são particularmente úteis em alguns casos. Quando você precisa especificar um teste (contra uma ação do aluno) que só pode ser determinado no momento em que o aluno usa o tutor, uma fórmula permite que você faça isso. Por exemplo, no domínio de adição de fração, você pode ter um conjunto de denominadores comuns que são válidos para o problema atual; mas quando o aluno usa um desses denominadores em uma fração convertida, ele deve usar o mesmo denominador nas outras frações convertidas e na fração não simplificada da soma. Com uma fórmula, você pode verificar se o aluno escolheu um denominador comum; então você pode exigir que o aluno use esse denominador nas outras frações.

Outro benefício das fórmulas é que o tutor passa a ser mais amplo, com lógica que funcionaria em problemas semelhantes (muito parecido com um tutor cognitivo). Usando o exemplo de adição de frações novamente, você pode ter um caminho no grafo de comportamento que representa encontrar e usar um denominador comum que é encontrado multiplicando os dois denominadores das frações dadas. A fórmula para os links nesse caminho do grafo especificaria o produto da multiplicação dos dois denominadores das frações dadas, que podem ser pesquisadas usando variáveis que contêm o valor de componentes na interface. Como a fórmula especifica uma lógica geral, não números codificados, esse grafo está prestes a se tornar geral o suficiente para ser usado em [produção em massa](https://github.com/sisotani/CTAT/wiki/Produ%C3%A7%C3%A3o-em-massa).

## Escrevendo uma fórmula

Você escreve uma fórmula para uma etapa em seu grafo de comportamento quando precisa calcular um valor para testar a entrada do aluno, em vez de usar apenas um valor demonstrado. As fórmulas podem ser expressões simples ou cálculos mais complexos que usam funções fornecidas pelo CTAT, bem como funções matemáticas e de string padrão.

Para documentação sobre as funções suportadas pelo CTAT, consulte [Funções de Fórmula]().

### Configurando o tipo de correspondência para um link

Para começar a escrever uma fórmula, visualize e edite a correspondência de entrada do aluno em uma etapa (link) de sua escolha.

#### Para definir o tipo de correspondência de fórmulas para um link:

1. Abra a caixa de diálogo **Edit Student Input Matching** clicando no link para o qual você deseja especificar uma fórmula e selecione no menu pop-up **Edit Student Input Matching...**.
2. Mude o tipo de correspondência de sua seleção atual ("Exact Match" por padrão) para **Formula Match**.

![](https://camo.githubusercontent.com/151d515a1477dafd2998aa0eaa9fe26f2711c500/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469742d7361692d666f726d756c612d6469616c6f672e706e67)

Observe que a área de texto para a configuração de correspondência de entrada é alterada para incluir uma lista de tipos de retorno (por exemplo, "=", "<" e assim por diante) quando você define o tipo de correspondência para **Formula Match**. Agora você pode inserir uma expressão de fórmula na área de texto de entrada.

Sua fórmula terá acesso a variáveis, operadores e funções, descritos nas seções a seguir.

Em seguida, teste sua fórmula para ver se ela corresponde (ou não corresponde) a alguma entrada do aluno mudando o *author mode* de CTAT para **Test Tutor** e interagindo com o tutor. Descubra se o passo que você realizou combinou com a fórmula (e se não coincidiu, porque não) abrindo novamente a caixa de diálogo **Edit Student Input Matching** e clicando no botão **Last Evaluation**.

Veja a seção [Testando uma fórmula] para ajuda em testes e depuração da fórmula.

### Referindo-se a outros links e componentes

O CTAT fornece as seguintes variáveis predefinidas para uso em fórmulas.

> Dica: Os números dos links são mostrados nos rótulos dos links como o primeiro número, seguido por um período. Você precisará fazer referência a números de links, caso pretenda fazer referência a outras etapas da sua fórmula.

#### Referindo-se aos componentes da interface do aluno

Você pode consultar o conteúdo da maioria dos componentes da interface do usuário do CTAT especificando o nome da instância do componente em uma fórmula.

Por exemplo, para se referir ao conteúdo de dois *CTATTextAreas*, um chamado "givenDenom1" e o outro chamado "givenDenom2", consulte os nomes de instância deles na fórmula:

```
givenDenom1*givenDenom2
```

Essas variáveis componentes são atualizadas sob algumas condições. Se o componente estiver configurado no modo "Set Start State", o valor da variável será atualizado sempre que o estado inicial for carregado; caso contrário, o valor da variável do componente é atualizado quando o conteúdo do componente é alterado ou o componente é usado (pelo aluno ou pelo tutor).

Para alguns componentes, pode não ser óbvio qual valor eles retornarão quando forem referenciados. Por exemplo:

* CTATTextArea: retorna o texto
* CTATButton: retorna a constante "-1"

#### Para determinar o formato dos valores de um determinado componente:

1. Demonstrar um passo com o componente. Um novo link deve aparecer no grafo de comportamento.
2. Abra a caixa de diálogo **Edit Student Input Matching** para o novo link clicando duas vezes no link.
3. Examine o valor no campo "Input". O formato do valor é o mesmo que se você o referisse em uma fórmula.

#### Referindo-se aos valores inseridos pelo aluno

Essas variáveis recebem seus valores sempre que um aluno executa uma etapa que é modelada no grafo.

* `selection`: a seleção do componente que o aluno acabou de usar (ou seja, a seleção atual)
* `action`: a ação que o aluno acabou de realizar (ou seja, a ação atual)
* `input`: a entrada que o aluno acabou de inserir (ou seja, a entrada atual)
* `linkN.selection`: a seleção com a qual o aluno interagiu foi traçada no link N.
* `linkN.action`: a ação que o aluno realizou que foi rastreada no link N.
* `linkN.input`: a entrada que o aluno inseriu e que foi correspondida pelo link N.
* `linkN.actor`: o ator que executou a ação (aluno ou tutor) que foi correspondido pelo link N.

#### Referindo-se aos valores especificados pelo autor

Essas variáveis recebem seus valores sempre que um link é criado ou modificado. Você pode ver esses valores na caixa de diálogo *Edit Student Input Matching* dos vários links no grafo.

* `linkN.authorSelection`: a seleção especificada para o link N.
* `linkN.authorAction`: a ação especificada para o link N.
* `linkN.authorInput`: a entrada especificada para o link N.
* `linkN.authorActor`: o ator que deve executar a etapa (Student, Tutor ou Any), especificado para o link N.

Veja também [Testando uma fórmula](), que explica como comparar os valores esperados e observados.

### Operadores

Em uma fórmula, você tem acesso aos seguintes operadores simples:

* `+`
* `-`
* `*`
* `/`

Você pode usar esses operadores em suas fórmulas para realizar cálculos envolvendo números.

> Nota: A ordem das operações nas fórmulas é a mesma da linguagem de programação Java e matemática básica: multiplicação e divisão têm precedência sobre (acontecer antes) adição e subtração. Se dois operadores tiverem a mesma precedência, eles serão avaliados da esquerda para a direita. Você pode substituir essas regras usando parênteses.
Um exemplo simples usando números e operadores:

```
4 * 3 / 6 - 2 + 1
```

(Avalia como 1. )

Um exemplo mais complexo: a fórmula quadrática pode ser expressa em uma fórmula da seguinte maneira:

```
Math.sqrt(link1.input * link1.input - 4 * link3.input) / -2
```

### Tipos de retorno

Cada fórmula que você escreve (e qualquer função que a compõe) retornará um valor de um tipo específico (número ou booleano) quando for avaliado. Defina o tipo de retorno esperado à esquerda do campo de fórmula.

![]( https://camo.githubusercontent.com/2f5e050a104fa1335db732679b64d4287fb1e1bc/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f72657475726e5f74797065732e706e67)
##### Figura: Incompatibilidade de tipo de retorno: o diálogo especifica um teste de igualdade, mas a fórmula retorna um valor booleano (verdadeiro ou falso).

O tipo de retorno da sua fórmula deve corresponder ao tipo definido no combinador de fórmulas. Por exemplo, se sua fórmula retornar um valor booleano (verdadeiro ou falso), o comparador de fórmulas deverá ser definido para comparar "booleano"; caso contrário, a avaliação não acontecerá. Na captura de tela acima, a fórmula é definida para avaliar com igual ("="), que é um operador de comparação, mas a fórmula e sua função `equals` retornará um valor booleano (verdadeiro ou falso). Para corrigir isso, defina o tipo de retorno como "booleano " ou pressione **Check**, que irá definir o tipo de retorno para você.

### Verificação de sintaxe

Quando você escreveu uma fórmula que deseja tentar, verifique primeiro se ela está bem formada clicando em **Check** que lhe dirá 1) se a fórmula é válida e 2) se pode ou não corresponder à entrada que foi demonstrada (mostrada à esquerda). Se a fórmula for sintaticamente válida, você verá uma mensagem como "OK". Se a sintaxe da fórmula for inválida, você verá uma mensagem de erro mais específica.

> Dica: Se você vir uma mensagem de erro, procure o caractere `^`, que deve apontar para a primeira parte da fórmula que é inválida.

## Testando uma fórmula

Para determinar se uma fórmula corresponde à entrada de um aluno em uma etapa, você pode fazer algumas coisas na caixa de diálogo *Edit Student Input Matching*:

* Verifique sua fórmula com relação à entrada que você demonstrou ao criar o grafo.
* Insira a entrada na interface do estudante e veja como a fórmula foi avaliada (**Last Evaluation**).

#### Para testar sua fórmula com relação à entrada que você demonstrou:

1. Abra a caixa de diálogo *Edit Student Input Matching* na etapa para a qual você escreveu sua fórmula.
2. Clique em **Check**. O texto de diagnóstico aparece no espaço acima do botão (veja a figura abaixo).
   > Nota: Pressionando **Check** ambas verificam a sintaxe da fórmula e, se for válida, a compara com o valor demonstrado.
   
   ![](https://camo.githubusercontent.com/9a6b3f9e1a8004cf232be9382c8f80e77de030a8/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469745f7361692d666f726d756c612d636865636b2e706e67)
   ##### Figura: Resultados da verificação de uma fórmula em relação à entrada demonstrada.

#### Para testar sua fórmula em relação à entrada, você entra na interface do estudante:

1. Mude o *author mode* para **Test Tutor**.
2. Execute uma etapa na interface do estudante que você esperaria que fosse correspondida por sua fórmula. Como acontece com outros participantes, o contorno verde e o texto significam uma correspondência em um link de ação correto, enquanto o contorno vermelho e o texto significam uma correspondência em um link de ação incorreto, um link de ação subótima ou nenhuma correspondência.
   > Dica: Você pode ver qual link corresponde procurando por um rótulo de link em negrito, embora isso seja difícil, se não impossível, em grafos maiores ou etapas que ocorram no final de uma sequência.
3. Abra a caixa de diálogo *Edit Student Input Matching* na etapa para a qual você escreveu sua fórmula.
4. Clique em Last Evaluation. O texto de diagnóstico aparecerá no espaço acima do botão, descrevendo como o CTAT interpretou a fórmula.
   
   ![](https://camo.githubusercontent.com/1bff21b4360de0416f9a4324de135e0a71406a63/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469745f7361692d666f726d756c612d6c6173742d6576616c2e706e67)
   ##### Figura: Resultados do teste de uma fórmula contra entrada inserida na interface do aluno

Em qualquer etapa, o resultado de uma fórmula será um dos seguintes:

* A fórmula não foi avaliada/usada para a etapa.
* A fórmula foi avaliada, mas não correspondeu à etapa do aluno.
* A fórmula foi avaliada e correspondeu à etapa do aluno.

Se a fórmula não foi usada para avaliar a etapa, a seguinte mensagem deve aparecer:

```
This expression has not been evaluated.
```

Os possíveis motivos para nenhuma avaliação são geralmente os mesmos para qualquer link de correspondência não-fórmula em um tutor rastreador de padrões: a seleção ou ação pode não ter correspondido, portanto, a entrada não foi avaliada; ou uma restrição como ordenação ou travessias mínimas/máximas impediam uma comparação com o link fórmula-correspondência.

Se a fórmula foi avaliada, mas não coincidiu, você pode ver algo como o seguinte:

```
 Last evaluation (3:14:18 PM):

 Observed input (student): 2
 Expected input (formula): 1.0

 No match!
```

Se a fórmula foi avaliada e correspondida com sucesso, você poderá ver algo como o seguinte:

```
 Last evaluation (3:15:10 PM):

 Observed input (student): 2
 Expected input (formula): 2.0

 Match!
```

Durante uma tentativa de avaliar uma fórmula, erros do Java podem ocorrer. Alguns erros possíveis são:

* `java.lang.IllegalStateException` - pode ocorrer por vários motivos.
* `java.lang.ClassNotFoundException` - O CTAT não conseguiu encontrar uma função que você mencionou na fórmula. A função pode estar escrita incorretamente ou os argumentos podem ser do tipo errado.

Tente testar sua fórmula com entradas variadas. Antes de testar a fórmula novamente, lembre-se de clicar no estado inicial ou no estado que precede a etapa que você está testando.

## Fórmulas para dicas e feedback de erro

Para usar o valor de uma variável em uma dica ou mensagem de feedback, use a seguinte sintaxe na mensagem de sugestão:

```
<%=variableName%>
```

Por exemplo, para referenciar variáveis de componentes em uma mensagem de dica:

```
What is the smallest number that both <%=givenDenom1%> and <%=givenDenom2%> go into?
```

Você pode usar essa mesma sintaxe para inserir o resultado de uma fórmula em uma dica ou mensagem de feedback. O exemplo a seguir usa a função `sum` para encontrar a soma de dois números e imprime o resultado:

```
The sum of the two numbers is <%=sum(givenDenom1,givenDenom2)%>.
```

## Escrevendo sua própria função

Quando as funções de fórmula definidas pelo CTAT não fornecem a funcionalidade que você precisa, você pode escrever suas próprias funções em JavaScript. Com o rastreador de padrões em JavaScript, quaisquer funções globais (ou métodos de objetos globais) que os autores definam em seus próprios scripts devem ser reconhecidas em fórmulas.

Você pode definir sua função no arquivo **.html** ou em separado, em um arquivo **.js**. Por exemplo, uma função muito simples que retorna o valor de entrada do aluno dobrado poderia ser definida como segue no arquivo .html:

```
<script>
function doubleMe(value) {
    var result = value+value;
    return result;
}
</script>
```

Sua função seria especificada na caixa de diálogo **Edit Student Input Matching** como um jogo de fórmulas na entrada:

![]( https://camo.githubusercontent.com/763413cc86a92b62911c14b1c97927b40431d44e/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469745f7361692d637573746f6d2d66756e6374696f6e2e706e67)
##### Figura: Caixa de diálogo *Edit Student Input Matching* com o correspondente de entrada definido como **Formula Match**.

> Nota: Para a versão atual do CTAT, as funções personalizadas definidas em JavaScript não são reconhecidas nas ferramentas de criação. Você pode especificar sua função em uma fórmula no diálogo *Edit Student Input Matching*, mas você não poderá testar sua função nas ferramentas de criação; só pode ser testado em um tutor que foi implantado. (Autores  podem fornecer uma versão Java da mesma função e adicioná-la ao **ctat.jar**, se quiserem que ela funcione nas ferramentas de criação, bem como nos tutores implementados.) Consulte também: [Interfaces Dinâmicas]().