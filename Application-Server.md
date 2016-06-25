### Introdução

Servidores de Aplicação (Application Server) são sistema que funcionam como um middleware para apoio à outros sistema (aplicações) diminuindo a complexidade no desenvolvimento. 

Os recursos fornecidos pelos servidores irão variar de acordo com a especificação do Java EE em que foram baseados, mas geralmente são: conexão com banco de dados, comunicação via protocolos JMS, conexão http e https, SOAP, REST, etc...

### Hierarquia do ClassLoader

ClassLoader é um mecanismo da plataforma Java para inicializar os recursos necessários para o funcionamento de uma aplicação, seja ela standalone ou dentro de um servidor de aplicação.

Se tratando de servidor de aplicação, temos uma hierarquia que deve ser conhecida para evitar problemas como o *ClassCastException* que ocorre quando uma classe com mesmo package e name está no ClassLoader da aplicação mas é incompatível com a classe que está se tentando instanciar.

A figura abaixo mostra a hierarquia do ClassLoader numa aplicação JavaEE (.ear) dentro de um servidor de aplicação.

![](http://what-when-how.com/wp-content/uploads/2011/06/tmp650_thumb1.jpg)

Geralmente, os servidores de aplicação possuem um mecanismo para isolar o ClassLoader da aplicação para dar preferência às bibliotecas adicionadas na aplicação.

***

### [Wildfly](http://www.wildfly.org/) 10

![](https://qph.is.quoracdn.net/main-thumb-t-1295551-200-lkyghcastzwkltcipprcykiikldyejpr.jpeg)

Servidor de aplicação leve e rápido, é a versão comunitário do Jboss EAP e possuí suporte à toda especificação [Java EE 7](https://jcp.org/en/jsr/detail?id=342).

Isso significa que o servidor já possui os recursos necessários para rodar uma aplicação JavaEE que siga a especificação do Java. Por exemplo, se meu projeto requer JPA para camada de persistência eu só preciso me preocupar que minha implementação esteja de acordo com a específicação, pois o Wildfly já possuí o Hibernate no seu classloader.

### Outros Servidores de Aplicação

* [Oracle Weblogic] (https://www.oracle.com/middleware/weblogic/index.html)

![](https://community.dynatrace.com/community/download/attachments/45383813/OracleSmall.png?version=1&modificationDate=1302510275983&api=v2)

* [IBM Websphere](http://www.ibm.com/software/websphere)

![](http://convensysglobal.com/wp-content/uploads/2014/09/ibm-websphere.jpeg)

* [Glassfish](https://glassfish.java.net/)

![](http://www.h-online.com/imgs/43/6/3/6/7/1/2/glassfish_logo_200-e75d4a3e717904ad.png)

***

### Web Containers

São sistemas mais simples que fornecem recursos básicos para as aplicações.

### Apache [Tomcat](http://tomcat.apache.org/) 7+

![](http://tomcat.apache.org/images/tomcat.png) <br/>

Simplesmente um Web Container! É utilizado para distribuição de aplicações Java Enterprise que utilizem Servlet/JSP. Além disso, nas versões mais recentes, possuí suporte à WebSockets.

Isso significa que para construir uma aplicação Java mais complexa, é necessário adicionar as libs à sua aplicação. Assim, se eu quiser utilizar a JPA para camada de persistência, preciso escolher qual implementação irei utilizar e adicionar a dependência ao meu projeto.

### [Jetty](http://www.eclipse.org/jetty/)

![](http://www.eclipse.org/jetty/images/jetty-logo-80x22.png)

Assim como o Tomcat, o Jetty é um Web Container para desenvolvimento de aplicação Java mais simples.

*** 

### Novas tendências

* [Serverless Architecture](http://martinfowler.com/articles/serverless.html)
    * Arquitetura de software baseado em serviços distribuídos na nuvem.
    * Backend para vários tipos de clientes: mobile, webapps (SPA), smartTV...

* [Microservices](http://martinfowler.com/articles/microservices.html)
    * Geralmente não depende de um servidor pois cada aplicação possui um objetivo específico e tende a ser implementado de forma simples
    * Frameworks:
        * Spring Boot
        * Wildfly Swarm
        ...





