# Guia de início rápido 

## Índice

1. [Faça o download do CTAT Behavior Recorder](https://github.com/sisotani/CTAT/wiki/Guia-de-in%C3%ADcio-r%C3%A1pido#baixe-e-instale-o-aplicativo-ctat-behavior-recorder)
2. [Instalação e Inicialização](https://github.com/sisotani/CTAT/wiki/Guia-de-in%C3%ADcio-r%C3%A1pido#instala%C3%A7%C3%A3o-e-inicializa%C3%A7%C3%A3o)
3. [Carregando o CTAT HTML Editor](https://github.com/sisotani/CTAT/wiki/Guia-de-in%C3%ADcio-r%C3%A1pido#carregando-o-ctat-html-editor)
4. [Criando seu primeiro tutor](https://github.com/sisotani/CTAT/wiki/Guia-de-in%C3%ADcio-r%C3%A1pido#criando-seu-primeiro-tutor)
5. [Adicionando arquivos, recursos e mais tutores ao seu pacote](https://github.com/sisotani/CTAT/wiki/Guia-de-in%C3%ADcio-r%C3%A1pido#adicionando-arquivos-recursos-e-mais-tutores-ao-seu-pacote)
6. [Exportando seu pacote para implantação](https://github.com/sisotani/CTAT/wiki/Guia-de-in%C3%ADcio-r%C3%A1pido#exportando-seu-pacote-para-implanta%C3%A7%C3%A3o)
7. [Requisitos](https://github.com/sisotani/CTAT/wiki/Guia-de-in%C3%ADcio-r%C3%A1pido#requisitos)

![](https://github.com/CMUCTAT/CTAT/wiki/images/ctat-overview.png)

Esta página fornece instruções para configurar e usar o **Cognitive Tutor Authoring Tools (CTAT)** e o **CTAT HTML Editor** para criar um tipo de sistema de tutoria inteligente chamado de **exemple-tracing tutor** (tutor rastreador de padrões). Um tutor rastreador de padrões construído com o CTAT tem pelo menos duas partes:

- uma interface para o estudante (um arquivo .html), que pode ser criada usando ações de arrastar e soltar no site do CTAT HTML Editor;
- arquivo de um grafo de comportamento (.brd), que pode ser criado através da demonstração de comportamento do tutor assim que for instalado o aplicativo CTAT Behavior Recorder e desenvolvida a interface do usuário.

## Baixe e instale o aplicativo CTAT Behavior Recorder

Faça o download do pacote de instalação do CTAT 4.3.0 apropriado para sua máquina:

- **Windows 7 e superior:** [CTAT_windows_4_3_0.exe]( http://ctat.pact.cs.cmu.edu/downloads/release43/CTAT_windows_4_3_0.exe)
- **Mac OS X:** [CTAT_macos_4_3_0.dmg](http://ctat.pact.cs.cmu.edu/downloads/release43/CTAT_macos_4_3_0.dmg)
- **Linux:** [CTAT_unix_4_3_0.sh.gz](http://ctat.pact.cs.cmu.edu/downloads/release43/CTAT_unix_4_3_0.sh.gz)

## Instalação e Inicialização

Você precisa fazer essas etapas uma única vez.

### Instalar e configurar seu aplicativo de nuvem

1. Instale o aplicativo do Google Drive ou Dropbox. Crie uma conta no site da nuvem escolhida, se você não tiver uma.
2. Configure o aplicativo:
   - No aplicativo do Google Drive, crie uma pasta com o nome **CTAT** no nível raiz da sua pasta sincronizada do Google Drive, ou
   - No aplicativo do Dropbox, crie uma pasta chamada **CTAT** no diretório **Aplicativos** da sua pasta sincronizada do Dropbox.
3. Faça o aplicativo sincronizar a pasta recém-criada **CTAT** com a pasta **CTAT** na sua unidade local. 
> Nota: É possível sincronizar apenas certas pastas da nuvem para a sua máquina local. Leia [Fazer o backup e sincronizar os arquivos com o Google Drive](https://support.google.com/drive/answer/2374987?hl=pt-BR&ref_topic=6069785&visit_id=636809052345575930-604651353&rd=1) para Google Drive ou [Como usar a sincronização seletiva](https://www.dropbox.com/help/syncing-uploads/selective-sync-overview) para o Dropbox.

### Instale e configure o Authoring Tools

1. Instale o CTAT executando o instalador apropriado para sua máquina.
   - **Macintosh OSX:** Para executar o instalador, localize-o no Finder, pressione a tecla Control, clique no ícone do aplicativo e escolha Abrir no menu pop-up. 
     > Nota: Se você tentar executar clicando duas vezes no ícone do aplicativo, uma mensagem será exibida informando que é de um "desenvolvedor não identificado", pois o instalador está assinado com um certificado não fornecido pela Apple.
   - **Windows:** Para executar o instalador, localize-o no Windows Explorer e clique duas vezes no executável. Se você estiver usando o Windows 10, quando clicar duas vezes no instalador, uma mensagem de aviso será exibida. Para instalar, clique em Mais informações e escolha Executar mesmo assim. Caso o instalador abra uma janela com a seguinte mensagem: *"The installj wizard could no find a Java(TM) Runtime Environment on your system..."* significa que você não possui os requisitos de sistema para instalação. Por favor, siga até o fim da página e leia a seção **Requisitos de Sistema**.
2. Execute o **CTAT for HTML and Flash**. Quando surgir a solicitação para selecionar um *CTAT Workspace* (espaço de trabalho), escolha a pasta sincronizada **CTAT** que você criou para o seu aplicativo de nuvem. Ou, se você já instalou o CTAT, pode alterar o *CTAT Workspace* selecionando **Tools >  CTAT Preferences** no menu do Authoring Tools. (Note que não é necessário que você defina o seu Workspace para a pasta sincronizada CTAT, mas a maioria dos usuários acha esta dica útil.)

## Carregando o CTAT HTML Editor

> Nota: Quando você abrir o CTAT HTML Editor, é preciso garantir que os pop-ups não estejam bloqueados, pois as ferramentas dependem do armazenamento em nuvem para carregar e salvar os projetos de tutores. Depois de efetuar login na sua conta de armazenamento em nuvem, talvez seja necessário atualizar a página do navegador para que o HTML Editor se conecte. Depois de ver "Successfully connected” (conectado com sucesso) na barra de status do editor (canto inferior esquerdo), você poderá salvar arquivos.

![](https://github.com/CMUCTAT/CTAT/wiki/images/popup-blocked.png)

1. No seu navegador, abra o [CTAT HTML Editor](https://cdn.ctat.cs.cmu.edu/html-editor/editor.html) em uma nova guia ou janela.
2. Na página do editor, escolha Google Drive ou Dropbox, e faça o login se solicitado.
3. Crie um pacote para o seu tutor, clicando no menu **File >  New Package**. No prompt, insira um nome significativo para o seu pacote, por exemplo “MyFractionAddition". Um pacote é uma pasta com um layout específico que armazenará todos os arquivos HTML, arquivos do grafo de comportamento e outros ativos (como imagens) para um ou mais tutores. A pasta do pacote será criada como uma subpasta da sua pasta **CTAT**.

## Criando seu primeiro tutor

Geralmente um tutor exige a criação de uma interface e de um grafo de comportamento que capture o comportamento na solução de problemas. A seguir estão os passos mínimos para cada um.

1. No editor de HTML, crie a interface de estudante com pelo menos um Hint Widget (ferramentas para configuração de dicas) e um outro componente do CTAT. Use o painel à direita **Properties** para definir a identificação (ID) do componente, utilizando um nome significativo para seu tutor ("problemStatement", "givenAddend1", etc.).  

> Nota: É importante que você nomeie seus componentes com nomes significativos antes de criar um grafo de comportamento (em vez de aceitar os nomes padrão que o editor atribui), pois os valores de ID serão usados nele. Se você alterar os nomes posteriormente na interface, também terá que alterá-los nos grafos de comportamento.

2. No editor, escolha **File >  Save** para salvá-la no pacote que você criou anteriormente.
   1. Selecione o nome do seu pacote na lista suspensa na janela **Save to Package**. 
   2. Digite um nome para sua interface no campo **Interface Name** (nome da interface) e clique em OK.

      - O arquivo de interface será salvo na subpasta HTML da pasta do pacote.

      > Note que existem dois arquivos *.html*: um chamado interfaceName.ed.html e o outro interfaceName.html. O primeiro contém informações extras que o editor precisa para permitir que você continue a editar mais tarde; o segundo não possui esses adicionais e é adequado para uso fora do editor.

      - Um arquivo CSS (Cascading Style Sheet) chamado interfaceName-styles.css é salvo na pasta HTML/Assets do seu pacote. Este arquivo de folha de estilo contém informações sobre as fontes, bordas e outros atributos visuais definidos para os componentes na sua interface.

3. Enquanto **CTAT for HTML and Flash** está sendo executado com foco em uma guia *Graph* em branco, escolha **View > Launch** no editor. (Você também pode clicar no ícone **Launch Interface** na parte superior direita da barra do editor.) A interface de estudante aparecerá em sua própria janela "Student Interface" e um indicador na guia CTAT deverá mudar de preto para verde quando a interface for conectada.

4. Na interface da janela *Student Interface*, insira os valores fornecidos pelo seu problema (os campos que devem ser preenchidos antes do aluno começar) nos componentes adequados do CTAT. Por exemplo, se você estivesse criando uma interface para adição de frações, você digitaria o numerador e o denominador das duas frações a serem adicionadas para esse problema.

5. No CTAT, escolha **Graph > Create Start State** e nomeie o problema. Você deve ver um **start state** (estado inicial) criado no painel do grafo e o **Author Mode** (modo autor) do CTAT mudar para Demonstrate. O "estado inicial" contém os valores fornecidos para este problema.

6. Demonstrar uma solução inserindo etapas na interface. No CTAT, você deve ver seus passos registrados na aba do grafo.

7. No CTAT, salve seu grafo na subpasta FinalBRDs do mesmo pacote.

   > Nota: Lembre-se de que no CTAT você deve sempre salvar os arquivos .brd na pasta FinalBRDs. No editor de HTML, basta apenas especificar o nome do pacote em vez da pasta HTML.

8. Você pode fechar a interface, reiniciá-la e demonstrar mais etapas. Antes de adicionar mais etapas, clique no estado do grafo onde as novas etapas devem ser vinculadas. (Observe que quando você clica em um estado, a interface do tutor pula para esse estado.)

9. O último passo que você deve demonstrar é o passo Done (ou seja, clique no botão Done na sua interface).

10. Para ver um comportamento mínimo do tutor no CTAT, defina o Author Mode (modo autor) como **Test Tutor** (no topo da janela do CTAT). Clique no *start state* (o primeiro nó do seu gráfico). Vá para a interface do tutor e entre nas etapas corretas e incorretas da solução clique no Hint Button (botão de dica) e em Done (concluído) quando terminar.

11. Para criar dicas mais interessantes, clique com o botão direito do mouse (Windows) ou clique com a tecla Ctrl pressionada (Mac) em um dos rótulos verdes nos links do gráfico e selecione "Edit Hint and Sucess Messages..” (Editar dicas e mensagens de êxito) no menu pop-up. Cada etapa pode ter vários níveis de dicas.

Usando o editor, você pode modificar um arquivo de interface de estudante quantas vezes desejar. Você encontrará suas interfaces de estudante com a extensão **.ed.html** na subpasta HTML do seu pacote; escolha-os para editar uma interface existente. Os arquivos **.ed.html** do editor incluem informações extras que o editor precisa para permitir que você retome a edição. Sempre que você salvar, o editor cria um equivalente **.html**, apropriado para uso na web (ou para iniciar sua interface a partir do CTAT Authoring Tools).

Fora do editor, você pode editar esse arquivo **.html**. Mas, uma vez que você mude o **.html**, essas mudanças não serão visíveis para o editor. Pode ser interessante pensar no editor como um meio de montar e aperfeiçoar rapidamente uma interface de estudante. Se você quiser recursos HTML mais sofisticados, como layouts flexíveis que são redimensionados para diferentes formatos de tela, convém alternar para editar manualmente os arquivos .html de saída.

## Adicionando arquivos, recursos e mais tutores ao seu pacote

Você pode ter qualquer número de arquivos **.html** e **.brd**em um pacote, e pode emparelhá-los conforme desejar para criar problemas. Uma interface geralmente possui um conjunto de arquivos .brd que a acompanham e cada .brd define um problema diferente para resolver usando essa interface.

Se seus tutores precisarem de outros arquivos, como imagens, folhas de estilo CSS ou outros arquivos JavaScript, use o menu **Insert** para especificar onde eles estão.
- Se você criou novas imagens ou outros arquivos para seu tutor, recomendamos primeiro salvá-los na subpasta HTML / Assets do seu pacote e inseri-los a partir daí.
- Se você carregar arquivos de outro local no armazenamento em nuvem, eles serão copiados para a subpasta HTML / Assets do pacote.
- Se você especificar um URL, uma referência (como <img>) será adicionado ao seu arquivo HTML. O arquivo referenciado pelo URL não será copiado para a subpasta HTML / Assets do pacote.
- Se você modificar um arquivo (como uma folha de estilo CSS), você precisará inseri-lo novamente no arquivo de editor, a fim de ver as alterações feitas no editor.

## Exportando seu pacote para implantação

Exporte seu pacote para um arquivo .zip clicando em **File > Download Package**. Você pode então implantar o pacote em um Learner Management System (LMS), como o TutorShop. Leia [Implantando seu tutor](https://github.com/sisotani/CTAT/wiki/Implantando-o-seu-tutor) para mais informações.

## Requisitos

### Requisitos do CTAT

O Cognitive Tutor Authoring Tools é um aplicativo que você baixa e instala no seu computador.

#### Requisitos de sistema:

* Windows 7 e superior ou Mac OS X 10.7.3 (Lion) e superior.
* O instalador do CTAT e do Authoring Tools requer o Java Runtime Environment (JRE) versão 1.7 (também conhecido como Java 7) ou superior. Caso durante a instalação do CTAT uma janela similar a da figura abaixo apareça, significa que você não tem o Java instalado na sua máquina e precisará instalá-lo. 

<img src="https://user-images.githubusercontent.com/7190858/55834990-c47cb180-5b23-11e9-878a-5367749272aa.png" width="400">

Não tem certeza se você tem Java? Esta [página]( https://www.java.com/pt_BR/download/help/version_manual.xml) explica como verificar.

Se você não tem Java, abra [java.com](http://java.com) clique em **Download Gratuito do Java**, clique no botão **Concordar e Iniciar Download Gratuito**. Após a conclusão do download, encontre o arquivo baixado e clique duas vezes nele para instalar o Java.

#### Requisitos de Software:

* CTAT 4.2.0 ou posterior.
* Os tutores cognitivos do CTAT exigem um programa para editar as regras de produção em Jess. O CTAT fornece um plug-in de edição em Jess para o IDE Eclipse. O Eclipse é recomendado, embora não seja obrigatório.

Se você ainda não tem o Eclipse instalado, recomendamos usar o release Kepler (4.3) do [Eclipse IDE]( https://eclipse.org/downloads/packages/release/Kepler/SR2) (selecione "Eclipse IDE for Java Developers"). O Eclipse deve ser configurado de acordo com as instruções de configuração. Se você não tiver certeza se precisa do instalador de 32 bits ou do instalador de 64 bits, sugerimos usar a versão de 32 bits.

> No Mac OS X, o lançamento do Keplar do Eclipse IDE requer uma versão mais antiga do Java (Java 6). Você pode instalar o Java 6 e o release do Keplar ou instalar uma versão mais nova do Eclipse e instalar o plug-in extra conforme descrito nas [instruções de configuração](https://github.com/CMUCTAT/CTAT/wiki/Configuring-Eclipse-for-production-rule-editing) . Instruções para baixar e instalar o Java 6 estão disponíveis [aqui](https://support.apple.com/kb/DL1572?locale=pt_BR) no site da Apple.

### Requisitos do editor de HTML

O editor de HTML, que é executado em um navegador, requer armazenamento em nuvem para salvar as interfaces do tutor que você cria. Atualmente, o editor suporta o Google Drive e o Dropbox.

* Utilizar Google Chrome ou Firefox . O editor usa cookies do site, portanto, você precisa permitir isso no seu navegador. Para permitir cookies no Chrome, vá em **Configurações > Privacidade e segurança > Configurações de conteúdo...** e desmarque **Bloquear cookies de terceiros**. Nos Macs, as configurações estão em **Arquivo > Preferências**; clique em "Mostrar configurações avançadas ..." para ver as configurações de privacidade. 
  > Nota: o Internet Explorer não é suportado .
* Uma conta para acessar o Google Drive ou o Dropbox.
* O aplicativo do [Google Drive]( https://www.google.com/drive/download/) ou [Dropbox]( https://www.dropbox.com/install) para sincronizar pastas na nuvem com uma pasta local é recomendado, mas não estritamente necessário.

Uma pasta na nuvem é necessária porque o *CTAT HTML Editor* não pode ler ou gravar no disco local, como é frequente em programas executados em um navegador. O editor salva seus arquivos de interface na nuvem, que você pode acessar localmente depois que o aplicativo sincronizar seus arquivos. Razões para sincronizar a pasta da nuvem com uma pasta local (em vez de usar uma pasta na nuvem sem sincronizar) são:

- Ele ajuda a manter todos os arquivos para um determinado tutor juntos em um único lugar. Isso simplifica a implantação posterior do tutor.
- Você pode gostar de ter seus arquivos localmente, não apenas na nuvem. Depois de concluir a edição da sua interface, você pode abri-la no CTAT para trabalhar em gráficos para seu tutor.
- Você poderá executar sua cópia local da interface enquanto estiver off-line (embora não edite e salve). Dentro do CTAT, use o comando **File > Launch HTML Interface**.

> Nota: A edição off-line de interface usando o editor de HTML CTAT não é recomendada. Enquanto estiver desconectado, você não poderá salvar alterações na interface do seu tutor até que esteja on-line novamente. O CTAT HTML Editor requer uma conexão com a Internet para acessar o armazenamento em nuvem e outros arquivos hospedados no site.