### JAX-WS

A específicação JavaEE que define a implementação de webservices, tanto server-side quanto client-side, é o JAX-WS (Java API for Xml WebServices). Fornece a especificação standard para o protocolo SOAP. 


![Comunicação cliente-servidor](https://docs.oracle.com/javaee/7/tutorial/img/jeett_dt_019.png)


### JAX-B

O mapeamento de objetos java em relação ao types do XML são fornecidos pela específicação do JAXB.
> Referência: [XML-to-JAVA Types](https://docs.oracle.com/javaee/7/tutorial/jaxws002.htm).

### Construção de um Webservice:

```java
package br.com.cartoes.hello;

@Local
@WebService(serviceName="HelloWS"
            , portName="HelloWS"
            , targetNamespace="http://cartoes.com.br/hello/")
public interface HelloWSLocal extends Serializable {

    @WebResult(name="HelloTo", targetNamespace="http://cartoes.com.br/hello/")
    @WebMethod
    public String sayHelloTo(
        @WebParam(name="Name", targetNamespace="http://cartoes.com.br/hello/") String name);
}

...

package br.com.cartoes.hello;

@Stateless
@WebService(serviceName="HelloWS"
            , portName="HelloWS"
            , targetNamespace="http://cartoes.com.br/hello/"
            , endpointInterface="br.com.cartoes.hello.HelloWSLocal")
public class HelloWS implements HelloWSLocal {

    @Override
    public String sayHelloTo(String name) {
        return "Hello " + name;
    }
}

```

### Mapeamento ComplexType em Java:

```java

// Anotação de pacote deve ser usada no package-info.java
// Todas as classes nesse mesmo pacote irão obedecar essa anotação.
@javax.xml.bind.annotation.XmlSchema (
      namespace = "http://cartoes.com.br/hello/"
    )
package br.com.cartoes.hello;

...

package br.com.cartoes.hello;


/**
    <ns0:Hello xmlns:ns0="http://cartoes.com.br/hello/">
        <ns0:Message></ns0:Message>
    </ns0:Hello>
*/
@XmlType(name = "Hello")
public class Hello implements Serializable {

    @XmlElement(name = "Message")
    public String message;

    ....
}

```