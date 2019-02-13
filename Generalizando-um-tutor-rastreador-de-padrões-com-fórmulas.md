# Generalizando um tutor rastreador de padrões com fórmulas

## Índice

1. [O que são fórmulas e quando são úteis?](https://github.com/sisotani/CTAT/wiki/Generalizando-um-tutor-rastreador-de-padrões-com-fórmulas#o-que-s%C3%A3o-f%C3%B3rmulas-e-quando-s%C3%A3o-%C3%BAteis)
2. [Escrevendo uma fórmula](https://github.com/sisotani/CTAT/wiki/Generalizando-um-tutor-rastreador-de-padrões-com-fórmulas#escrevendo-uma-f%C3%B3rmula)
   1. [Configurando o tipo de correspondência para um link](https://github.com/sisotani/CTAT/wiki/Generalizando-um-tutor-rastreador-de-padrões-com-fórmulas#configurando-o-tipo-de-correspond%C3%AAncia-para-um-link)
   2. [Referindo-se a outros links e componentes](https://github.com/sisotani/CTAT/wiki/Generalizando-um-tutor-rastreador-de-padrões-com-fórmulas#referindo-se-a-outros-links-e-componentes)
   3. [Operadores](https://github.com/sisotani/CTAT/wiki/Generalizando-um-tutor-rastreador-de-padrões-com-fórmulas#operadores)
   4. [Tipos de retorno](https://github.com/sisotani/CTAT/wiki/Generalizando-um-tutor-rastreador-de-padrões-com-fórmulas#tipos-de-retorno)
   5. [Verificação de sintaxe](https://github.com/sisotani/CTAT/wiki/Generalizando-um-tutor-rastreador-de-padrões-com-fórmulas#verifica%C3%A7%C3%A3o-de-sintaxe)
3. [Testando uma fórmula](https://github.com/sisotani/CTAT/wiki/Generalizando-um-tutor-rastreador-de-padrões-com-fórmulas#testando-uma-f%C3%B3rmula)
4. [Fórmulas para dicas e feedback de erro](https://github.com/sisotani/CTAT/wiki/Generalizando-um-tutor-rastreador-de-padrões-com-fórmulas#f%C3%B3rmulas-para-dicas-e-feedback-de-erro)
5. [Escrevendo sua própria função](https://github.com/sisotani/CTAT/wiki/Generalizando-um-tutor-rastreador-de-padrões-com-fórmulas#escrevendo-sua-pr%C3%B3pria-fun%C3%A7%C3%A3o)

Nesta seção apresentaremos o conceito e o uso de "fórmulas", expressões poderosas que definem o modo como os tutores rastreadores de padrões (*exemple-tracing tutors*) do CTAT correspondem à entrada do aluno.

## O que são fórmulas e quando são úteis?

Uma fórmula é uma expressão definida para uma etapa em um tutor rastreador de padrões que permite calcular um valor (ou conjunto de valores) que deve ser usado para testar a entrada do aluno.

A correspondência de fórmulas é uma extensão dos métodos de comparação existentes. Um tutor rastreador de padrões trabalha comparando a entrada inserida pelo aluno com a entrada registrada nas etapas de um grafo de comportamento, criado por demonstração. Com a janela **Edit Student Input Matching** você pode alterar essa correspondência "exata" para ser mais flexível: você pode especificá-la em um intervalo (por exemplo, "1-10", poderia que corresponder a "6"), uma correspondência "qualquer" (ou seja, qualquer valor de entrada servirá como resposta), através de um caractere-curinga (por exemplo, "carro*", que poderia corresponder a "carro" e "carros") ou através de uma expressão regular (por exemplo, "[THK]im", que corresponderia a "Tim", "Him" e "Kim"). Assim, a comparação é feita entre a entrada inserida pelo aluno e a critério de avaliação da fórmula, como "link1.authorInput + 5" (isso equivale ao valor que o autor inseriu no Link 1 do grafo, mais 5).

O comparador de fórmulas é o mais poderoso do gênero no CTAT, pois pode combinar os valores de entradas em outros links, entradas inseridas pelo aluno e o conteúdo dos componentes da interface (como campos de texto). Considere desenvolver uma fórmula sempre que precisar avaliar uma correção com base nessas características.

Fórmulas são particularmente úteis em alguns casos. Quando é preciso especificar um teste (contra uma ação do aluno) que só pode ser determinado no momento em que o tutor está sendo executado, uma fórmula permite que isso seja feito. Por exemplo, no domínio de adição de fração você pode ter um conjunto de denominadores comuns que são válidos para o problema atual; mas quando o aluno usa um desses denominadores em uma fração convertida, ele deve usar o mesmo denominador nas outras frações convertidas e na fração não simplificada da soma. Com uma fórmula, você pode verificar se o aluno escolheu um denominador comum; assim, pode exigir que o aluno use esse denominador nas outras frações também.

Outro benefício das fórmulas é que o tutor passa a ser mais amplo, com uma lógica que funciona em problemas semelhantes (muito parecido com um tutor cognitivo). Usando o exemplo de adição de frações novamente, você pode ter um caminho no grafo de comportamento que representa encontrar e usar um denominador comum, resultado da multiplicação dos dois denominadores das frações dadas. A fórmula para os links nesse caminho do grafo especificaria o produto da multiplicação dos dois denominadores das frações dadas, que podem ser encontradas usando variáveis que contêm o valor dos componentes na interface. Como a fórmula caracteriza uma lógica geral, não números codificados, esse grafo está prestes a se tornar amplo suficiente para ser usado em [produção em massa](https://github.com/sisotani/CTAT/wiki/Produ%C3%A7%C3%A3o-em-massa).

## Escrevendo uma fórmula

Uma fórmula é desenvolvida para uma etapa do grafo de comportamento quando é preciso testar a entrada do aluno, em vez de usar o valor já definido. As fórmulas podem ser expressões simples ou cálculos mais complexos que usam funções fornecidas pelo CTAT, bem como funções padrão de matemática e de *strings*.

Para documentação sobre as funções suportadas pelo CTAT, consulte [Funções para fórmulas](https://github.com/sisotani/CTAT/wiki/Fun%C3%A7%C3%B5es-para-f%C3%B3rmulas).

### Configurando o tipo de comparação para um link

Para começar a escrever uma fórmula, visualize e edite a correspondência de entrada do aluno em uma etapa (link) de sua escolha.

#### Para definir o tipo de comparação usando fórmulas para um link:

1. Abra a caixa de diálogo **Edit Student Input Matching**, clique no link que você deseja especificar uma fórmula e selecione no menu pop-up a opção **Edit Student Input Matching...**.
2. Mude o tipo de comparação do link selecionado ("Exact Match" por padrão) para **Formula Match**.

![](https://camo.githubusercontent.com/151d515a1477dafd2998aa0eaa9fe26f2711c500/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469742d7361692d666f726d756c612d6469616c6f672e706e67)

Ao definir o tipo de correspondência para **Formula Match**, a área de texto para a configuração de comparação de entrada é alterada para incluir uma lista de tipos de retorno (por exemplo, "=", "<" e assim por diante). Agora você pode inserir uma expressão de fórmula na área de texto de entrada.

Sua fórmula terá acesso a variáveis, operadores e funções, descritos nas seções a seguir.

Em seguida, teste sua fórmula para ver se ela corresponde (ou não corresponde) a alguma entrada do aluno, mudando o *Author Mode* do CTAT para **Test Tutor** e interagindo com o tutor. Descubra se a etapa que você testou combinou com a fórmula (e se não coincidiu, porque não) abrindo novamente a caixa de diálogo **Edit Student Input Matching** e clicando no botão **Last Evaluation**.

Veja a seção [Testando uma fórmula](https://github.com/sisotani/CTAT/wiki/Generalizando-um-tutor-rastreador-de-padr%C3%B5es-com-f%C3%B3rmulas#testando-uma-f%C3%B3rmula) para ajuda em testes e depuração da fórmula.

### Referindo-se a outros links e componentes

O CTAT fornece as seguintes variáveis predefinidas para uso em fórmulas.

> Dica: Os números dos links são mostrados nos rótulos como o primeiro número, seguido por um período. Você precisará fazer referência a números de links, caso pretenda fazer referência a outras etapas da sua fórmula.

#### Referindo-se aos componentes da interface do aluno

Você pode consultar o conteúdo da maioria dos componentes da interface do usuário do CTAT especificando o nome da instância do item em uma fórmula.

Por exemplo, para se referir ao conteúdo de dois *CTATTextAreas*, um chamado "givenDenom1" e o outro chamado "givenDenom2", os nomes de instância em uma fórmula genérica seriam:

```
givenDenom1*givenDenom2
```

Essas variáveis componentes são atualizadas sob algumas condições. Se o componente estiver configurado no modo "Set Start State", o valor da variável será atualizado sempre que o estado inicial for carregado; caso contrário, o valor da variável do componente é atualizado quando o conteúdo dele é alterado ou quando ele é usado (pelo aluno ou pelo tutor).

Para alguns componentes, pode não ser óbvio qual valor eles retornarão quando forem referenciados. Por exemplo:

* CTATTextArea: retorna o texto
* CTATButton: retorna a constante "-1"

#### Para determinar o formato dos valores de um determinado componente:

1. Demonstre uma etapa com o componente. Um novo link deve aparecer no grafo de comportamento.
2. Abra a caixa de diálogo **Edit Student Input Matching** clicando duas vezes no novo link.
3. Examine o valor no campo "Input". O formato do valor é o mesmo que você teria ao referenciar através de uma fórmula.

#### Referindo-se aos valores inseridos pelo aluno

Essas variáveis recebem seus valores sempre que um aluno executa uma etapa que é modelada no grafo.

* `selection`: A seleção do componente que o aluno acabou de usar (ou seja, a seleção atual).
* `action`: A ação que o aluno acabou de realizar (ou seja, a ação atual).
* `input`: A entrada que o aluno acabou de inserir (ou seja, a entrada atual).
* `linkN.selection`: A seleção com a qual o aluno interagiu foi traçada no link N.
* `linkN.action`: A ação que o aluno realizou que foi rastreada no link N.
* `linkN.input`: A entrada que o aluno inseriu e que foi correspondida ao link N.
* `linkN.actor`: O agente que executou a ação (aluno ou tutor), que foi correspondido ao link N.

#### Referindo-se aos valores especificados pelo autor

Essas variáveis recebem seus valores sempre que um link é criado ou modificado. Você pode ver esses valores na caixa de diálogo *Edit Student Input Matching* dos vários links no grafo.

* `linkN.authorSelection`: A seleção especificada para o link N.
* `linkN.authorAction`: A ação especificada para o link N.
* `linkN.authorInput`: A entrada especificada para o link N.
* `linkN.authorActor`: O agente que deve executar a etapa (aluno, tutor ou outro), especificado para o link N.

Leia também [Testando uma fórmula](https://github.com/sisotani/CTAT/wiki/Generalizando-um-tutor-rastreador-de-padr%C3%B5es-com-f%C3%B3rmulas#testando-uma-f%C3%B3rmula), que explica como comparar os valores esperados e observados.

### Operadores

Em uma fórmula, você tem acesso aos seguintes operadores simples:

* `+`
* `-`
* `*`
* `/`

Você pode usar esses operadores em suas fórmulas para realizar cálculos envolvendo números.

> Nota: A ordem das operações nas fórmulas é a mesma da linguagem de programação Java e da matemática básica: multiplicação e divisão têm precedência (acontecem antes) sobre a adição e a subtração. Se dois operadores tiverem a mesma precedência, eles serão avaliados da esquerda para a direita. Você pode substituir essas regras usando parênteses.
Um exemplo simples usando números e operadores:

```
4 * 3 / 6 - 2 + 1
```

(Resultado igual a 1)

Um exemplo mais complexo: a fórmula quadrática pode ser expressa da seguinte maneira:

```
Math.sqrt(link1.input * link1.input - 4 * link3.input) / -2
```

### Tipos de retorno

Cada fórmula criada (e qualquer função que a compõe) retornará um valor específico (número ou booleano). Defina o tipo de retorno esperado à esquerda do campo descritivo da fórmula.

![]( https://camo.githubusercontent.com/2f5e050a104fa1335db732679b64d4287fb1e1bc/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f72657475726e5f74797065732e706e67)
##### Figura: Incompatibilidade no tipo de retorno: o diálogo especifica um teste de igualdade, mas a fórmula retorna um valor booleano (verdadeiro ou falso).

O tipo de retorno deve corresponder ao tipo definido no comparador de fórmulas. Por exemplo, se sua fórmula retornar um valor booleano (verdadeiro ou falso), o comparador de fórmulas deverá ser definido para comparar "booleano"; caso contrário, a avaliação não acontecerá. Na captura de tela acima, a fórmula é definida para avaliar com igual ("="), que é um operador de comparação, mas a fórmula e sua função `equals` retornará um valor booleano (verdadeiro ou falso). Para corrigir isso, defina o tipo de retorno como "booleano" ou pressione **Check**, que irá definir o tipo de retorno correto.

### Verificação de sintaxe

Quando você escrever uma fórmula que deseja testar, verifique primeiro se ela está bem elaborada clicando em **Check**. Essa opção dirá: 1) se a fórmula é válida e 2) se pode ou não corresponder à entrada que foi demonstrada no grafo (mostrada à esquerda). Se a fórmula for sintaticamente válida, você verá uma mensagem de "OK". Se for inválida, você verá uma mensagem de erro mais específica.

> Dica: Ao deparar com uma mensagem de erro, utilize o caractere `^`, que aponta para a primeira parte inválida da fórmula.

## Testando uma fórmula

Para determinar se uma fórmula corresponde à entrada de um aluno em uma etapa, você pode fazer alguns ajustes na caixa de diálogo *Edit Student Input Matching*:

* Verifique sua fórmula em relação à entrada que você demonstrou ao criar o grafo.
* Insira a entrada na interface do aluno e veja como a fórmula foi avaliada (**Last Evaluation**).

#### Para testar sua fórmula com relação à entrada que você demonstrou:

1. Abra a caixa de diálogo *Edit Student Input Matching* na etapa para a qual você escreveu sua fórmula.
2. Clique em **Check**. O texto de diagnóstico aparecerá no espaço acima do botão (veja a figura abaixo).
   > Nota: Ao pressionar o botão **Check**, a sintaxe da fórmula é verificada e, se for válida, é comparada com o valor demonstrado.
   
   ![](https://camo.githubusercontent.com/9a6b3f9e1a8004cf232be9382c8f80e77de030a8/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469745f7361692d666f726d756c612d636865636b2e706e67)
   ##### Figura: Resultados da verificação de uma fórmula em relação à entrada demonstrada.

#### Para testar sua fórmula em relação à entrada, execute a interface do estudante:

1. Mude o *Author Mode* para **Test Tutor**.
2. Execute uma etapa na interface do estudante em que é esperado correspondência com sua fórmula. Como acontece com outros comparadores, o contorno e o texto verde significam uma correspondência em um link de ação correta, enquanto o contorno e texto vermelho significam uma correspondência em um link de ação incorreta, ação subótima ou nenhuma combinação.
   > Dica: Você pode ver qual link correspondeu procurando por um rótulo (*label*) em negrito, embora isso seja difícil, se não impossível, em grafos maiores ou etapas que ocorram no final de uma sequência.
3. Abra a caixa de diálogo *Edit Student Input Matching* na etapa para a qual você escreveu sua fórmula.
4. Clique em **Last Evaluation**. O texto de diagnóstico aparecerá no espaço acima do botão, descrevendo como o CTAT interpretou a fórmula.
   
   ![](https://camo.githubusercontent.com/1bff21b4360de0416f9a4324de135e0a71406a63/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469745f7361692d666f726d756c612d6c6173742d6576616c2e706e67)
   ##### Figura: Resultados do teste de uma fórmula com a entrada inserida na interface do aluno

Em qualquer etapa, o resultado de uma fórmula será um dos seguintes:

* A fórmula não foi avaliada/usada para a etapa.
* A fórmula foi avaliada, mas não correspondeu à etapa do aluno.
* A fórmula foi avaliada e correspondeu à etapa do aluno.

Se a fórmula não foi usada para avaliar a etapa, a seguinte mensagem deve aparecer:

```
This expression has not been evaluated.
```

Em um tutor rastreador de padrões, os motivos para isso são geralmente os mesmos que qualquer outro tipo de combinação que não utiliza fórmulas: não houve correspondência na a seleção ou ação e, portanto, a entrada não foi avaliada; ou uma restrição de ordenação ou travessias mínimas/máximas impediram uma comparação da fórmula com o link.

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

Durante uma tentativa de avaliar uma fórmula, erros em Java podem ocorrer. Alguns exemplos possíveis são:

* `java.lang.IllegalStateException` - Pode ocorrer por vários motivos.
* `java.lang.ClassNotFoundException` - O CTAT não conseguiu encontrar a função que você mencionou na fórmula. Ela pode estar escrita incorretamente ou os argumentos podem ser do tipo errado.

Tente testar sua fórmula com entradas variadas. E antes disso, lembre-se de clicar no estado inicial ou no estado que precede a etapa que você está testando.

## Fórmulas para dicas e feedback de erro

Para usar o valor de uma variável em uma dica ou mensagem de feedback, use a seguinte sintaxe:

```
<%=variableName%>
```

Por exemplo, para referenciar variáveis de componentes em uma mensagem de dica:

```
Qual é o menor número que divide <%=givenDenom1%> e <%=givenDenom2%>?
```

Você pode usar essa mesma sintaxe para inserir o resultado de uma fórmula em uma dica ou mensagem de feedback. O exemplo a seguir usa a função `sum` para encontrar a soma de dois números e imprime o resultado:

```
A soma de dois números é <%=sum(givenDenom1,givenDenom2)%>.
```

## Escrevendo sua própria função

Quando as funções para fórmulas definidas pelo CTAT não fornecem uma funcionalidade necessária, é possível escrever funções em JavaScript. Com o rastreador de padrões em JavaScript, quaisquer funções globais (ou métodos de objetos globais) que os autores definam em seus próprios scripts devem ser reconhecidas em fórmulas.

Você pode definir sua função no arquivo **.html** ou separado em um arquivo **.js**. Por exemplo, uma função muito simples que retorna o dobro do valor de entrada poderia ser definida arquivo .html como:

```
<script>
function doubleMe(value) {
    var result = value+value;
    return result;
}
</script>
```

Essa função seria especificada na caixa de diálogo **Edit Student Input Matching** como uma entrada de *Formula Match*:

![]( https://camo.githubusercontent.com/763413cc86a92b62911c14b1c97927b40431d44e/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f656469745f7361692d637573746f6d2d66756e6374696f6e2e706e67)
##### Figura: Caixa de diálogo *Edit Student Input Matching* com a correspondência de entrada definida como **Formula Match**.

> Nota: Para a versão atual do CTAT, as funções personalizadas definidas em JavaScript não são reconhecidas nas ferramentas de criação. Você pode especificar sua função em uma fórmula no diálogo *Edit Student Input Matching*, mas não poderá testá-la no *Authoring Tools*; ela só poderá ser testada em um tutor que já foi implantado. (Os autores podem utilizar uma versão em Java da mesma função, adicionando-a ao **ctat.jar** se quiserem que ela funcione nas ferramentas de criação, bem como nos tutores implementados.) Consulte também: [Interfaces Dinâmicas](https://github.com/CMUCTAT/CTAT/wiki/Dynamic-Interfaces).