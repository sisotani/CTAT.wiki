## Índice

1. [Introdução](https://github.com/sisotani/CTAT/wiki/Criando-uma-pergunta-de-m%C3%BAltipla-escolha#introdu%C3%A7%C3%A3o)
2. [Usando o *widget* de múltipla escolha](https://github.com/sisotani/CTAT/wiki/Criando-uma-pergunta-de-m%C3%BAltipla-escolha#usando-o-widget-de-m%C3%BAltipla-escolha)
3. [Criando seu próprio *widget* de múltipla escolha](https://github.com/sisotani/CTAT/wiki/Criando-uma-pergunta-de-m%C3%BAltipla-escolha#criando-seu-pr%C3%B3prio-widget-de-m%C3%BAltipla-escolha)

## Introdução

Com *CTAT HTML Editor* você pode criar um grupo de componentes para elaborar perguntas com várias respostas corretas. Você pode criar um grupo desta forma selecionando o widget **Multiple Choice** (múltipla escolha) da paleta *Components*, ou adicionando componentes manualmente e configurando-os para operarem juntos.

Antes de criar uma pergunta de múltipla escolha, você deve considerar os seguintes itens:

* O aluno deve selecionar mais de uma resposta? Se a resposta for "Não", use os botões padrão de opção (*radio buttons*). Se "Sim", use as caixas de seleção (*check boxes*).
* Cada escolha selecionada deve ser avaliada como correta ou incorreta quando o aluno fizer a seleção? Se a resposta for "Não", inclua um **Submit Button** (botão de submissão).

Normalmente, para perguntas de múltipla escolha com apenas uma resposta correta, é utilizado um grupo de *radio buttons* sem um botão de submissão. Por exemplo, se as opções da pergunta forem "Sim", "Não" e "Talvez", clicar na opção correta será avaliado como correto e desabilitará todas as opções.

No entanto, para perguntas que exigem mais de uma escolha para a resposta correta, normalmente é usado um grupo de caixas de seleção (*check boxes*) com um botão de submissão. Por exemplo, se as opções para a pergunta forem "Una", "Uno" e "Un", e as escolhas corretas forem "Una " e "Un", o aluno poderá selecioná-las e enviá-las ao mesmo tempo para ter sua resposta avaliada como correta.

## Usando o *widget* de múltipla escolha

O *widget* de múltipla escolha permite configurar um grupo de componentes usando caixas de seleção (*check boxes*) ou botões de opção (*radio buttons*).

## Criando seu próprio *widget* de múltipla escolha

Você pode seguir etapas seguintes para criar uma pergunta de múltipla escolha com mais de uma opção correta.

1. Adicione um *container* HTML à sua interface.
   > Nota : Se você definir um ID (identificador) para o *container* de seus componentes, certifique-se de não usar o nome do grupo.
2. Adicione um componente de campo de texto (*text field*) na parte superior do *container*. Nele estará contido o texto da questão.
3. Adicione duas ou mais caixas de seleção (*check boxes*) ao *container*. Para cada uma, defina os seguintes atributos no painel *Properties*:
   1. Definir um único **ID** (identificador) para cada caixa de seleção.
   2. Desmarque a opção **Tutored**.
   3. No atributo **Label**, defina o texto da resposta.
   4. Defina o mesmo *Group Name* para todas as caixas de seleção (por exemplo, "cbGroup").

![](https://camo.githubusercontent.com/8d0d63e04c208db2747b651a7be5eb4572aa0c3b/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6d616e75616c2d6d756c74692d63686f6963652e706e67)
##### Figura: Configurações para uma caixa de seleção de múltipla escolha

3. Adicione um botão de submissão abaixo das caixas de seleção. No painel *Properties*, defina os seguintes atributos para esse componente:
   1. Defina um **ID** (identificador) único (por exemplo, "submitCheck").
   2. Defina um **Label** (por exemplo, o rótulo "Enviar" ou "Verificar").
   3. Defina o **Target ID** utilizando o mesmo **Group Name** usado para as caixas de seleção.

![](https://camo.githubusercontent.com/e4efa5156bc7ab739560f8550a9dce8456928634/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6d616e75616c2d6d756c74692d63686f6963652d7375626d69742e706e67)
##### Figura: Configurações para um botão de submissão em uma questão de múltipla escolha.