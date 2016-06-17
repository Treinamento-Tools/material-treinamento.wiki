Convenções de nomenclatura
* [Google Java Style](https://google.github.io/styleguide/javaguide.html)
* [Oracle (Archive)] (http://www.oracle.com/technetwork/java/javase/documentation/codeconventions-135099.html)

Sobre objetos...
* Evite a criação de objetos desnecessários
* Elimine referências obsoletas

Métodos comuns à todos objetos
* Sempre sobrescreva a dupla equals e hashCode quando necessário
* Sempre sobrescreva toString

Classes e Interfaces
* Prefira composição em vez de herança
* Prefira hierarquias de classes à classes marcadas
* Use objetos de função para representar estratégias

Genéricos
* Prefira listas à matrizes
* Prefira tipos genéricos

Enumerações
* Use enumerações em vez de constantes int

Métodos
* Verifique a validade dos parâmetros
* Retorne matrizes ou coleções vazias e não valores nulos
* Use varargs criteriosamente

Exceções
* Não ignore exceções

Serialização
* Implemente Serializable criteriosamente

Programação em Geral
* Reduza o escopo de variáveis locais
* Prefira loops for-each aos tradicionais loops for
* Prefira tipos primitivos a classes de primitivos (Boxing), com algumas exceções
* Evite Strings onde outros tipos forem mais apropriados


[API Java 8] (https://docs.oracle.com/javase/8/docs/api)

