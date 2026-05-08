````javascript
//Introdução ao node e NPM
//Neste modolo vamos conhecer o saas, o saas é um pré processador para o css; com ele podemos adicionar alguns recursos ao css; como: uso de variaveis, criação de funções e podemos dividir o codigo em diferentes arquivos, iremos estar utilizando o saas através do node js.
//instalação do node js :
//acesse o site: nodejs.org
//baixe a versão compativel com seu dispositivo, sendo a melhor versão a lts por ter suporte a logo prazo;
//depois de fazer a instalação por meio do instalador que você baixou
// acesse o terminal do seu computador
//vale ressaltar que o node js é uma ferramenta, não é uma linguagem de programação, no entanto é uma ferrmenta que conseguimos executar códigos javascript no servidor, na linha de comando e em aplicativos descktop;
//No terminal digite: 
//node(s eaparecer a versão do nodejs está tudo certo)
//console.log("olá nodeJs")se ee escrever, está tudo certo
//sendo que é no nodeJs que conseguimos instalar algumas ferramentas para o desenvolvimento frontend e vamos começar instalando um saas
//agora vamos sair deste trecho de código e vamos instalar outro  e para isso digitamos ctrl+c duas vezes;
//e depois de sairmos  dessa janela, digitamos:npm install -g sass
// comentario:npn é traduzido como:Node peckage mananger, ou seja o gerenciador de pacotes do node, -g, significa que é de uma forma global e depois o nome do pacote que é sass e assim precionamos enter e a instalação do saas irá iniciar 
//depois digite:cd:/ comentario:para ir até a pasta do projeto;
//depois: ls comentario: para acessar as pastas e os nossos arquivos
//caso de erro durante a instalação do sass, digite :
//1-Get-ExecutionPolicy
//2-Get-ExecutionPolicy -List
//3-Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine
//provavelmente com a execução desses três códigos o problema será resolvido se for autorização;
//no saas temos duas sintaxes, ou seja, dois tipos de arquivos, um é o saas e o outro é scss
//este que foi citado por ultimo ele é o mais proxímo do css, pois nele é possivel digitar o codigo como se tivesse no proprio css com as diferenças que o saas é a base desse arquivo e como o saas é um pré processador, tendo como tarefa transformar o conteúdo digitado no scss em um conteúdo css e fazemos isso atrave´s de linha de comando, abrimos primeiramente o terminal;
//para criar este arquivo, precisamos chamar o npm(npm init) 
//para fazer a instalação digitamos o seguinte codigo:
//vale ressaltar que já instalamos o saas de forma global e agora estamos instalando ele no escopo de nosso projeto e esse save-dev: quer dizer que essa depêndendia que é o saas é uma dependência de desenvolvimento;
//quando o nosso projeto estiver em execussão  em outra plataforma ela não é necessaria, e o npm i serve para complementação desse código 
//npm i --save-dev saas
//depois desse comando o node cria pra gente essa  pasta "node_modules", mas está pasta quando fazemos a importação para o github não deve estar no git pois ela é muito pesada, por isso devemos ignora-lá através do arquivo .gitignore que criamos dentro do nosso projeto e neste arquivos escrevemos o que queremos ignorar para que não seja importado para o github
//temos o "package.json" que foi criado quando iniciamos o npm init
//temos o "package-ock.json que irá gerenciar as dependências da nossa dependência, ou seja para que não aja uma divergência entre eu digitando esse projeto aqui e um outro dev, executando esse projeto, baixando a mesma dependência, esse package-lock é mantido, e devemoos comenta-lo para os ambientes de desenvolvimento fiquem uniformes, para executarmos o saas, dentro do package.json procuramos a sessão de scipt e escrevemos "saas":"saas", depois dos :, e com as "",
//com oterminl ainda aberto digitamos nele:
//npm run saas 
// e assim precisamos apenas apertar enter
//e assim executamos o saas no nosso projeto
//ele retornará varias informações, mas isso ocorre pois não especificamos um arquivo de entrada e um arquivo de saída;
//digitamos um novo codigo no terminal, na mesma janela em que estamos;
//agora no run sass iremos dizer quais são estes arquivos;
//npm run sass main.scss (este é o arquivo de entrada) e arquivo de saída é o main.css
//npm rum sass main.scss main.css
//quando digitamos esse código ele cria para  nós um arquivo.css e um outro que é um aruivo de mapeamento(.map)então lá no navegador, no devtools veremos isso, ao invés de dizer que que determinada regra css está na linha 2 do arquivo css, vai apontar para o arquivo scss, que de fato é o aruivo fote da regra
//neste projeto teremos uma pasta chamada source que é fonte em inglês, que é onde ficaram as fontes;
//build é onde estarão os arquivos finais que o site deverá chamar
//todos os arquivos presentes no buid  deverão ser criados  via automação
//Para não termos que especificar o arquivo toda vez no package.json especificamos dntro dele logo após o :"sass (gigitaremos..) source/main.scss build/main.css",

//este    "sass":"sass source/main.scss build/main.css --watch" --watch serve para não termos que digitar toda vez essa inicialização do sass;
//algo legal no sass é que podemos estar quebrando nossos arquivos de estilo em partes, ou seja em outros arquivos;
//em um exemplo, escrevemos o reset no scss, ele poderia estar em um outro arquivo em um esclusivo pra o reset em um exemplo faremos o reset de nosso scss neste arquivo e seu nome será reset.scss e no nosso arquivo em branco main.scss colocaremos @use'reset'; e isso nos trará o reset para a nossa página
//Podemos armazenar cores em variavéis e estar reaproveitndo as variaveis dos arquivos;
````