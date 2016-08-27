### REST (REpresentational State Transfer)

É uma arquitetura simples, leve, escalável e flexível para serviços web baseada em disponibilidade de recursos, utilizando os requests HTTP (GET, POST, DELETE, PUT). Esses recursos são acessados utilizando URIs (Uniform Resource Identifiers).

Em um RESTful Web Service não existe uma definição padrão de como devem ser formatados os parâmetros de request e response, podem ser xml, text plain, imagem, ou um objeto JSON (JavaScript Object Notation); sendo JSON o mais comun utilizado atualmente.

Resumidamente, uma arquitetura de serviços REST deve seguir os seguintes princípios:

* Identificação de recursos através de URIs.
* Os recursos devem oferecer operações de CRUD através dos métodos HTTP: PUT, GET, POST, and DELETE.
    * POST - **C**REATE 
    * GET - **R**EAD
    * PUT - **U**PDATE
    * DELETE - **D**ELETE
* Não existe uma definição para as mensagens (response), os recursos devem ser auto-explicativos.
* Guardam estados através das URIs.

### O modelo de Richardson (Estado da arte)

![](http://martinfowler.com/articles/images/richardsonMaturityModel/overview.png)

* **Level 0**

Nível mais imaturo de um sistema baseado em serviços RESTful. Os recursos são utilizados como RPC (Remote Procedure Call) sem uma utilização apropriada dos mecanismos da web. 

Ex.: Um mesmo endpoint é utilizado para todas as operações em um serviço através do método POST. Como os serviços SOAP mas sem a padronização de envelope e uso obrigatório de XML.

* **Level 1**

Primeiro passo para maturidade. Os recursos possuem uma melhor separação (URI) e não somente um endpoint.

Ex.: Um endpoint é utilizado para cada uma das operações em um serviço, mas ainda utilizando somente método POST.

* **Level 2**

No nível 2 do modelo os recursos passam a ser acessados utilizando métodos HTTP adequados para cada operação. É um nível mais maduro.

É o modelo utilizado por API atualmente.

* **Level 3**

O último nível de maturidade do modelo de Richardson segue o conceito de HATEOAS (Hypertext As The Engine Of Application State), que permite para a aplicação um auto-conhecimento como uma máquina de estado.

Os recursos continuam tratando conforme o nível 2, mas no retorno das mensagens das operações são fornecidos links para mostrar qual o próximo passo (recurso) que a aplicação poderá utilizar.

Ex.: 
```
GET /api/pessoa/

[ { 
      pessoa: { "nome": "Joao", id: 123},
      links: [{
                 "rel": "self",
                 "href": "/api/pessoa/123"
              }, {
                 "rel": "documentos",
                 "href": "/api/pessoa/123/documentos"
             ]
  },
  ....
]
```
Referência: [Richardson Maturity Model](http://martinfowler.com/articles/richardsonMaturityModel.html)

### **Documentação de API**

* [Swagger](http://swagger.io/)
