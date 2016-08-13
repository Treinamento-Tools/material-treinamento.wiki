### Arquitetura Orientada à Serviços

É uma arquitetura representada por um conjuntos de componentes de serviços distribuídos. Foi criada com o intuíto de facilitar a construção, manutenção e integração entre sistemas corporativos.

São três padrões básicos da primeira geração de serviços web e SOA:

* SOAP (Simple Object Access Protocol) é um protocolo em cima do HTTP para troca de mensagens baseadas em XML;
* WSDL ("Wisdel") é uma linguadem de descrição de web services;
* UDDI (Universal Description, Discovery and Integration) é um catálogo de serviços para cadastro e consulta.

![](http://file.mrbool.com/mrbool/articles/Manisha/WebServicesJava/webService_1.jpg)

Outros padrões, ditos como de segunda geração (WS-*) são: WS-Security, WS-Reliable Messaging, WS-Addressing, WS-Atomic Transaction, etc... Esses recursos variam de acordo com o servidor de aplicação que está fornecendo os recursos para utilização de WebServices SOAP, com isso geralmente estão relacionados a alguma dependência do Servidor.

### SOAP

O SOAP possuí quatro convenções importantes para suprir as necessidades de integração entre sistemas, são elas: Envelope da Mensagem, Regras de codificação, convenção RPC e Vinculação:

* Envelope da Mensagem: Define o pacote e conteúdo de mensagens para troca de informações entre webservices. Formato xml seguindo as definições do xsd (Xml Schema Definition).

```xml
POST /InStock HTTP/1.1
Host: www.example.org
Content-Type: application/soap+xml; charset=utf-8
Content-Length: 299
SOAPAction: "http://www.w3.org/2003/05/soap-envelope"

<?xml version="1.0"?>
<soap:Envelope
      xmlns:soap="http://www.w3.org/2003/05/soap-envelope/"
      soap:encodingStyle="http://www.w3.org/2003/05/soap-encoding">
    <soap:Header>
        <!-- Opcional: Contém informações sobre WS-*  -->
    </soap:Header>
    <soap:Body>
        <!-- 

            * Contém a mensagem que está sendo enviada, geralmente formada 
              por um complexType que deve ser conhecido pelo cliente através 
              do XSD.

            * Na definição do XSD é feita a declaração do namespace 
              que deve ser único para determinado documento xml para 
              evitar conflitos de nomes de complexTypes.
        -->
        <ct:Cartao xmlns:ct="http://cartoes.com.br/cartao/"></ct:Cartao>
        <!-- Ou quando o serviço retornar erro -->
        <soap:Fault></soap:Fault>
    </soap:Body>
</soap:Envelope>
```
Referência: [w3schools/xml](http://www.w3schools.com/xml/)

* Regras de codificação: 

Fornece convenções para mapear as informações aplicadas ao XML, conforme já comentado:

    * Uso de Namespace's para todos os elementos e atributos da mensagem.
    * Exclusão de Instruções de Processamento do DTD (Definição do Tipe de Documento) ou DOCTYPE. Geralmente utilizados para validar o XML
    * Uso do elemento <Header /> para WS-*.

* Convenção RPC (Remote Procedure Call):

Endereção como os dados são roteados (Serialização) através da solicitação-resposta da mensagem SOAP.

* Vinculação (Binding):

Por ser um padrão independente do protocolo de transporte, uma mensagem SOAP pode ser trocada em qualquer protocolo sem afetar estrutura ou conteúdo da mensagem. Quando a mensagem SOAP é construída, ela indica explícitamente a vinculação com o protocolo de transporte. Na arquitetura JavaEE é utilizado o protocolo HTTP.


Vamos ao JavaEE --> [[SOAP WebServices | SOAP-WebServices]]