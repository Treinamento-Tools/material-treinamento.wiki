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
    @Table(name = "CLIENTE")
    public class Cliente implements Serializable {
        ...
    }
```

Uma entity JPA deve obrigatóriamente conter uma chave-primária, podendo ser de um tipo java (String, Long, etc...) ou uma classe representando uma chave composta.

Exemplo:

```java

    @Entity
    @Table(name = "CLIENTE")
    public class Cliente implements Serializable {
        
        @Id
        @Column(name = "OID")
        private Long oid;

        ...
    }

    @Entity
    @Table(name = "ENDERECO_CLIENTE")
    public class EnderecoCliente implements Serializable {

        @EmbeddedId
        private EnderecoClienteOid oid;

        ...
    }

    @Embeddable
    public class EnderecoClienteOid implements Serializable {
        @Column(name = "CLIENTE_OID")
        private Long clienteOid;

        @Column(name = "ENDERECO_OID")
        private Long enderecoOid;

        ...
    }
```

### Relacionamentos

* @OneToOne: Uma instância da entidade A está relacionada à uma instância da entidade B.

* @OneToMany: Uma instância da entidade A está relacionada à múltiplas instâncias da entidade B.

* @ManyToOne: Múltiplas instâncias da entidade A estão relacionadas a uma instância da entidade B.

* @ManyToMany: Múltiplas instâncias das entidades A e B se relacionam entre si.

Os relacionamentos entre entidades podem ser unidirecionais quando somente uma das entidades do relacionamento conhece a outra, ou bidirecionais quando as duas entidades se conhecem (possuem o mapeamento explícito).

Quando houver um relacionamento bidirecional, para o elemento que possuir a anotação @OneToMany ou @ManyToMany deve ser designado a propriedade mappedBy na anotação, indicando quem será o owner do relacionamento. Quando o relacionamento conter @OneToOne, a entidade que possuir a chave-estrangeira deverá ser o owner do relacionamento.

Exemplo:

```java

    @Entity
    @Table(name = "ENDERECO_CLIENTE")
    public class EnderecoCliente implements Serializable {

        @EmbeddedId
        private EnderecoClienteOid oid;

        @ManyToOne
        @JoinColumn(name = "CLIENTE_OID", updatable=false, insertable=false)
        private Cliente cliente;
        ...
    }

    @Embeddable
    public class EnderecoClienteOid implements Serializable {
        @Column(name = "CLIENTE_OID")
        private Long clienteOid;

        @Column(name = "ENDERECO_OID")
        private Long enderecoOid;

        ...
    }

    @Entity
    @Table(name = "CLIENTE")
    public class Cliente implements Serializable {
        
        @Id
        @Column(name = "OID")
        private Long oid;

        @OneToMany(mappedBy="cliente")
        private List<EnderecoCliente> enderecos;
        ...
    }
```

***

### Queries

Existem 3 maneiras de se fazer acesso aos dados persistidos em tabelas utilizando a JPA: Native Query (SQL), JPQL (Java Persistence Query Language) e Criteria API.

* Native Query: dispensa apresentações - permite a construção de queries de acordo com a syntax do banco de dados utilizado.

* JPQL: Possui uma syntax semelhante a uma SQL ANSI, mas ao invés de fazer referencia à tabela e colunas,são utilizadas o nome da classe e de suas colunas.

* Criteria API: A consulta é construída com código java que posteriormente é traduzido para SQL. Possui uma curva de aprendizado um pouco maior por se tratar de uma API não tão convensional.
> É diferente da Criteria utilizada na API do Hibernate.



