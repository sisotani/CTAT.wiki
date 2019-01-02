# Criando um quiz

Os tutores fornecem feedback para ensinar o aluno a resolver problemas. Por exemplo, os componentes da interface ficarão verdes ou vermelhos, respectivamente, quando o aluno inserir respostas corretas ou incorretas. Também, as mensagens de erro procuram dissipar equívocos comuns e as dicas dizem ao aluno o que fazer em seguida. Porém, às vezes, o propósito do tutor pode ser não ensinar, mas simplesmente avaliar o conhecimento do aluno. Você pode querer testar o que o aluno consegue fazer sem sugestões ou feedback.

Assim, além de tutores, O CTAT pode ser usado para criar um quiz. Na verdade, quase todos os tutores rastreadores de padrão podem ser usados como quiz, pré-teste ou pós-teste simplesmente mudando a política de feedback definida no grafo de um tutor, com a finalidade de suprimir o feedback.

## Crie um novo quiz

Para criar um quiz do início, é preciso produzir uma nova interface em HTML e um novo grafo de comportamento. O processo é essencialmente o mesmo da criação de um tutor no CTAT, com algumas pequenas diferenças:

- As interfaces não requerem um *Hint Button* (botão que fornece dicas) ou uma *Hint Window* (janela de texto que fornece o feedback ao aluno).
- Os grafos de comportamento só precisam de conexões para as etapas corretas.

Se você nunca criou uma interface em HTML no CTAT, poderá usar o **CTAT HTML Editor** para construir sua interface (ou você pode criar seu arquivo .html manualmente usando os componentes HTML do CTAT). As instruções para usar o editor de HTML podem ser encontradas [aqui](https://github.com/CMUCTAT/CTAT/wiki/CTAT-HTML-Editor). Se você nunca criou um grafo de comportamento antes, leia primeiro o artigo [Criando um tutor rastreador de padrões](https://github.com/ravilapieri/CTAT/wiki/Criando-um-tutor-rastreador-de-padr%C3%B5es).

## Crie uma nova interface em HTML

Você irá criar uma interface para um quiz da mesma maneira que uma interface para um tutor. Alguns componentes da interface, no entanto, são menos úteis em um quiz.

* É necessário um [CTATDoneButton](https://github.com/CMUCTAT/CTAT/wiki/CTATDoneButton) (botão para indicar a conclusão do problema) na interface.
* [CTATHintButton](https://github.com/CMUCTAT/CTAT/wiki/CTATHintButton) (botão para fornecer dicas) é opcional; se estiver incluído, será escondido do aluno.
* [CTATHintWindow](https://github.com/CMUCTAT/CTAT/wiki/CTATHintWindow) (janela de texto que fornece o feedback ao aluno) é opcional.
* [CTATSkillWindow](https://github.com/CMUCTAT/CTAT/wiki/CTATSkillWindow) (componente que exibe estimativas do tutor em relação ao domínio de habilidades do aluno no problema em questão) não é recomendado; se estiver incluído e o grafo definir habilidades, ele poderá fornecer pistas ao aluno de que suas respostas estão corretas ou incorretas.

## Crie um novo grafo de comportamento

Assim como é feito para tutores, você irá criar um grafo para ser usado em um quiz usando as mesmas etapas iniciais. Com CTAT em execução e sua interface conectada a uma nova guia **Graph**, crie um grafo para um quiz:

1. Inserindo os valores fornecidos pelo seu problema na interface para definir o *start state* (os campos devem ser preenchidos antes do aluno iniciar o quiz, se houver);
2. Criando um nó *start state* (estado inicial) em uma nova aba Graph no CTAT;
3. Demonstrando a entrada correta, incluindo a etapa de conclusão (*Done*) na interface.

Ao contrário dos tutores, não é necessário demonstrar etapas incorretas ou definir mensagens de dicas. Dependendo do problema, muitas vezes não há necessidade de demonstrar caminhos alternativos. Adicione *habilidades* às conexões de seu grafo, se quiser acompanhar o conhecimento do aluno sobre as etapas do problema.

* Os grafos para quiz geralmente contêm um único caminho que termina em uma etapa de conclusão (Done).
* Selecione uma política de feedback para impedir que o feedback seja dado ao aluno. A política de feedback pode ser definida para um grafo em **Graph > Feedback Policy**, no menu das ferramentas de criação. 
(Leia [Escolha uma política de feedback](https://github.com/CMUCTAT/CTAT/wiki/Creating-a-Quiz#choose-a-feedback-policy).)

![Figura: Interface de um quiz com política de feedback definida como **Hide All Feedback**.](https://camo.githubusercontent.com/b68ad9248efdbadd3ee96cbbd073299c7458c221/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6672616374696f6e2d6164646974696f6e2d7175697a2d637461742e706e67)
###### Interface de um quiz com política de feedback definida como **Hide All Feedback**.

## Escolha uma política de feedback

O CTAT suporta várias políticas de feedback. A política definida por padrão para todos os novos grafos é **Show All Feedback**. Existem três políticas de feedback que ocultam todo o feedback do aluno. Destas três, **Hide All Feedback** e **Hide feedback but require all steps** são usados com mais frequência em quiz e testes:

- **Hide All Feedback**: os grafos de comportamento que têm esse conjunto de políticas não exibem feedback para o aluno. Ocultar o feedback determina que: 
  - Mensagens de erro e mensagens de sucesso não sejam exibidas. 
  - Se a interface incluir um *CTATHintButton*, ele ficará oculto para que o aluno não possa solicitar dicas. 
  - Os componentes da interface não ficam verdes ou vermelhos com base na entrada do aluno. 
  - Os alunos podem inserir informações em qualquer ordem e podem alterar suas respostas quantas vezes quiserem; somente a resposta final é enviada como entrada do aluno quando o botão de conclusão (*Done*) é clicado. 
  - Usando **Hide All Feedback**, pode ser interessante solicitar ao aluno a confirmação de conclusão das respostas antes que elas sejam enviadas. Este prompt pode ser ativado a partir do menu **Graph > Confirm Done**.

![Figura: Solicite ao aluno que confirme a conclusão do problema.]( https://camo.githubusercontent.com/76796cfed3249dad6c599e02463bab8e8ba20364/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f7175697a2d636f6e6669726d2d646f6e652e706e67)
###### Figura: Solicite ao aluno que confirme a conclusão do problema.

- **Hide feedback but require all steps**: complementando o comportamento para **Hide All Feedback**, esta política também exige que o aluno forneça uma resposta a todas as perguntas antes de enviar. Se o aluno pressionar o botão de conclusão (Done) mas não tiver respondido a todas as perguntas, uma mensagem será exibida na janela de dica informando ao aluno que ele deve inserir um valor para cada pergunta. (Se a interface HTML não incluir uma janela de dica, essa mensagem será exibida em uma janela pop-up.)

- **Hide feedback but enforce constraints**: assim como **Hide All Feedback**, nenhum feedback será exibido. Porém, a ordem das etapas e o número de tentativas nas etapas são impostas.

### Para definir a política de feedback para um grafo de comportamento:

1. Abra o grafo de comportamento para o seu quiz no CTAT.
2. Selecione **Graph > Feedback Policy** na barra de menus do CTAT.

![Figura: Definindo uma política de feedback.]( https://camo.githubusercontent.com/3d41f9e062abb5a87ac668d83c04a1f80eca43cd/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f637461742d666565646261636b2d706f6c6963792e706e67)
###### Figura: Definindo uma política de feedback.

## Converta um tutor em um quiz

O CTAT permite converter um tutor em um quiz, tornando o feedback invisível para o aluno. Em um quiz, o sistema ainda determina (e registra) se cada resposta do aluno está certa ou errada, e ainda recalcula os níveis de habilidade internamente, mas suprime todas as indicações corretas / incorretas, mensagens de erro e dicas da interface do aluno.
O feedback de supressão é controlado definindo a **Feedback Policy** no grafo de comportamento do seu tutor. Se você não quiser alterar a política de feedback de um grafo existente que você usa como tutor:

- Você pode fazer uma cópia do grafo existente, nomeá-lo para indicar que é um quiz (por exemplo, problem1-quiz.brd) e definir a política de feedback para suprimir o feedback; ou
- Criar um novo grafo, demonstrando as respostas corretas e definindo a política de feedback. Você pode adicionar habilidades aos links, se desejar. Você não precisa demonstrar etapas incorretas ou definir mensagens de dicas.
Leia [Escolha uma política de feedback](https://github.com/CMUCTAT/CTAT/wiki/Creating-a-Quiz#choose-a-feedback-policy) para obter uma descrição das políticas de feedback e como configurá-las em seu grafo.