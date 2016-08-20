Representational State Transfer (REST),
É o nome dado à arquitetura da World Wide Web baseada em verbos para representar troca de dados entre um cliente e servidor.


Ele usa o protocolo HTTP (verbos, accept headers, códigos de estado HTTP, Content-Type) de forma explícita e representativa para se comunicar. URIs são usados para expor a estrutura do serviço. Utiliza uma notação comum para transferência de dados como XML ou JSON.
Não possui estado entre essas comunicações, ou seja, cada comunicação é independente e uniforme (padronizada) precisando passar toda informação necessária.
Ele deve facilitar o cache de conteúdo no cliente.
Deve ter clara definição do que faz parte do cliente e do servidor. O cliente não precisa saber como o servidor armazena dados, por exemplo. Assim cada implementação não depende da outra e se torna mais escalável.
Permite o uso em camadas também facilitando a escalabilidade, confiabilidade e segurança.
Frequentemente é criado com alguma forma de extensibilidade.

Utilizamos os verbos http para fazer o gerenciamento CRID de um recurso:

  HTTP GET - Leitura / Listagem / Busca
  HTTP POST - Criação de um novo recurso
  HTTP PUT/PATCH - Atualização de um recurso
  HTTP DELETE - Remoção de um recurso

Quando fazemos uma aplicação RESTful dizemos que ela utiliza a arquitetura REST para se comunicar entre os vários serviços disponibilziados no backend.


Existe uma definição de modelo de maturidade de API's REST:



Nível 0 - The swamp of pox (Pântano de XML)
Quando não existe nenhum mínimo de padrão, requisições são feitas de acordo com a necessidade atual.
Usa apenas um verbo HTTP para fazer a maioria das requisições. 
Por exemplo: 

  Para criar um produto:
  HTTP POST /produto
  {
        nome:"TV",
        valor:1000,00
  }

  retorna:
  HTTP/1.1 200 OK

  Para listar vários produtos:
  HTTP POST /listaProdutos
  

  retorna:
  HTTP/1.1 200 OK
  


  [{
      nome: "TV",
      valor: 1000,00
  },{
      nome: "Chromecast",
      valor: 299,00
  }];


Nível 1: Resources (recursos)
Quando a API Rest já possui um nível de separação por recusos. Quando as urls que apontam para um recurso.
Por exemplo:
  
  Listar todos produtos:
  HTTP POST /produto/listar

  retorna:
  HTTP/1.1 200 OK

  [{
      nome: "TV",
      valor: 1000,00
  },{
      nome: "Chromecast",
      valor: 299,00
  }];


  Listar Produto específico:
  HTTP POST /produto/1
  {
        nome:"TV",
        valor:1000,00
  }

  retorna:
  HTTP/1.1 200 OK


Nível 2 - HTTP VERBS (Verbos HTTP)
Quando a API REST possui nível de recursos e também usa métodos HTTP e respostas para indicar cada ação do CRUD e sua respectiva resposta.
Por Exemplo:
    
  Listar todos produtos:
  HTTP GET /produto

  retorna:
  HTTP/1.1 200 OK

  [{
      nome: "TV",
      valor: 1000,00
  },{
      nome: "Chromecast",
      valor: 299,00
  }];


  Listar Produto específico:
  HTTP GET /produto/1
  {
        nome:"TV",
        valor:1000,00
  }

  retorna:
  HTTP/1.1 200 OK

  Adiciona produto:
  HTTP POST /produto
  {
        nome:"TV",
        valor:1000,00
  }

   retorna:
  HTTP/1.1 201 Created


  Atualiza o produto 1:
  HTTP PUT /produto/1
  {
        nome:"TV",
        valor:1000,00
  }

   retorna:
  HTTP/1.1 200 OK


  Deleta o produto 1:
  HTTP DELETE /produto/1

  retorna:
  HTTP/1.1 204 DELETED


Nível 3 - Hypermedia Controls / HATEOAS - Hypertext As The Engine Of Application State (Hipertext como motor de estado da aplicação)
O nível ideal, consiste em disponibilizar links para as ações de continuidade da aplicação. Ou seja, na própria resposta a API deve fornecer links que encaminham
para outros recursos relacionados. 

Por exemplo: 
  Listar todos produtos:
  HTTP GET /produto

  retorna:
  HTTP/1.1 200 OK

  [{
      nome: "TV",
      valor: 1000.00,
      "links": [{
          "rel": "self",
          "href": "http://localhost:8080/produto/1",
        },
        {
          "rel":"categoria",
          "href": "http://localhost:8080/produto/1/categoria",
        }
      ]

  },{
      nome: "Chromecast",
      valor: 299.00,
      "links": [{
        "rel": "self",
        "href": "http://localhost:8080/produto/2"
        },
        {
          "rel":"categoria",
          "href": "http://localhost:8080/produto/2/categoria",
        }
      ]
  }];


ANGULAR JS

(usar este exemplo: http://jsfiddle.net/jsengel/t3kcwc7y/)
  $HTTP (Provider http)

    var funcaoDeSucesso = function(data) {
          console.log(data);
    };

    var funcaoDeErro = function(data) {
          console.log(data);
    };

    Buscando a Lista: (GET)
    $http.get('/produto', funcaoDeSucesso, funcaoDeErro);

    Buscando um produto específico: (GET)
    $http.get('/produto/1', funcaoDeSucesso, funcaoDeErro);


    Criando:
    $http.post('/produto', {nome:"Tv", valor: 1000.00});

    Atualizando:
    $http.put('/produto', {nome:"Tv", valor: 1000.00});
    $http.patch('/produto', {nome:"Tv", valor: 1000.00});

    Deletando:
    $http.delete('/produto/1');

  $RESOURCE
    angular.module('myApp.controllers').controller('ResourceController',function($scope, Produto) {
      var produto = Produto.get({ id: $scope.id }, function() {
        console.log(produto);
      }); // produto único

      var produtos = Produto.query(function() {
        console.log(produtos);
      }); //retorna todos os produtos

      $scope.produto = new produto(); Criando um produto

      $scope.produto.nome="TV";
      $scope.produto.valor=10.00;

      produto.save($scope.produto, function() {
          //Produto foi salvo
      }); 

      produto.delete();
    });



Diretivas
As directivas são marcadores em um elemento DOM (como um atributo, o nome do elemento, comentário ou classe CSS) que informam ao compilador HTML do AngularJS ($compile) para anexar um comportamento específico para o elemento DOM ou mesmo transformar o elemento DOM e seus filhos.

 - Utilizamos as diretivas para encapsular a lógica de apresentação de um módulo. 
 
 O AngularJS vem com um conjunto de directivas internas, como ngBind, ngModel e ngClass. Assim como você pode criar Controllers e Services, também pode criar suas próprias directivas para o Angular usar.


Exemplo:

(function () {

  var directive = function () {
    return {

    };
  };

  angular.module('moduleName')
    .directive('directiveName', directive);

}());



API:

var myModule = angular.module('moduleName'); 
myModule.directive('directiveName', function (injectables) {
  return {
    restrict: 'ACME',
    template: '<div></div>',
    templateUrl: 'directive.html',
    replace: false,
    priority: 0,
    transclude: false,
    scope: false,
    terminal: false,
    require: false,
    controller: function($scope, $element, $attrs, $transclude, otherInjectables) { ... },
    compile: function compile(tElement, tAttrs, transclude) {
      return {
        pre: function preLink(scope, iElement, iAttrs, controller) { ... },
        post: function postLink(scope, iElement, iAttrs, controller) { ... }
      }
    },
    link: function postLink(scope, iElement, iAttrs) { ... }
  };
});


restrict

Para criar seu elemento da directiva, no template, podemos utilizar 4 formas diferentes:

A: via atributo
C: via classe
M: via comentário
E: via elemento

A
  <div hello-world></div>

C
  <div class="hello-world"></div>

M
<!-- directive:hello-world  -->

E
  <hello-world></hello-world>



replace

Usado para especificar se o template gerado irá substituir o elemento HTML em que a directiva está ligada. No caso utilizando uma directiva como <hello-world> </hello-world>, a substituição é definida como true. Assim, após a directiva ser compilada, o template produzido substitui . O resultado final é <h3> Hello World!!</h3>. Se você definir replace como false, o padrão, o template será inserido no elemento em que a directiva é invocada.

O código gerado com replace: false:

<hello-world>
  <h3>Hello World!!</h3>
</hello-world>


E agora gerado com replace: true:

<h3>Hello World!!</h3>


  Isolamento de escopo
  Pre link
  post link
  compile
  link
  

  Exercícios:
  https://www.codecademy.com/pt/courses/learn-angularjs/lessons/directives/exercises/directives-directives-i?action=lesson_resume
  



Referências:
http://martinfowler.com/articles/richardsonMaturityModel.html

http://blog.octo.com/wp-content/uploads/2015/12/RESTful-API-design-OCTO-Quick-Reference-Card-PT-2.3.pdf

