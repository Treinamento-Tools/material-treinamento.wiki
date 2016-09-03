###Encapsulamento e módulos em JavaScript / Angular JS
Com o crescimento das aplicações em Javascript, surge a necessidade de encapsular os scripts no intuito de:

- Isolar as aplicações

- Separar os domínios da aplicação

- Permitir escalar de forma fácil

Para isso, desde o início do JavaScript a comunidade tem encontrado formas para resolver esta questão.


### IIFE - Immediately-Invoked Function Expression
A primeira forma de encapsular o código

```js
(function(){
	
	
	/* Código */
	
})();

```
Este modo permite que o escopo das variáriveis não "vazem" se por acaso o código for concatenado ou outra aplicação use o mesmo script:

```js
/* script.js */
(function(){
	"use strict"
	
	/* Código */
	
})();

(function(){
	"use strict"
	
	/* Outro código */
	
})();
```

### Module Pattern

```js
var testModule = (function () {
 
  var counter = 0;
 
  return {
 
    incrementCounter: function () {
      return counter++;
    },
 
    resetCounter: function () {
      console.log( "counter value prior to reset: " + counter );
      counter = 0;
    }
  };
 
})();
 
// Usage:
 
// Increment our counter
testModule.incrementCounter();
 
// Check the counter value and reset
// Outputs: counter value prior to reset: 1
testModule.resetCounter();
```
O módulo é acessivel através do objeto literar que é retornado na função.

### Revealing Module Pattern
```js
var module = (function () {

	var privateVar = "Ben Cherry",
	publicVar = "Hey there!";

	function privateFunction() {
		console.log( "Name:" + privateVar );
	}

	function publicSetName( strName ) {
		privateVar = strName;
	}

	function publicGetName() {
		privateFunction();
	}

	return {
		setName: publicSetName,
		greeting: publicVar,
		getName: publicGetName
	};

})();
 
module.setName( "Paul Kinlan" );

```
A diferença entre o padrão acima é que esta esconde os detalhes de implementação que não são informados no return na função.


### Namespace

Módulos podem ser separados por namespace

```js
window.App = {
	modules: {}
};
App.modules.counter = (function () {
/* ... */
})();
App.modules.slider = (function () {
 /* ... */
})();
```

Utiliza um objeto global chamado exports para definir modulos
### Common JS Module Specification
```js
// math.js
exports.add = function() {
    var sum = 0, i = 0, args = arguments, l = args.length;
    while (i < l) {
        sum += args[i++];
    }
    return sum;
};
```


```js
// increment.js
var add = require('math').add;
exports.increment = function(val) {
    return add(val, 1);
};
```
Os módulos são requisitados com a função require

```js
// program.js
var inc = require('increment').increment;
var a = 1;
inc(a); // 2
 
module.id == "program";
```



### ES6 modules
```js
// lib/math.js
export function sum(x, y) {
  return x + y;
}
export var pi = 3.141593;
// app.js
import * as math from "lib/math";
console.log("2π = " + math.sum(math.pi, math.pi));
// otherApp.js
import {sum, pi} from "lib/math";
console.log("2π = " + sum(pi, pi));
```



### Asyncronous Module Definition (AMD)
O propósito do AMD é definir módulos em que ambos modulo e dependencias possam ser carregados de forma assíncrona.

Definindo:
```js
define('counter', function () {
	var current = 0;
	function next() {
		return current + 1;
	 }
	function isFirst() {
		return current == 0;
	}
	return {
	 next: next,
	isFirst: isFirst
	};
});
``` 
***

Requisitando:
```js
require([
	'counter'
],function (counter) {
	/* Efetuar bootstrap da aplicação */
});
```
Chama os módulos definidos. Geralmente usado no index.html

### AMD com RequireJS
Carregando o RequireJS:
```html
<script data-main="js/app" src="//cdnjs.cloudflare.com/ajax/libs/require.js/2.1.20/require.min.js"></script>
```
O atributo data-main informa qual é o arquivo principal a ser executado logo que o requireJS é carregado.


Definindo os módulos: 

```js
// /js/app.js

requirejs.config({
    "baseUrl": "js/modules",
    "paths": {
        "jquery": "//code.jquery.com/jquery-2.1.1.min",
        "main": "../main"
    }
});
 
// Chamando módulo principal para iniciar a aplicação
requirejs(["main"]);
```

Módulo:
```js
define('myModule', function () {
    return {
        sum: function (a, b) {
            return (+a) + (+b);
        }
    }
});
```



Aplicação principal:
```js
define(["jquery", "myModule"],
    function ( $, myModule ) {
        $(function () {
            $('.btn').on('click', function () {
                var number1 = $('#number1').val();
                var number2 = $('#number2').val();
                alert(myModule.sum(number1, number2));
            });
        });
});
```

Shim:
Usado para configurar módulos e scripts que são dependencias e não seguem o padrão ADM.
```js
// js/app.js
requirejs.config({
    "baseUrl": "js/modules",
    "paths": {
        "jquery": "//code.jquery.com/jquery-2.1.1.min",
        "angular": "https://ajax.googleapis.com/ajax/libs/angularjs/1.5.7/angular.min",
        "angular-routes": "https://ajax.googleapis.com/ajax/libs/angularjs/1.5.7/angular-route",
        "main": "../main"
    },
    "shim": {
    	"angular" : {
    		deps: ["jquery"]
    	},
    	"angular-routes": {
    		deps: ["angular"]
    	}
    }
});
```
Exemplo de uso com angular: 
```js
define(["meuModuloAngular","angular-routes"],function (angular,angular-routes) {
	angular.module("app",["ngRoute"]);
});
```

Trabalho final: https://github.com/Treinamento-Tools/projeto-web


### Referências
Exemplos retirados de: 
http://tableless.com.br/introducao-ao-amd-com-requirejs/

https://addyosmani.com/resources/essentialjsdesignpatterns/book/#modulepatternjavascript

https://www.sitepoint.com/using-requirejs-angularjs-applications/

https://groups.google.com/forum/#!forum/commonjs
