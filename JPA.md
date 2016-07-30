### Java Persistence API

API Java que provê desenvolvimento de mapeamento Objeto/Relacional (ORM) através de annotations e recursos como Query Language e Criteria Query.

Se iniciou na arquitetura do EJB 3.0 como substituta do EntityBeans do EJB 2.x. 

Atualmente as principais implementações da especificação da JPA são: Hibernate, EclipseLink (TopLink), OpenJPA.

***

### Entities

São classes Java que representam uma tabela de um banco de dados relacional e devem ter os seguintes requisitos:

* Anotação @Entity
* Devem ser classes públicas, com um construtor default (sem argumentos)
* Não podem conter a declaração final
* Variáveis de instância devem ser private ou protected.

Exemplo:

```java

    @Entity
    public class Cliente implements Serializable {
        ...
    }
```

Uma entity JPA deve obrigatóriamente conter uma chave-primária, podendo ser de um tipo java (String, Long, etc...) ou uma classe representando uma chave composta.

Exemplo:

```java

    @Entity
    public class Cliente implements Serializable {
        
        @Id
        private Long oid;

        ...
    }

    @Entity
    public class EnderecoCliente implements Serializable {

        @EmbeddedId
        private EnderecoClienteOid oid;

        ...
    }

    @Embeddable
    public class EnderecoClienteOid implements Serializable {
        @Column
        private Long clienteOid;

        @Column
        private Long enderecoOid;

        ...
    }
```

### Relacionamentos

