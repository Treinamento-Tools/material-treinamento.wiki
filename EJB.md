### Definição

> EJB's (Enterprise JavaBeans)  são componentes de software para uma arquitetura escalonável, transacional e com alta disponibilidade para implementação de aplicativos distribuídos baseados em componentes.

### Evolução

Até a versão 2.X (ainda suportada por muitos containers), a arquitetura EJB era de difícil implementação, com a utilização de muita configuração utilizando xml e muita implementação de código desnecessário. Com isso, tornando muito pouco atrativa a utilização da API.

Durante esse período, eram utilizados plugins para tentar facilitar o desenvolvimento, como o XDoclet, onde um POJO poderia ser mapeado através da documentação em comentários /** @ejb.bean... */ e um procedimento de execução da ferramenta para geração do código-fonte.

> Por esse motivo, frameworks como Spring tiveram grande popularidade.

À partir da versão 3.0 (do JavaEE 5), a arquitetura do EJB teve várias melhorias para facilitar o desenvolvimento de seus componentes utilizando menos arquivos xml de configuração com a utilização de annotations.

* Session Beans: @Stateless e @Statefull - interface Local e Remota
* MDB (Message Driven Bean): Para execução de eventos assíncronos através do Java Messaging System (JMS).
* JPA: para camada de persistência com banco de dados
* WebServices SOAP: Adicionado a arquitetura EJB os WebServices para externalização de serviços de negócio.

Na versão 3.1 (do JavaEE 6), foram acrescentadas novas melhorias para criação de novos tipos de componentes, facilidade para integração com outras técnologias, suporte à servidores mais leves, acesso aos EJBs em contexto web (servlets).

* Session Beans: @Stateless, @Statefull e @Singleton.
* MDB (Message Driven Bean): Nenhuma mudança significativa.
* JPA: Nenhuma mudança significativa.
* JTA: Transações Locais permitindo a utilização fora do contexto do EJB.
* WebServices SOAP: Nenhuma mudança significativa. 
* TimerService: suporte à agendamentos utilizando a especificação cron-like.

Na versão 3.2 (do JavaEE 7), foram feitas novas melhorias com o intuíto de simplificar ainda mais a utilização dos recursos da arquitetura EJB.

* Session Beans: Maior facilidade no desenvolvimento e utilização do contexto transacional nos callbacks: 
* MDB (Message Driven Bean): Simplificação na utilização da API.
* JPA: Adicionado suporte à Stored procedures.

### Vamos falar um pouco de tudo, mas focando no que é utilizado atualmente (JavaEE 6).

### Session Bean

> É onde a regra de negócio do seu sistema deve ser implementada.

* Stateless Session Bean

São componentes que não guardam estado, possuem um ciclo de vida simplificado.

* Ciclo de vida

![](http://docs.oracle.com/javaee/6/tutorial/doc/figures/ejbcon-statelesssblifecycle.gif)

> Geralmente, o EJB é mantido em um pool pelo container.

* Evolução/Utilização

Na versão EJB 3.0 - Era necessário uma interface (@Local e/ou @Remote) e um class (@Stateless).

```java
@Local // para acesso local, no mesmo EAR
@Remote // para acesso remoto/distribuído
public interface CadastroServiceLocalRemote extends Serializable {}

@Stateless
public class CadastroService implements CadastroServiceLocalRemote {}

```

Na versão EJB 3.1 - Somente EJB remotos precisam de interface. Os EJB stateless agora poderiam ser distribuídos em uma aplicação web (.war) e injetados no contexto web dentro de um servlet.

```java
@Remote
public interface CadastroServiceRemote extends Serializable {}

@Stateless
public class AindaComInterfaceCadastroService implements CadastroServiceRemote {}

@Stateless
@LocalBean // é local, não precisa de interface - mais ainda tem que ser serializável.
public class QuaseSemInterfaceCadastroService implements Serializable {}

```

Na versão EJB 3.2, nem @Local nem @Remote precisam de interface... à não ser que você queira!

```java
@Remote
@Stateless
public class QuaseSemInterfaceCadastroServiceRemote implements Serializable {}

// nem precisa dizer que é local, já está implícito
@Stateless
public class QuaseSemInterfaceCadastroServiceLocal implements Serializable {}

```

* Stateful Session Bean

São componentes que guardam estado, possuem um ciclo de vida mais complexo.

* Ciclo de vida

![](http://docs.oracle.com/javaee/6/tutorial/doc/figures/ejbcon-statefulsblifecycle.gif)

Quando o container detecta que o EJB Stateful não está sendo utilizado, ele o coloca no estado de desativado, chamado de passivate e só torna a reativá-lo que alguma chamada for feita.

A implementação só permite o controle de um método do ciclo de vida do EJB Stateful: o método que estiver anotado com @Remove.

* Utilização

* Singleton

* Ciclo de Vida

![](http://docs.oracle.com/javaee/6/tutorial/doc/figures/ejbcon-statelesssblifecycle.gif)



### TimerService

### MDB

### Interceptors

### JNDI (DI)

### JPA

### JTA