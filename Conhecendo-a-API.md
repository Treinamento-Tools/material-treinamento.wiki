Convenções de nomenclatura
* [Google Java Style](https://google.github.io/styleguide/javaguide.html)
* [Oracle (Archive)] (http://www.oracle.com/technetwork/java/javase/documentation/codeconventions-135099.html)

Sobre objetos...
* Evite a criação de objetos desnecessários
* Prefira tipos primitivos a classes de primitivos (Boxing), com algumas exceções
```java
Integer sum = 0L;
public static void main(String... args) { 
    for(int i=0; i<100; i++) {
        // à cada iteração, o programa irá criar uma nova instância do Integer sum.
        sum += i;
    }
} 
```
* Elimine referências obsoletas
```java
public class Stack<T> {
    private int size = 0;
    private T[] elements = new Object[10];

    public void push(T e) {
        elements[size++] = e; 
    }

    public T pop() {
        if(size == 0) {
            throw EmptyStackException();
        }
        T element = elements[--size];
        // elimina a referência dentro do array de elementos
        elements[size] = null;
        return element;
    }
}
```

Métodos comuns à todos objetos
* Sempre sobrescreva a dupla equals e hashCode quando necessário
    * Caso somente o método equals seja sobreposto, sua implementação não funcionará corretamente em coleções baseadas me hash: HashMap, HashSet...
* Sempre sobrescreva toString
    * Sobrescrever o toString irá facilitar quando precisar imprimir logs de objetos da sua aplicação.

```java
public class PessoaFisica extends Pessoa {
    private String cpf;
    private String nome;
    private Date dataNascimento;

    //... getters and setters

    @Override
    public String toString() {
        return nome;
    }

    @Override
    public int hashCode() {
        final int prime = 31;
        int result = 1;
        result = prime * result + ((cpf == null) ? 0 : cpf.hashCode());
        return result;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj)
            return true;
        if (obj == null)
            return false;
        if (getClass() != obj.getClass())
            return false;
        PessoaFisica other = (PessoaFisica) obj;
        if (cpf == null) {
            if (other.cpf != null)
                return false;
        } else if (!cpf.equals(other.cpf))
            return false;
        return true;
    }
}
```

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
* Evite Strings onde outros tipos forem mais apropriados


[API Java 8] (https://docs.oracle.com/javase/8/docs/api)

