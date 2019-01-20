# Implantando o seu tutor

## Índice
1. [Implantando seu tutor](https://github.com/sisotani/CTAT/wiki/Implantando-o-seu-tutor#implantando-seu-tutor-1)
   1. [Executando tutores para testes locais](https://github.com/sisotani/CTAT/wiki/Implantando-o-seu-tutor#executando-tutores-para-testes-locais)
   2. [TutorShop, um LMS personalizado para tutores do CTAT](https://github.com/sisotani/CTAT/wiki/Implantando-o-seu-tutor#tutorshop-um-lms-personalizado-para-tutores-do-ctat)
      1. [Crie um arquivo .zip de pacote](https://github.com/sisotani/CTAT/wiki/Implantando-o-seu-tutor#crie-um-arquivo-zip-de-pacote)
      2. [Execute no TutorShop](https://github.com/sisotani/CTAT/wiki/Implantando-o-seu-tutor#execute-no-tutorshop)
   3. [Implantando em outros Sistema de Gestão da Aprendizagem (LMS)](https://github.com/sisotani/CTAT/wiki/Implantando-o-seu-tutor#implantando-em-outros-sistema-de-gest%C3%A3o-da-aprendizagem-lms)
      1. [SCORM (Moodle, Blackboard)](https://github.com/sisotani/CTAT/wiki/Implantando-o-seu-tutor#scorm-moodle-blackboard)
      2. [LTI](https://github.com/sisotani/CTAT/wiki/Implantando-o-seu-tutor#lti)
      3. [OLI](https://github.com/sisotani/CTAT/wiki/Implantando-o-seu-tutor#oli)
   4. [Implantação em servidores web (Apache ou outros)](https://github.com/sisotani/CTAT/wiki/Implantando-o-seu-tutor#implanta%C3%A7%C3%A3o-em-servidores-web-apache-ou-outros)

## Implantando seu tutor

Os tutores do CTAT podem ser implantados em uma variedade de ambientes, desde o site do projeto TutorShop até os Sistema de Gestão da Aprendizagem (LMSs), ou em seu próprio servidor web simples. Nosso objetivo é tornar a implantação o mais fácil e flexível possível. Seus tutores não serão muito úteis se você não conseguir colocá-los na frente de seus alunos!

Ao implantar seu tutor em um dos muitos sistema de gestão da aprendizagem existentes, você utiliza o mesmo arquivo **.html** criado com o *CTAT HTML Editor* (ou um arquivo criado manualmente). Você não precisa alterar seu arquivo de interface para especificar parâmetros de configuração; em vez disso, os parâmetros necessários são definidos no próprio LMS ou no próprio **LMS Package Wizard** do CTAT, dependendo do ambiente de implementação específico.

Por favor, considere os seguintes critérios se quiser implantar em um dos LMSs listados:
* Sempre use uma fonte "https" para arquivos externos, por exemplo arquivos .css e .js não fornecidos com o seu tutor. Por exemplo  `<https://cdn.ctat.cs.cmu.edu/releases/latest/ctat.min.js>` é um URL válido para usar, mas  `<http://cdn.ctat.cs.cmu.edu/releases/latest/ctat.min.js>` pode não funcionar em todos os ambientes.
* Se você tiver adicionado parâmetros de configuração (como parâmetros de criação de log e o nome do arquivo BRD) em seu arquivo html, eles poderão ser sobrescritos pelo LMS. Por exemplo, se você tiver o parâmetro **question_file** definido no seu arquivo .html, ele é usado somente quando você executa seu tutor através de seu próprio servidor web. Em todos os outros casos, o nome do arquivo BRD será fornecido pelo LMS.

### Executando tutores para testes locais

Na maioria das vezes, você desejará uma maneira rápida e fácil de testar seu tutor e ter uma ideia de como ele se comporta quando implantado em um servidor ou sistema de gestão da aprendizagem (LMS). Uma maneira muito rápida e fácil de fazer isso é executar uma instância do servidor da web do nó por meio de Javascript. Siga os passos abaixo para começar:

1. Crie um novo diretório onde você possa testar seu tutor.
2. Mude para este diretório e crie uma subpasta chamada 'content', que é onde você pode colocar seus arquivos do tutor no estado em que se encontra.
3. Em seu diretório de teste, crie um arquivo javascript chamado: server.js. Nesse arquivo, cole o seguinte código:

```
const http = require('http');

const hostname = '127.0.0.1';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
});

server.listen(port, hostname, () => {
  console.log(`Node test server running at http://${hostname}:${port}/`);
});
 ```

4. Agora crie um arquivo chamado run.sh e cole o conteúdo abaixo nele (você também pode executá-lo diretamente a partir da linha de comando)

`http-server`

Execute o script e você poderá acessar o URL abaixo para ver seu tutor:

`http://localhost:3000/content`

### TutorShop, um LMS personalizado para tutores do CTAT

O TutorShop foi concebido para apoiar a implantação de tutores do CTAT. Você pode fazer o upload de um arquivo .zip contendo sua interface, gráficos e outros recursos necessários para o seu tutor, definir alguns parâmetros de configuração no TutorShop e testar seus tutores.

Para implantar em um site do TutorShop, você precisará de uma conta de "content developer” (desenvolvedor de conteúdo). 

Se você não tiver uma conta, você pode solicitar uma:

1. Abra o site do [TutorShop](https://tutorshop.web.cmu.edu/).
2. Clique no botão **Contact Us**.
3. No formulário de contato, escolha em **Message Type** a opção "I'd like a developer account" .
4. Preencha os campos restantes conforme apropriado. No campo **Message**, certifique-se de fornecer informações descrevendo o uso pretendido do TutorShop.

#### Crie um arquivo .zip de pacote

Antes de enviar seu tutor para o TutorShop, você precisa agrupar todos os arquivos do seu tutor em um arquivo .zip. O TutorShop espera que os arquivos sejam organizados com a seguinte estrutura de diretórios:

```
<package-name>\
  FinalBRDs\
  HTML\
    Assets\
```

Essa é a mesma estrutura de diretório que o *CTAT HTML Editor* usa por padrão.

Para agrupar seu tutor com o *CTAT HTML Editor*:

1. Primeiro, verifique se você salvou a interface do aluno no pacote e no seu arquivos .brd (criados no CTAT) para a subpasta *FinalBRDs* do pacote .
2. Então, no *CTAT HTML Editor*, escolha **File > Download Package**. Clique na pasta do pacote que você deseja baixar e clique em OK. Isto irá baixar um arquivo .zip nomeado para o seu pacote ("MyTutor.zip", por exemplo) para a pasta padrão de downloads do seu navegador (ou solicitar uma pasta de destino, dependendo das configurações do navegador).

#### Execute no TutorShop

Depois de ter uma conta no TutorShop e um arquivo .zip do pacote, você pode implantá-lo no TutorShop .

Para implantar o pacote no LMS do TutorShop:

1. Entre no TutorShop, clique no menu **Packages**, e em seguida no botão **Import Packages** no canto inferior direito; espere um pouco para o TutorShop revisar sua lista de pacotes.
2. Depois de uma pausa, você verá uma tela dividida. Dependendo do acesso que você recebeu, você verá
   * Uma árvore de pastas (com a raiz **AllTutors**) acima e uma lista de pacotes abaixo (se você tiver acesso ao SVN), ou
   * Uma árvore com uma pasta acima para o projeto a que você tem acesso e uma lista de pacotes abaixo para esse projeto, ou
   * Nenhuma pasta acima e nenhum pacote abaixo.
3. Role até o final da página, clique no botão **Load Zip** na parte inferior central e procure o arquivo .zip do seu pacote. O TutorShop criará um pacote com o nome da pasta dentro do seu arquivo .zip (por exemplo, "MyTutor"). Se você estiver revisando um pacote existente, o TutorShop apenas substituirá seus arquivos.
4. Encontre e clique no seu pacote na lista; observe a caixa de pesquisa no canto superior direito.
5. Na tela de detalhes do seu pacote (por exemplo, intitulado "Package: MyTutor"), primeiro escolha a aba **Problems** e defina os problemas em seu pacote. Para o TutorShop , um *problem* é um emparelhamento de uma interface de aluno (arquivo .html) com um gráfico de comportamento (arquivo .brd). Dentro de um pacote, qualquer pareamento é possível; muitas vezes muitos arquivos .brd são emparelhados com uma única interface de estudante. Todos os problemas em um pacote podem compartilhar quaisquer arquivos adicionais, como imagens e outros encontrados na subpasta HTML/Assets .

   > Nota : Ao selecionar uma interface de aluno, certifique-se de selecionar o arquivo **.html **, e não o arquivo **.ed.html**.

6. Na aba **Problem Sets**, defina um *problem set*, que é um grupo de problemas sequenciados por um mecanismo de loop externo (pode ser aleatório, uma ordem fixa, adaptável ou personalizada). Todos os *problems* em um *problem set* devem estar em um único pacote.

   > Nota : Alguns ou todos os *problems* definidos no passo anterior devem ser adicionados à guia **Problems** no *problem set*.

Teste o seu problema clicando no botão verde "play" (ícone triangular) abaixo de**Actions**, na guia *Problem Sets*.

### Implantando em outros Sistema de Gestão da Aprendizagem (LMS)

Os tutores podem ser implantados em qualquer LMS compatível com os padrões SCORM 1.2 ou Learning Tools Interoperability (LTI). Eles também podem ser implantados em cursos Open Learning Initiative (OLI) ou OpenEdX. Encorajamos você a usar o recurso *Export* (exportar) disponível no CTAT para esses LMSs. Selecionando no menu do CTAT **File > Export...** iniciará o *LMS Package Wizard*, que o guiará pelo processo de empacotamento do seu tutor para um LMS específico.

![Figura]( https://camo.githubusercontent.com/b1876cedd5ec46d9dfbf18ac035042be2fd1c9e8/687474703a2f2f637461742e706163742e63732e636d752e6564752f696d616765732f77696b692f6c6d732d7061636b6167652d77697a6172642e706e67)

> Nota: Um pacote criado com *LMS Package Wizard* contém uma interface de aluno e um arquivo BRD. Se você tiver mais de um arquivo BRD para a interface do aluno, precisará criar um pacote separado para cada um.

Por favor, consulte as notas específicas da plataforma abaixo para qualquer informação que irá ajudá-lo quando você tiver produzido um pacote LMS com o assistente.

#### SCORM (Moodle, Blackboard)

O CTAT atualmente suporta o SCORM 1.2, que é compatível com a maioria das plataformas que suportam pacotes SCORM. Testamos nosso código no Moodle e Blackboard, e esperamos que qualquer outro sistema que suporte o SCORM se comporte de maneira semelhante.

Para criar um pacote de um único tutor para um LMS compatível com SCORM, como o Moodle:

1. No CTAT, escolha no menu **File > Export** e clique em **Next** na caixa de diálogo do *LMS Package Wizard*.
2. Na segunda página de diálogo, escolha o *Tutor Type* como “HTML5 Tutor”, especifique o arquivo BRD e o arquivo HTML do seu problema (o **.html**, não o **.ed.html**), e escolha como o **Tutor Engine** a opção "Built-inJavascript Tracer". Opcional: Ative o log se desejado e especifique um **URL do DataShop** (`https://pslc-qa.andrew.cmu.edu/log/server` funciona para testes, mas não para produção) e defina o **Dataset Name** (nome do conjunto de dados) que é descritivo do seu tutor ou estudo de pesquisa; não deixe o nome gerado por padrão. Clique em **Next**.
3. Na terceira página da caixa de diálogo, liste todos os arquivos que fazem parte do seu tutor que não sejam BRD e HTML. Geralmente são CSS, JS e arquivos de imagem que, por convenção, estão no subdiretório *HTML/Assets* do seu tutor; você pode simplesmente adicionar o diretório inteiro. Clique em **Next**.
4. Na quarta página da caixa de diálogo, escolha a opção "SCORM" e clique em **Next**.
5. Na quinta página da caixa de diálogo, insira uma descrição e um nome para o arquivo ZIP de saída.

Importe o arquivo .ZIP para o seu LMS. Por exemplo, se você estiver implantando no Moodle, navegue até o curso e tópico corretos. Escolha do menu **Administration > SCORM package administration > Edit settings**. Arraste o ZIP para o painel *Package* e clique em um dos botões *Save* na parte inferior.

* Para mais informações sobre o Blackboard, consulte [esta página](https://help.blackboard.com/Learn/Instructor).
* Para o Moodle, consulte a seguinte [documentação](https://docs.moodle.org/30/en/SCORM_FAQ).

#### LTI

O CTAT suporta **Interoperabilidade das Ferramentas de Aprendizado (LTI)**, permitindo que tutores hospedados em TutorShop possam ser usados em um LMS que também suporta LTI. TutorShop é um *LTI Tool Provider* (fornecedor de ferramentas LTI) e o OpenEdX, por exemplo é um *LTI Consumer*. Leia [Interoperabilidade de Ferramentas de Aprendizado](https://en.wikipedia.org/wiki/Learning_Tools_Interoperability) para mais informações sobre o padrão LTI. Veja a seção [TutorShop, um LMS personalizado para tutores do CTAT](https://github.com/sisotani/CTAT/wiki/Implantando-seu-tutor#tutorshop-um-lms-personalizado-para-tutores-do-ctat) para obter instruções sobre como implantar tutores do CTAT no TutorShop .

> Nota: Os nomes das opções disponíveis podem variar um pouco dependendo da versão do edX que você está usando.

1. No TutorShop , adicione ou gere uma senha/pares de chaves de consumidor na página de configuração de uma *school* no TutorShop. Você precisará deste par de valores ao configurar seu curso no *Open edX*. Se você não tiver acesso à página *School* no TutorShop, precisará pedir a um administrador para fazer isso por você.
2. No site do *Open edX Studio*:
   1. Clique em um curso e vá para o menu **Settings** e selecione a opção **Advanced Options**.
   2. Em **Advanced Options** primeiro você precisa adicionar "lti" à lista de módulos avançados. (Nas versões mais recentes, "lti" foi substituído por "lti_consumer".)
   3. O passaporte LTI precisa ser adicionado como uma string à lista **LTI Passports**. Insira os valores de senha e chave do consumidor (da página de configuração de uma *school* do TutorShop) no seguinte formato: `"{ lti_id }: { client_key }: { client_secret }"`.
      > Dica: Um bom valor para o identificador *lti_id* é "CTAT". Portanto, um exemplo de string de passaporte pode ser semelhante a "CTAT : Test _LTI_k9PelM05g91: Syqms3XcPuy7HpK41Gb279uWmQJ9O05Gka7bn". Note que a string deve estar entre aspas.
  4. Selecione na seção **Add New Component** a opção **Advanced**, escolha "LTI" (ou "LTI Consumer") na lista e clique em *Edit* para chegar ao diálogo de opções.
  5. Na unidade LTI que está sendo adicionada ao curso, digite o *lti_id* e adicione o **URL de LTI** no seguinte formato: `https://tutorshop.web.cmu.edu/run_lti_problem_set/{package_name}/{problem_set_name}`.
     > Dica : o **URL de LTI** pode ser copiado do campo **LTI Launch URL** na página de configurações no TutorShop do seu *problem set*. Por exemplo, dado o nome do pacote de "MyTutor" e o nome de *problem set* de "Two Problems", o URL seria `"https://tutorshop.web.cmu.edu/run_lti_problem_set/MyTutor/Two%20Problems"`.

Note que o passaporte LTI é armazenado nas configurações do curso. O ID do LTI atua como um identificador do passaporte, permitindo que você apenas use o identificador em cada unidade LTI para que você não tenha que colocar a chave do consumidor e a senha em cada unidade do curso.

O *Open edX* possui várias configurações úteis para a unidade LTI que podem ser de interesse para a execução de tutores no CTAT. Por exemplo:

* a opção **Open in New Page** determina se o tutor é aberto em uma nova página.
* a opção **Scored** determina se a ferramenta LTI (por exemplo, TutorShop) envia as pontuações de volta ao LMS.

#### OLI

O [Open Learning Initiative (OLI)](https://oli.cmu.edu/) fornece uma plataforma para cursos online. A integração com o OLI pode ser bastante elaborada se você começar de um novo currículo. A documentação para este processo é, portanto, bastante substancial. Para obter informações sobre como importar o pacote do tutor gerado, consulte a [documentação oficial de implantação OLI](https://docs.google.com/document/d/12TFKL_atZnD___E0mRrGmK1RASxYm9LN6hQR0iOI7Uo/edit).

A importação de tutores do CTAT para OLI inicia exatamente da mesma maneira que todos os outros sistema de gestão da aprendizagem e, portanto, você pode usar as etapas no assistente de pacote LMS do CTAT (mostrado acima) para produzir um arquivo ZIP pronto para OLI. Depois de ter este zip, você terá que passar por várias etapas específicas do OLI para fazer o upload e integrar seu pacote de tutor gerado. Os passos abaixo são um guia aproximado; algumas etapas adicionais podem ser necessárias, nas quais você pode precisar entrar em contato com a equipe do OLI.

1. Primeiro, confira o pacote de conteúdo gerado para você pela equipe do OLI. Sob solicitação, eles fornecerão um pacote de modelo que consiste em várias pastas e arquivos necessários para criar um pacote de conteúdo.
Digamos que seu pacote se chame 'ctat_demo', então seria necessário usar o SVN para fazer o check-out de uma cópia local, emitindo o seguinte comando em um shell de linha de comando: 
`svn checkout https://svn.oli.cmu.edu/svn/content/oli/experimental/branches/ctat_demo`. Você também pode fazer isso através de uma ferramenta SVN baseada em GUI, como oTortoiseSVN ou o SmartSVN.
2. Depois de ter o seu pacote de conteúdo 'vazio' em check-out local, você deve ter uma pasta que contenha os seguintes arquivos:

```
content [directory]
organizations [directory]
others [directory]
tools [directory]
build.xml
log4j.properties
log4j.properties.sample
 ```

3. Remova todo o conteúdo que você vê listado acima para ter um diretório limpo e apenas uma subpasta chamada **.svn**.
4. Pegue o arquivo ZIP gerado pelo *Export Wizard* e descompacte seu conteúdo sobre as versões que você vê acima. Nosso ZIP contém essencialmente a mesma estrutura e conteúdo, mas modificado para executar seu tutor.
5. Usando o SVN, adicione todo o novo conteúdo ao repositório. A maioria dos aplicativos SVN permite encontrar todos os arquivos não versionados e adicioná-los todos de uma vez.
6. Confirme todas as alterações no repositório para certificar-se de que seu novo pacote de tutores esteja agora no servidor do OLI.
7. Faça o login no servidor OLI com a conta ssh fornecida pela equipe do OLI.
8. Faça o download do tutor que acabou de confirmar executando exatamente o mesmo comando SVN para verificar seu trabalho mais recente no servidor, por exemplo, se estivéssemos usando o pacote de conteúdo *ctat_demo*, executaríamos novamente: 
`svn checkout https://svn.oli.cmu.edu/svn/content/oli/experimental/branches/ctat_demo`.
9. Navegue até a pasta *ctat_demo* e emita os seguintes comandos, eles irão verificar, compilar e implementar o tutor para o servidor web OLI: 

```
ant clean
ant
./tools/oli/deploy.sh
```

10. Agora você pode efetuar login no servidor web OLI e adicionar seu tutor a qualquer curso, encontrando-o no navegador de currículo.

### Implantação em servidores web (Apache ou outros)

Na maioria das vezes você vai querer usar um LMS para executar o seu tutor porque oferece notas e melhor acompanhamento do aluno. Para aqueles que querem executar tutores em seu próprio site (ou apenas testar os tutores antes de implementar em um LMS), você precisará instalar um servidor web como o [Servidor HTTP Apache](https://httpd.apache.org/).

Para tutores implantados em um servidor da web, você precisa definir os parâmetros de configuração que controlam o comportamento do tutor. **Pelo menos** você deve definir o parâmetro **question_file**, que especifica o arquivo BRD a ser usado para o problema atual. Observe que o caminho para o arquivo .brd está relacionado com o diretório que contém o arquivo .html para sua interface do tutor. Veja a documentação dos parâmetros de configuração disponíveis em Configurações de Tutores](https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics#tutor-configuration).

> Dica: Muitos dos parâmetros de configuração possuem valores padrão definidos; se o valor padrão for o desejado, você não precisa definir o parâmetro explicitamente.

Existem duas maneiras de definir os parâmetros de configuração para seus tutores.

1. Especifique os parâmetros de configuração no URL da interface em HTML, como uma string de consulta. Por exemplo, se você quiser testar um problema específico para seu tutor, digite um URL como o seguinte no seu navegador:
`http: \\ localhost \ MyTutors \ studentInterface.html? question_file = .. /FinalBRDs/problem1.brd`
Como alternativa, você pode criar uma página da web simples com links que incluam uma string de consulta diferente para cada problema:

```
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
<head>
  <title>Factors Problems</title>
  <meta http-equiv="content-type" content="text/html; charset=utf-8" />
</head>
<body><h1>Factors Problems</h1>
   <hr>
   <p>Complete each of the problems below:
      <ol>
         <li><a target="blank" href="HTML/factors.html?question_file=../FinalBRDs/balloons.brd">Balloons</a></li>
         <li><a target="blank" href="HTML/factors.html?question_file=../FinalBRDs/cookies.brd">Cookies</a></li>
      </ol>
   </p>
</body>
</html>
```

2. Especifique os parâmetros de configuração no arquivo HTML. Porém, fique atento: se você usar esse método e tiver vários arquivos BRD para a mesma interface do tutor, precisará de um arquivo .html separado para cada problema.

Se a interface do seu tutor estiver incorporada em outra página HTML, você poderá usar um `<iframe>` e definir os parâmetros de configuração no atributo `data-params`:

```
<html>
<head>
  <title>Cookie Tutor</title>
</head>
<body>
  <h3>Cookie Tutor</h3>
  <iframe id="tutor_iframe" src="HTML/factors.html" 
          data-params='{"question_file":"../FinalBRDs/cookies.brd","problem_name":"cookies"}'
          height="650px" width="100%" scrolling="yes" frameborder="1">
  </iframe>
</body>
</html>
```

Se a sua interface de tutor não é incorporada em outro arquivo HTML, você pode definir os parâmetros na interface diretamente com uma variável JavaScript e usá-la para inicializar o tutor com uma função `ctatOnload()`:

```
<script>
   var myVars =
   {
      question_file: "../FinalBRDs/balloons.brd",
      tutoring_service_communication: "javascript"
   };

   // The CTAT JavaScript code looks for a ctatOnload() function and
   // executes it automatically if it is defined in your tutor.
   function ctatOnload() {
     initTutor(myVars);
   }
</script>
```

Em geral, os parâmetros de configuração codificados diretamente na interface em HTML do tutor são o método menos flexível. Se você planeja implantar posteriormente seu tutor em um LMS, é necessário estar ciente de quais parâmetros são definidos a partir das referências de substituição do LMS definidos na interface.

Se você pretende hospedar seus tutores em seu próprio servidor web (em vez de implantá-los em um LMS) e desejar que seus tutores loguem no DataShop, será necessário definir os parâmetros de configuração para criação de um log e fornecer um valor exclusivo para o parâmetro **user_guid** para que você possa distinguir um aluno do outro. Dependendo de suas necessidades, você pode usar um único método de configuração de parâmetros ou uma combinação dos dois métodos. Por exemplo, você pode definir parâmetros que são sempre os mesmos para todos os alunos no arquivo *.html*, mas definir parâmetros específicos para cada aluno na string de consulta.

> Importante: Você deve executar seu tutor em um endereço no navegador que comece com **http://** ou **https://**. Você não pode executar um tutor clicando duas vezes no arquivo .html, pois o arquivo será aberto em um navegador com um URL como **file://tutor.html**. Isso causará um erro quando o tutor tentar carregar um arquivo BRD.