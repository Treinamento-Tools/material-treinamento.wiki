### JAX-RS

JAX-RS é uma especificação Java EE baseada em anotações para facilitar o desenvolvimento de serviços RESTful.

As classes que definem os recursos REST podem ser POJOS ou EJB. E a especificação ainda dá suporte à injeção de dependência com [CDI](https://docs.oracle.com/javaee/7/tutorial/cdi-basic.htm).

É necessário que a implementação esteja empacotada em um artefato web (.war) diferente do SOAP webservice.

* Uso básico:

```java

@Stateless // Pode ser um POJO ou um EJB Stateless
@Path("/pessoa") // Define a root path do serviço pessoa
public class PessoaEndpoint implements Serializable {

    @Path("/")
    @GET // quando chamado via o método GET
    @Produces("application/json") // Define o tipo de retorno
    public Response search() {
        return Response.ok(pessoaService.searchAll()).build();
    }
    
    @Path("/")
    @POST // quando chamado via o método POST
    @Produces("application/json") // Define o tipo de retorno
    @Consumes("application/json") // Define o tipo de parametro que virá do cliente
    public Response create(Pessoa pessoa) {
        return Response.ok(pessoaService.create(pessoa)).build();
    }

    @Path("/")
    @PUT // quando chamado via o método PUT
    @Produces("application/json") // Define o tipo de retorno
    @Consumes("application/json") // Define o tipo de parametro que virá do cliente
    public Response update(Pessoa pessoa) {
        return Response.ok(pessoaService.update(pessoa)).build();
    } 

    @Path("/{id}") 
    @GET // quando chamado via o método GET
    @Produces("application/json") // Define o tipo de retorno
    public Response find(@PathParam("id") Long id) { // Uma alternativa seria 
                                                     // utilizar @QueryParam("id")
                                                     // nesse caso, não é necessário 
                                                     // o valor {id} no @Path
        return Response.ok(pessoaService.findById(id)).build();
    }

    @Path("/{id}")
    @DELETE // quando chamado via o método DELETE
    @Produces("application/json") // Define o tipo de retorno
    @Consumes("application/json") // Define o tipo de parametro que virá do cliente
    public Response delete(@PathParam("id") Long id) {
        return Response.ok(pessoaService.delete(id)).build();
    } 
}

```
O exemplo acima será acessado confome demostrado abaixo:

GET /api/pessoa -- Retorna a lista de pessoas

GET /api/pessoa/12 -- Retorna uma pessoa com id eq 12 -- se utilizado @PathParam
OU
GET /api/pessoa/?id=12 -- Retorna uma pessoa com id eq 12 -- se utilizado @QueryParam

POST /api/pessoa/ -- Cria um novo registro para pessoa que deve ser enviada como data entity.

PUT /api/pessoa/ -- semelhante ao post, utilizado para atualizar o registro de pessoa.

DELETE /api/pessoa/12 -- Remove o registro de pessoa com id eq 12.

Referência:
[JAX-RS](https://docs.oracle.com/javaee/7/tutorial/jaxrs.htm#GIEPU)

* **Configurando web.xml**

```xml
<servlet-mapping>
    <servlet-name>javax.ws.rs.core.Application</servlet-name>
    <url-pattern>/api/*</url-pattern>
</servlet-mapping>
```

* **Web Application Description Language**

Padrão utilizado para especificar os recursos RESTful disponíveis em uma aplicação.
[WADL](https://www.w3.org/Submission/wadl/)