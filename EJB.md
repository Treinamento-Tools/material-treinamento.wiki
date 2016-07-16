### Definição

EJB's (Enterprise JavaBeans)  são componentes de software para uma arquitetura escalonável, transacional e com alta disponibilidade para implementação de aplicativos distribuídos baseados em componentes.

### Evolução

Até a **versão 2.X** (ainda suportada por muitos containers), a arquitetura EJB era de difícil implementação, com a utilização de muita configuração utilizando xml e muita implementação de código desnecessário. Com isso, tornando muito pouco atrativa a utilização da API.

Durante esse período, eram utilizados plugins para tentar facilitar o desenvolvimento, como o XDoclet, onde um POJO poderia ser mapeado através da documentação em comentários /** @ejb.bean... */ e um procedimento de execução da ferramenta para geração do código-fonte.

> Um dos motivos que levaram a frameworks como Spring a tirem maior popularidade.

À partir da **versão 3.0 (do JavaEE 5)**, a arquitetura do EJB teve várias melhorias para facilitar o desenvolvimento de seus componentes utilizando menos arquivos xml de configuração com a utilização de annotations.

* Session Beans: @Stateless e @Statefull - interface Local e Remota
* MDB (Message Driven Bean): Para execução de eventos assíncronos através do Java Messaging System (JMS).
* JPA: para camada de persistência com banco de dados
* WebServices SOAP: Adicionado a arquitetura EJB os WebServices para externalização de serviços de negócio.

Na **versão 3.1 (do JavaEE 6)**, foram acrescentadas novas melhorias para criação de novos tipos de componentes, facilidade para integração com outras técnologias, suporte à servidores mais leves, acesso aos EJBs em contexto web (servlets).

* Session Beans: @Stateless, @Statefull e @Singleton.
* MDB (Message Driven Bean): Nenhuma mudança significativa.
* JPA: Nenhuma mudança significativa.
* JTA: Transações Locais permitindo a utilização fora do contexto do EJB.
* WebServices SOAP: Nenhuma mudança significativa. 
* TimerService: suporte à agendamentos utilizando a especificação cron-like.

Na **versão 3.2 (do JavaEE 7)**, foram feitas novas melhorias com o intuíto de simplificar ainda mais a utilização dos recursos da arquitetura EJB.

* Session Beans: Maior facilidade no desenvolvimento e utilização do contexto transacional nos callbacks: 
* MDB (Message Driven Bean): Simplificação na utilização da API.
* JPA: Adicionado suporte à Stored procedures.

### Vamos falar um pouco de tudo, mas focando no que é utilizado atualmente (JavaEE 6).

### Session Bean

São componentes EJB que estão ligados a sessão durante o escopo de sua execução, podem ser Stateless (sem estado), Stateful (com estado) ou Singleton (único). Basicamente, os Session Beans são componentes onde as regra de negócio do seu sistema devem ser implementadas.

* Stateless Session Bean

São componentes que não guardam estado, possuem um ciclo de vida simplificado.

* Ciclo de vida

![](http://docs.oracle.com/javaee/6/tutorial/doc/figures/ejbcon-statelesssblifecycle.gif)

> Geralmente, o EJB é mantido em um pool pelo container.

* Callbacks

@PostConstruct: Invocado após a construção do EJB e injeção de todas as dependências.

@PreDestroy: Invocado antes do container destruír a instância do componente.

* Utilização

Na versão EJB 3.0 - Era necessário uma interface (@Local e/ou @Remote) e um class (@Stateless).

```java
@Local // para acesso local, no mesmo EAR
//  @Remote para acesso remoto/distribuído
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
@LocalBean // é local, não precisa de interface - 
           // mais ainda tem que ser serializável.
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

- Quando o container detecta que o EJB Stateful não está sendo utilizado, ele o coloca no estado de desativado, chamado de passivate e só torna a reativá-lo que alguma chamada for feita.

- A implementação só permite o controle de um método do ciclo de vida do EJB Stateful: o método que estiver anotado com @Remove.

* Callbacks

@PostConstruct: Invocado após a construção do EJB e injeção de todas as dependências.

@PreDestroy: Invocado depois da chamada do método anotado com @Remove e antes do container destruír a instância.

@PostActivate: Invocado após o container alterar o estado do componente para ativo.

@PrePassivate: Invocado antes do componente ser colocado para o estado inatívo.

* Utilização

```java
@Stateful
public class CarrinhoComprasService implements Serializable {
    private List<ItemVenda> itens;
    
    ...
    
    @Remove
    public void remove() {
        itens.clear();
    }
}
```

* Singleton

Singleton são EJB de sessão que foram introduzidos na arquitetura à partir da versão 3.1. Dentro de um aplicação num container EJB, só haverá uma instância de determinado EJB Singleton. 

É importante frizar que, quando utilizado num cluster, cada node terá uma instância de determinado EJB Singleton.

* Ciclo de Vida

O ciclo de vida de um EJB Singleton é semelhante ao Stateless Session Bean, onde não existe um estado passivate (inativação). O EJB Singleton fica com seu estado ativo enquanto a aplicação estiver ativa.

![](http://docs.oracle.com/javaee/6/tutorial/doc/figures/ejbcon-statelesssblifecycle.gif)

* Utilização

```java

@Startup // inicializa no start do sistema
@Singleton
public class SystemStatusService {
  private String status;

  // Método que faz parte do ciclo de vida, será chamado durante a criação do EJB
  @PostConstruct 
  public void init {
    status = "Ready";
  }
  ...
}

```

### MDB

São Beans baseados em eventos que permite ao componente processar mensagens de forma assíncronam geralmente utilizados para comunicação entre sistemas. 

* Queue

Implementa um modelo de mensageria "point-to-point" onde a mensagem é consumida por somente um Listener, mesmo que existam mais de um consumidores da mensageria.

![](http://docs.oracle.com/javaee/6/tutorial/doc/figures/mdb-simpleMessageApp.gif)

* Topic

Implementa o modelo de mensageria "publish-and-subscribe" onde a mensagem é enviada para mais de um Listener.

* Server Listener

```java

@MessageDriven(mappedName="jms/Queue", activationConfig =  {
        @ActivationConfigProperty(propertyName = "acknowledgeMode",
                                  propertyValue = "Auto-acknowledge"),
        @ActivationConfigProperty(propertyName = "destinationType",
                                  propertyValue = "javax.jms.Queue") // REmetente
    })
public class SimpleMessageMDB implements MessageListener {

    @EJB // injeta o EJB
    private SimpleMessageService simpleMessageService;

    @Override
    public void onMessage(Message message) {
        simpleMessageService.regrasDeNegocio();
    }

}
```
* Client

```java
@Resource(mappedName="jms/ConnectionFactory")
private static ConnectionFactory connectionFactory;

@Resource(mappedName="jms/Queue")
private static Queue queue;

connection = connectionFactory.createConnection();
session = connection.createSession(false, Session.AUTO_ACKNOWLEDGE);
messageProducer = session.createProducer(queue);
// Finally, the client sends several messages to the queue:

message = session.createTextMessage();

for (int i = 0; i < NUM_MSGS; i++) {
    message.setText("This is message " + (i + 1));
    System.out.println("Sending message: " + message.getText());
    messageProducer.send(message);
}

```