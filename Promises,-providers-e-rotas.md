#Providers
São estruturas que auxiliam a composição de uma API que estamos construindo.
Para o angular saber como injetar determinados objetos o mesmo precisa de uma "receita".
Esta "receita" é fornecida pelo angular.

####Todos os providers são singleton!


Na forma mais básica o angular fornece uma interface para construir um Provider genérico: 

```javascript
myApp.provider('helloWorld', function() {

    this.name = 'Default';

    this.$get = function() {
        var name = this.name;
        return {
            sayHello: function() {
                return "Hello, " + name + "!"
            }
        }
    };

    this.setName = function(name) {
        this.name = name;
    };
});
```

a diferença é que com provider, nós podemos chamá-lo no momento de configuração de um módulo / aplicação


```javascript
myApp.config(function(helloWorldProvider){
    helloWorldProvider.setName('World');
});
```

##Factory
Função que deve retornar um objeto literal que será usado pela aplicação.

```javascript
app.factory('todoListService', function() {
  var todoList = [];
  function addTodo(todo) {
    // Sua implementação
  }
  function removeTodo(todo) {
    // Sua implementação
  }

  return {
    todoList: todoList,
    addTodo: addTodo,
    removeTodo: removeTodo
  };
});

app.controller('MyController', ['$scope', 'todoListService', function($scope, todoListService) {
  $scope.todoList = todoListService.todoList;
}]);
```

##Service
Igual ao factory exceto que o provider é configurado através de uma função construtora

```javascript
app.service('todoListService', function() {
  this.todoList = [];
  this.addTodo = function (todo) {
    // Sua implementação
  }
  this.removeTodo = function (todo) {
    // Sua implementação
  }
});

app.controller('MyController', ['$scope', 'todoListService', function($scope, todoListService) {
  $scope.todoList = todoListService.todoList;
}]);
```


##Value
```javascript
app.value('ID', '1123154x');
```


##Constant
```javascript
app.constant('NOMEPROJETO', 'Admcart');
```

http://jsfiddle.net/uoj10m9y/


##Decorators
Além de fornecer um padrão de estruturas, o angular permite o uso de decorators para servicos, diretivas ou filtros.
```javascript
angular.module('app', []).config([ '$provide', function($provide) {

  $provide.decorator('meuServico', ['$delegate',
    function myServiceDecorator($delegate) {
      var atributo = $delegate.nomeDoAtributo;
      $delegate.nomeDoAtributo = atributo + "Decorado";
    
      return myDecoratedService;
    }
  ]);
}]);
```

```javascript
app.constant('NOMEPROJETO', 'Admcart');
```

#Promises
Um objeto Promise é usado para processamento assincrono e demorado. 

Um Promise está em um dos três estados:

* pendente: estado inicial, ainda não concluido ou rejeitado.
* realizada: sucesso na operação
* rejeitado: falha na operação.

Sintaxe
```javascript
new Promise(executor);
new Promise(function(resolve, reject) { ... });
```


No Angular (Exemplo):
```javascript
$http.get("/api/my/name")
  .then(
    /* sucesso */
    function(response) {
      console.log("Your name is: " + response.data);
    },
    /* falha */
    function(error) {
      console.log("The request failed: " + error);
  });
```

success e error são funções especiais adicionados na promise através do $http - normalmente com promises nós apenas usamos o then, o que leva a função de success como o primeiro parâmetro e a função de error como o segundo.

ou

```javascript
var promise = $http.get("/api/my/name");  
promise.success(function(name) {  
   console.log("Your name is: " + name);
});
promise.error(function(response, status) {  
   console.log("The request failed with response " + response + " and status code " + status);
});
```

Uma promessa (promise) representa o resultado final de uma operação **assíncrona**. 
Você pode usar uma promessa para especificar o que fazer quando uma operação eventualmente é bem sucedida ou falha.

O angular usa a biblioteca $q para trabalhar com promises.
$q possibilita a execução de tratamento de erros de funções assincronas dentro da aplicação.

Exemplo de uso de services com promise para tomar uma ação em um objeto:

http://jsfiddle.net/86h7yrLj/

#SPA
Quando precisamos desenvolver uma aplicação single page (SPA - Single Page Application), não queremos que para mudar de uma url para outra haja um novo request síncrono no browser(redirect + refresh).

 * Este mecanismo é baseado em ações do usuário que provoca uma ação que altera o html de um elemento alvo.
 * O desenvolvimento deste mecanismo, ao decorrer do tempo pode se tornar complexo e desorganizado.
 
 ![Single Page Application](https://raw.githubusercontent.com/Treinamento-Tools/material-treinamento/master/spa.png)


##NgRoute (rotas)
Assim como em alguns frameworks existenstes, o Angular JS possui um mecanismo de rotas que referenciam suas aplicações onde suas chamadas são efetuadas de maneira assíncrona com o uso de httpProvider e ngView.

####Rota: basicamente é definir qual arquivo corresponde à uma URL do navegador em um arquivo de configuração completo da aplicação.

Passos para configurar uma SPA no angular:

 * Importar o módulo ngRoute (este módulo é separado do framework principal):
```javascript
 angular.module("aplicativo", ["ngRoute"]);
```

 * Usar a diretiva ngView como ponto de entrada para as chamadas pelas rotas:
```html
  <!-- Página index.html -->
  <div class="tab-content container">
      <div ng-view></div>
  </div>
```
Quando definimos uma diretiva ng-view estamos dizendo para o angular olhar a página html e relacionar todas as rotas para esta diretiva.

* Definir as rotas e quais templates devem ser carregados em **tempo de configuração do módulo**, através do $routeProvider em um arquivo centralizado por módulo:

```javascript
/* Arquivo app.routes.js */
(function() {
    'use strict';

    angular.module("aplicativo").config(Configuracao);

    Configuracao.$inject = ["$routeProvider"];
    function Configuracao($routeProvider) {

        $routeProvider
            .when("/home", {
                templateUrl: "components/home/home.html"
            })
            .when("/informacoes-gerais", {
                templateUrl: "components/informacoes-gerais/informacoes-gerais.html"
            })
            .when("/avaliacao-do-profissional", {
                templateUrl: "components/avaliacao-do-profissional/avaliacao-do-profissional.html"  
            })
            .when("/finalizacao", {
                templateUrl: "components/finalizacao/finalizacao.html"  
            });

        $routeProvider.otherwise({
             templateUrl: "components/home/home.html"
        });

    }
})();   
```

* Podemos definir controllers no momento da criação da rota:
```javascript
/* Arquivo app.routes.js */
...
        $routeProvider
            .when("/home", {
                templateUrl: "components/home/home.html",
                controller: "HomeController"
            });
...  
```

* Podemos definir parametros de url no angular do seguinte modo:
```javascript
/* Arquivo app.routes.js */
...
        $routeProvider
            .when("/home", {
                templateUrl: "components/home/home.html/:versaoAplicacao",
                controller: "HomeController"
            });
...  
```
E acessar estes parametros do seguinte modo:
```javascript
/* Arquivo app.routes.js */
...
(function() {
    'use strict';

    angular.module("aplicativo").controller("HomeController", HomeController);
    HomeController.$inject = ["$routeParams"];

    function HomeController($routeParams) {
        var vm = this;
        vm.versaoAplicacao = $routeParams.versaoAplicacao;
    }

})();
...  
```
A url criada fica: _http://meuservidor/home/3.0.0_


##### Junto com este mecanismo, existem eventos que podem ser observados para manipular as requisições feitas nas rotas:

#####$routeChangeStart

Disparado antes da mudança da rota.

Parâmetros:

  * angularEvent: objeto de evento;
  * next: informação sobre a futura rota;
  * current: informação sobre a rota atual;

#####$routeChangeSuccess

É disparado após a mudança bem sucedida da rota.

Parâmetros:

  * angularEvent: o objeto de evento;
  * current: informação sobre a rota atual;
  * previous: informações da rota anterior, ou undefined se for a primeira rota a ser invocada.

#####$routeChangeError

Se alguma mudança de rota for rejeitada, esse evento será disparado.

Parâmetros:
  * angularEvent: o objeto de evento;
  * current: informação sobre a rota atual;
  * previous: informações da rota anterior;
  * rejection: a promise que foi rejeitada.

Exemplo de uso: 
```javascript

(function() {
  'use strict';
  angular.module('aplicativo', ['ngRoute']);

  angular.module('aplicativo')
    .run(function($rootScope, $route, $routeParams, $location) {
      
      $rootScope.$on('$routeChangeStart',function(evt,next,current){
        console.log('Nome do Evento:'+evt.name);
        console.log('Próxima Rota:'+ angular.toJson(next));
        console.log('Rota Atual:'+ angular.toJson(current));
      });

      $rootScope.$route = $route;
      $rootScope.$location = $location;
      $rootScope.$routeParams = $routeParams;
    });
})();

```

###Continuação dos exercícios
* Exercícios do code school

A partir do exercicio feito na última aula:
* Criar um arquivo de rotas e defini-lás.
* No arquivo da página principal difinir a diretiva ng-view.
* Remover o cabeçalho dás páginas separadas por funcionalidade (avaliacao-do-profissional.html, finalizacao.html ...) para ser compativel ao ng-view.
* Alterar links da aplicação para as rotas.
* Definir controllers para cada página - utilizar a estrutura de pastas já definidas.





https://docs.angularjs.org/guide/providers
https://docs.angularjs.org/api/ngRoute/service/$route
https://docs.angularjs.org/api/ng/service/$location#search
http://code4word.com/the-simplest-javascript-promises-examples/
https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Promise
http://nomadev.com.br/angularjs-promises-promessas-o-guia-definitivo/   
http://apievangelist.com/2013/05/23/ember-angular-backbone-single-page-applications-and-apis/
http://gabrielfeitosa.com/angularjs-route/