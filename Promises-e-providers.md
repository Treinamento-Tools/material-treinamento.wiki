Instalação do servidor (Xampp)

O controller mais a fundo
A maneira correta de se fazer um controller

Como declarar o módulo principal
Como usar os módulos

Introdução à promises
Resumo
Um objeto Promise é usado para processamento assincrono e demorado. Um Promise está em um dos três estados:

pendente: estado inicial, ainda não concluido ou rejeitado.
realizada: sucesso na operação
rejeitado: falha na operação.

Sintaxe
new Promise(executor);
new Promise(function(resolve, reject) { ... });

No Angular (Exemplo)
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

ou

var promise = $http.get("/api/my/name");  
promise.success(function(name) {  
   console.log("Your name is: " + name);
});
promise.error(function(response, status) {  
   console.log("The request failed with response " + response + " and status code " + status);
});

Uma promessa representa o resultado final de uma operação. Você pode usar uma promessa para especificar o que fazer quando uma operação eventualmente é bem sucedida ou falha.


Na verdade, success e error são funções especiais adicionados na promise através do $http - normalmente com promises nós apenas usamos o then, o que leva a função de success como o primeiro parâmetro e a função de error como o segundo.


Além disto o angular usa a biblioteca $q para trabalhar com promises


 self.getName = function() {
   //  Create a deferred operation.
   var deferred = $q.defer();


Providers
Value
Factory
Service
Constant
https://docs.angularjs.org/guide/providers

Continuação dos exercícios
Exercícios do code school


http://code4word.com/the-simplest-javascript-promises-examples/
https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Promise

http://nomadev.com.br/angularjs-promises-promessas-o-guia-definitivo/	
