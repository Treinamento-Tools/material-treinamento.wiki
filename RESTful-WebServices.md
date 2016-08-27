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

* **Level 1**

Referência: [Richardson Maturity Model](http://martinfowler.com/articles/richardsonMaturityModel.html)