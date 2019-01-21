# Produção em massa

## Índice

1. [Fluxo de trabalho para produção em massa](https://github.com/sisotani/CTAT/wiki/Produ%C3%A7%C3%A3o-em-massa#fluxo-de-trabalho-para-produ%C3%A7%C3%A3o-em-massa)
2. [Insira variáveis para criar um modelo BRD (grafo de comportamento) no CTAT](https://github.com/sisotani/CTAT/wiki/Produ%C3%A7%C3%A3o-em-massa#insira-vari%C3%A1veis-para-criar-um-modelo-brd-grafo-de-comportamento-no-ctat)
    1. [Definir variáveis no arquivo de interface do aluno em HTML](https://github.com/sisotani/CTAT/wiki/Produ%C3%A7%C3%A3o-em-massa#definir-vari%C3%A1veis-no-arquivo-de-interface-do-aluno-em-html)
    2. [Demonstrar variáveis na interface do aluno concluída](https://github.com/sisotani/CTAT/wiki/Produ%C3%A7%C3%A3o-em-massa#demonstrar-vari%C3%A1veis-na-interface-do-aluno-conclu%C3%ADda)
3. [Crie uma tabela de problemas no CTAT](https://github.com/sisotani/CTAT/wiki/Produ%C3%A7%C3%A3o-em-massa#crie-uma-tabela-de-problemas-no-ctat)
4. [Inserindo entradas na tabela de problemas](https://github.com/sisotani/CTAT/wiki/Produ%C3%A7%C3%A3o-em-massa#inserindo-entradas-na-tabela-de-problemas)
5. [Mesclando a tabela de problemas e o modelo BRD em BRDs produzidos em massa](https://github.com/sisotani/CTAT/wiki/Produ%C3%A7%C3%A3o-em-massa#mesclando-a-tabela-de-problemas-e-o-modelo-brd-em-brds-produzidos-em-massa)
6. [Teste e Revise](https://github.com/sisotani/CTAT/wiki/Produ%C3%A7%C3%A3o-em-massa#teste-e-revise)

O CTAT fornece a capacidade de 'produção em massa' de problemas para tutores rastreadores de padrão. Usando a produção em massa, você pode economizar tempo criando um grande conjunto de problemas em uma planilha. O *Authoring Tools* do CTAT gera um grafo de comportamento para cada problema definido na planilha.

## Fluxo de trabalho para produção em massa

A produção em massa geralmente segue o processo descrito abaixo:

![Fluxo de trabalho de produção em massa]( https://camo.githubusercontent.com/395ec907547155643cfbedd88e5b5efb6b38f51d/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f6d61737370726f64776f726b666c6f772d736d2e706e67)
##### Figura 1. Fluxo de trabalho de produção em massa

Neste fluxo de trabalho, você irá:

1. Inserir variáveis para criar um modelo de BRD (grafo de comportamento) no CTAT
   1. (Opcional) Definir variáveis no arquivo de interface do aluno de HTML
   2. Demonstrar variáveis na interface do aluno concluída
2. Criar uma tabela de problemas nas ferramentas de criação
3. Problemas de entrada na tabela de problemas via Excel ou um editor de texto simples
4. Mesclar a tabela de problemas e o modelo BRD em BRDs produzidos em massa no CTAT
5. Testar e Revisar

> Nota: Se você estiver usando uma planilha pré-fabricada (tabela de problemas) para autoria, pule para a [Etapa 3 - Insira problemas na tabela de problemas](https://github.com/CMUCTAT/CTAT/wiki/Mass-Production#input-problems-into-the-problems-table).

## Insira variáveis para criar um modelo BRD (grafo de comportamento) no CTAT

O CTAT permite definir variáveis para produção em massa no grafo de comportamento e na interface do aluno. Uma variável de produção em massa no CTAT é definida como uma cadeia que começa com `%(` (sinal de porcentagem, parênteses à esquerda) e terminando em `)%` (parêntese direito, sinal de porcentagem). Por exemplo, você pode definir   `%(given_denom1)%`como uma variável para adição de fração.

Você pode usar variáveis para

* configurar componentes para ter configurações específicas do problema no estado inicial (antes que o nó do estado inicial seja criado em seu grafo) e
* Demonstrar etapas de solução de problemas na interface do aluno (depois que o nó do estado inicial for criado em seu grafo).

Quando você deseja usar uma variável para definir as configurações iniciais de um componente, o modo como você o faz depende do componente. Para componentes que aceitam entrada de texto, como *CTATTextArea*, *CTATTextInput* e *CTATTable*, você pode iniciar a interface a partir das ferramentas de criação e inserir um nome de variável (em vez da entrada real do aluno) como o valor no componente de texto enquanto estiver no modo **Set Start State**. Mas para componentes que não aceitam entrada de texto, como o *CTATComboBox* ou *CTATTextField*, você pode definir suas configurações iniciais usando variáveis nos atributos do componente ou adicionando etapas executadas pelo tutor ao início do grafo.

### Definir variáveis no arquivo de interface do aluno em HTML

Inserir variáveis na interface do aluno é útil para configurar componentes que não podem ter seus valores iniciais definidos por demonstração quando conectados às ferramentas de criação. Com interfaces em HTML você pode especificar variáveis em sua interface. Por exemplo, se você usou um componente *CTATTextField* em sua interface e o texto precisa ser diferente para cada problema, é possível substituir o texto do componente por uma variável de produção em massa.

Usando o editor HTML CTAT:

![Especificando variáveis de produção em massa em sua interface](https://camo.githubusercontent.com/7cffea1392d6f5d9e55e70339bf26a978ccd7e19/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6d6173732d7661726961626c652d68746d6c2e706e67)
##### Figura 2. Especificando variáveis de produção em massa em sua interface.

Usando um editor de texto:

```<div id="statement" class="CTATTextField">%(problem_statement)%</div>```

Quando você cria um estado inicial para seu grafo de modelo de produção em massa com sua interface conectada às ferramentas de criação (na seção [Demonstrar variáveis na interface do aluno concluída]( https://github.com/CMUCTAT/CTAT/wiki/Mass-Production#demonstrate-variables-in-the-completed-student-interface)), as variáveis na interface são armazenadas no grafo. Mesclar seu grafo de modelo e tabela de problemas para gerar seu arquivos .brd final substituem as variáveis armazenadas no grafo por valores da tabela de problemas. As variáveis na sua interface são sobrepostas pelos valores no arquivo final .brd quando você conecta a interface e o grafo, para que os valores no grafo sejam exibidos em vez das variáveis.

Defina uma variável de produção em massa para os itens em uma caixa de combinação em um editor de texto.

```<div id="myComboBox" class="CTATComboBox" data-ctat-labels="%(list-of-values)%"></div>```

Uma alternativa para inserir variáveis diretamente na interface do aluno é usar as etapas executadas pelo tutor para configurar componentes com configurações específicas do problema. As etapas executadas pelo tutor que seguem imediatamente o nó do estado inicial são executadas quando a interface é aberta em um navegador. Por exemplo, dado um *CTATComboBox* com identificador definido como "myComboBox " você pode precisar definir os itens (e número de itens) para variar com base no problema. Para configurar os itens, você poderia adicionar um link após o estado inicial com a seleção definida como "myComboBox ", a ação definida como "setLabels" e a entrada definida como uma variável, como `%(list-of-values)%`; durante a produção em massa, a variável pode ser substituída por uma cadeia de valores separada por vírgula (por exemplo, `"-------,positive,negative"`), que gera uma lista de três valores no componente.

![Configurando os itens em uma caixa de combinação de um TPA](https://camo.githubusercontent.com/7561d5b76bd163f353aec18d1940794e0549ee52/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f636f6d626f2d7365742d6c6162656c732d7470612e706e67)
##### Figura: Configurando os itens em uma caixa de combinação de um TPA

Consulte a documentação de componentes HTML individuais para obter detalhes sobre o uso de variáveis de produção em massa e as ações da interface que são suportadas para as etapas executadas pelo tutor.

### Demonstrar variáveis na interface do aluno concluída

Nesta fase de produção em massa, você demonstrará o comportamento de seu tutor rastreador de padrão usando uma interface concluída. Em vez de criar o conteúdo das mensagens de dica e erro, habilidades e entrada correta e incorreta do aluno, você inserirá variáveis para esses valores. Para as etapas a seguir, concentre-se em criar um grafo de comportamento que possa ser aplicado a vários problemas semelhantes.

> Nota: As etapas a seguir descrevem a criação de um novo modelo de grafo de comportamento a partir do zero. Para modificar um grafo de comportamento existente, consulte [Para modificar um grafo de comportamento existente para uso com produção em massa](https://github.com/CMUCTAT/CTAT/wiki/Mass-Production#to-modify-an-existing-behavior-graph-for-use-with-mass-production) abaixo.

**Para criar um novo modelo de grafo de comportamento**:

1. Com uma janela de grafo aberta e no modo *Demonstrate*, abra a interface do aluno para a qual você deseja criar vários problemas.
2. Para cada valor em sua interface que varia por problema, insira um nome de variável descritivo. Uma variável é definida como uma cadeia começando com `%(` (sinal de porcentagem, parênteses à esquerda) e terminando em `)%` (parêntese direito, sinal de porcentagem).
   > Dica: Sempre use nomes de variáveis descritivos. Eles serão úteis na próxima fase quando você inserir os dados do problema em uma planilha.
3. Quando seu estado inicial estiver completo, selecione Create Start State  do menu *Graph*.
4. (Opcional) Crie links para ações "unevaluated" (não avaliadas) executadas pelo tutor para configurar quaisquer componentes que não possam ser configurados por demonstração.
5. Demonstrar ações corretas do aluno para o problema, inserindo variáveis em vez do texto correto. Para ações que não permitem a inserção de uma variável na interface - selecionando um item de caixa de combinação, por exemplo -, selecione qualquer item para criar um estado no *Behavior Recorder*; em seguida, clique com o botão direito no rótulo no link para esse estado e selecione **Edit Student Input Matching** (veja a figura 3). No campo de entrada, insira as variáveis que serão preenchidas posteriormente na tabela de problemas.
   > Dica: Ao demonstrar, concentre-se em criar um grafo de comportamento que possa ser aplicado a vários problemas semelhantes.

![Especificando variáveis de produção em massa no dialogo Edit Student Input Matching](https://camo.githubusercontent.com/ec9060d7b3f71053fa2c0cf951ed1b47733dc033/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f6d705f656469745f73747564656e745f696e7075742e706e67)
##### Figura 3. Especificando variáveis de produção em massa no dialogo *Edit Student Input Matching*.

6. Continue adicionando ao grafo de comportamento, demonstrando caminhos corretos, incorretos e alternativos.
7. Embeleze o grafo com dicas, mensagens de erro e sucesso, e habilidades, usando nomes de variáveis, quando apropriado.

![Usando variáveis de produção em massa em dicas.](https://camo.githubusercontent.com/6a8d9abb2ba40f111b4c18628a017da83cd5b586/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6d702d7661726961626c65732d696e2d68696e74732e706e67)
##### Figura 4. Usando variáveis de produção em massa em dicas.

**Para modificar um grafo de comportamento existente para uso com produção em massa**:

1. Se houver valores no estado inicial do seu tutor que variem por problema, modifique o estado inicial do problema para usar variáveis.
2. Edite os links no grafo usando a caixa de diálogo *Edit Student Input Matching*. Nos campos de seleção, ação ou entrada, insira variáveis conforme desejado.
3. Edite mensagens de dica, erro e sucesso e habilidades, usando nomes de variáveis onde desejar.

## Crie uma tabela de problemas no CTAT

Agora você está pronto para criar uma tabela de problemas - uma planilha delimitada por tabulação para criar vários problemas semelhantes.

> Nota: Recomendamos a criação de um diretório separado na sua pasta de pacote para armazenar seu modelo de produção em massa BRDs e tabelas de problemas. Por exemplo, dado pacote *FractionAddition*, você pode criar uma subpasta chamada *MassProduction*.

![Exemplo de estrutura de diretório para produção em massa](https://camo.githubusercontent.com/e02a41323d3ca3dbb239727b72055ab2cf5e785f/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6d6173732d6469726563746f72792e706e67)
##### Figura 5. Exemplo de estrutura de diretório para produção em massa

**Para gerar uma tabela de problemas**:

1. Salve o modelo de grafo de comportamento atual escolhendo **Save Graph** no menu **File**.
2. Crie uma tabela de problemas a partir do grafo atual com o comando **Tools > Mass Production > Create Problems Table**.
3. No diálogo **Create Problems Table**, o nome do grafo atual é preenchido no campo. Se você quiser selecionar um modelo BRD diferente, procure e selecione o modelo BRD.
4. Clique em **Create**.
5. Selecione um local para salvar o arquivo da tabela de problemas e nomeie o arquivo sem extensão (a extensão TXT será adicionada automaticamente). Sua tabela de problemas deve agora existir no diretório especificado acima. Se você receber um erro, talvez seja necessário examinar seu grafo de comportamento para erros de digitação (por exemplo, um nome de variável que começa com `% (` mas não termina em ` )%` ) e recriar a tabela de problemas.

## Inserindo entradas na tabela de problemas

Na última etapa, você criou uma tabela de problemas - um arquivo de texto delimitado por tabulação editável com o Excel - para armazenar informações sobre problemas. Nesta fase, você criará seus problemas inserindo dados no arquivo. Embora o arquivo seja delimitado por tabulação e possa, portanto, ser editado com um editor de texto, recomendamos que você use um programa de planilha eletrônica para inserir os dados do problema.

Em um editor de planilhas, sua tabela deve ser semelhante à mostrada na figura abaixo.

> Importante: Nomeie seus problemas na primeira linha da tabela de problemas; cada BRD gerado usará a primeira célula de sua coluna para o nome do grafo de comportamento.

![Uma tabela de problemas de amostra com nomes de problemas definidos na primeira linha e valores de variáveis em todas as outras linhas.](https://camo.githubusercontent.com/cfb05056dd4dcf53627c767644036d700080ac74/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f6d6173735f70726f642d657863656c2e706e67)
##### Figura 6. Uma tabela de problemas de amostra com nomes de problemas definidos na primeira linha e valores de variáveis em todas as outras linhas.

Na planilha, a primeira coluna lista as variáveis do seu *BRD Template*, enquanto cada coluna após a primeira representa um problema. É importante nomear seus problemas na primeira linha da tabela de problemas, já que cada BRD gerado usará a primeira célula da coluna para seu nome.

Quando você terminar de inserir os dados do problema, salve sua tabela de problemas.

> Importante: Ao salvar do Excel, você pode obter uma caixa de diálogo informando que o arquivo "pode conter recursos que não são compatíveis com o texto (delimitado por tabulações). Deseja manter a pasta de trabalho neste formato?" Escolher **sim** para preservar o formato de texto simples.

## Mesclando a tabela de problemas e o modelo BRD em BRDs produzidos em massa

Nesta fase, você irá gerar arquivos BRD a partir da tabela de modelos e problemas do BRD. No Microsoft Office, uma etapa semelhante é chamada de "mala direta". Como mala direta, esta etapa pega os dados do problema que você inseriu e os substitui por variáveis em todo o modelo BRD.

Para mesclar a tabela de problemas e o modelo BRD:

1. Inicie o *Behavior Recorder* e selecione **Tools > Mass Production > Merge Problems**.
2. No primeiro campo, procure e selecione o arquivo de modelo BRD.
3. No segundo campo, procure e selecione a tabela de problemas.
4. Clique em **Merge**. Você será solicitado a procurar e selecionar uma pasta para armazenar os BRDs produzidos em massa.
5. Selecione uma pasta para armazenar seus BRDs produzidos em massa (geralmente a pasta *FinalBRDs* do seu pacote).

> Dica: Células em branco na tabela de problemas podem causar falha no processo de mesclagem. Para valores em branco, use o texto "NA".

## Teste e Revise

Com a interface do aluno e o *Behavior Recorder* no modo *Test Tutor*, teste os BRDs produzidos em massa abrindo-os e tentando resolver o problema específico. Revise a tabela de problemas, se necessário. Se você precisar alterar as variáveis ou a estrutura do grafo de comportamento, edite o modelo BRD no *Behavior Recorder*, conforme descrito em [Insira variáveis para criar um modelo de BRD (grafo de comportamento) no CTAT](https://github.com/CMUCTAT/CTAT/wiki/Mass-Production#enter-variables-to-create-a-brd-behavior-graph-template-in-ctat). Se você fizer alterações no grafo, as etapas dois e três acima precisarão ser repetidas. Lembre-se de adicionar novas variáveis à tabela de problemas - não sobrescreva esse arquivo do *Behavior Recorder* - e preencha as células em branco na tabela de acordo. Para células desnecessárias, use o texto NA.

> Cuidado: Tenha cuidado para não sobrescrever sua tabela de problemas existente. Se você preencheu sua tabela de problemas, sobrescrevendo-a pelo comando **Create Problems Table** irá apagar o seu trabalho. Para contornar esse problema, adicione ou remova variáveis na tabela de problemas para refletir as variáveis presentes no modelo de grafo. Se você não tiver certeza de quais variáveis estão presentes, gere uma nova tabela de problemas com um nome diferente e compare-a com a original.