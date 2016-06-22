![](https://www.ntu.edu.sg/home/ehchua/programming/java/images/MVCWebApplication.png)

### Servlet

É um tecnologia Java utilizada para tratar requisições HTTP enviadas por um browser. 

Ciclo de vida:

```java
// Inicia o ciclo de vida do Servlet 
init()
```
```java
// Atende a requisição enviada pelo cliente
service(HttpServletRequest, HttpServletResponse)
```
```java
// finaliza o ciclo de vida
destroy()
```

### Servlet Filter

É um tecnologia Java utilizada para *pré-processamento* de requisições HTTP enviadas por um browser. É possível criar uma cadeia de filtros dentro de uma aplicação Java web.

Ciclo de vida:

```java
// Inicia o ciclo de vida do Servlet 
init()
```
```java
// Filtra a requisição enviada pelo cliente ou por outro filtro
doFilter(HttpServletRequest, HttpServletResponse, FilterChain)
```
```java
// finaliza o ciclo de vida
destroy()
```
