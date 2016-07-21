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




Continuação dos exercícios
Exercícios do code school

https://docs.angularjs.org/guide/providers
http://code4word.com/the-simplest-javascript-promises-examples/
https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Promise
http://nomadev.com.br/angularjs-promises-promessas-o-guia-definitivo/   
