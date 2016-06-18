##HTML
Esta é a página de introdução ao HTML apresentado na aula de desenvolvimento WEB
![Infográfico HTML](https://raw.githubusercontent.com/Treinamento-Tools/material-treinamento/master/html_5_infografico.png)

#### DOCTYPES
Doctype (Document Type Declaration) é o modelo (conjunto de definições) usado na criação da página html definido pela W3C.

Atualmente existem vários doctypes desde modelos que aceitam entre duas versões quando os modelos estritos:
```html

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">

<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/frameset.dtd">

<?xml version="1.0" encoding="UTF-8"?> 
    <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"            
     "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd"> 
   <html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
```



**_HTML 5 não exige mais doctype pois não usa mais SGML_**



#### Estrutura do HTML 4
```html
    <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"
        "http://www.w3.org/TR/html4/strict.dtd">
    <html>
        <head>
            <meta charset="UTF-8">
            <title>
                Página inicial
            </title>
        </head>
        <body>
                <div id="header">
                        Cabeçalho da Pagina
                </div>
                <div id="menu">
                        Menu inicial
                </div>
                <div id="content">
                        Conteúdo
                </div>
                <div id="post">
                        Post
                </div>
                <div id="footer">
                        Rodapé
                </div>
        </body>
    </html>
```

#### Estrutura do HTML 5
```html
    <!DOCTYPE html>
    <html lang="pt-br">
        <head>
            <meta charset="UTF-8">
            <title>Título da Página</title>
        </head>
        <body>
            <header>
                Cabeçalho
            </header>
            <nav>
                Menu Inicial
            </nav>
            <article>
                Post
            </article>
            <section>
                Conteudo
            </section>
            <footer>
                Rodapé
            </footer>
        </body>
    </html>
```
***


###### SVG - Scalable Vector Graphic - Estático
```html
<svg width="100" height="100">
  <circle cx="50" cy="50" r="40" stroke="green" stroke-width="4" fill="yellow" />
</svg>

<svg width="400" height="180">
  <rect x="50" y="20" rx="20" ry="20" width="150" height="150"
  style="fill:red;stroke:black;stroke-width:5;opacity:0.5" />
</svg>
```

###### CANVAS - Gráficos 2D/3D com uso de javascript - dinâmico
```html
<!DOCTYPE html>
<html>
    <body>
        <canvas id="myCanvas" width="200" height="100" style="border:1px solid #c3c3c3;">
        Your browser does not support the HTML5 canvas tag.
        </canvas>
        <script>
        var c = document.getElementById("myCanvas");
        var ctx = c.getContext("2d");
        ctx.fillStyle = "#FF0000";
        ctx.fillRect(0,0,150,75);
        </script>
    </body>
</html>
```


#### CSS
Cascading Style Sheets - Documento de estilos baseados no DOM - Document Object Model - que é referenciado (linkado) por uma página para descrever como estilo da página será.
```css
    seletor [, seletor2, ...][:pseudo-class] {
        propriedade: value;
        [outra propriedade: value2;  ...]
    }
    /* comentário */
```

**Seletores:**
- Classe: .elemento
- Identificador: #idElemento
- De tipo: a, h1, td, th, body

**Pseudo Classes:**
- :hover
- :link
- :visited
- :last-child
- :first-child
- :nth-child(numero)
- :nth-last-child(numero)
- seletor1 + seletor2

#### CSS3
```css
   border-radius:[tamanho];  /* bordas arredondadas */
      border-radius:5px;
   box-shadow:[topo] [esquerda] [borrão] [cor];  /* sombra */
      box-shadow:2px 2px 2px #000;
   text-shadow:[topo] [esquerda] [borrão] [cor];  /* sombra em letras */
      text-shadow:2px 2px 2px #000;
   opacity:[valor];  /* transparência */
      opacity:0.5;
   word-wrap:[definição]; /* quebra de palavra (quando ela ultrapassa o tamanho do elemento) */
      word-wrap:break-word;
   background-size:[largura] [altura];  /* especifica o tamanho do plano de fundo */
      background-size:100px 80px;
```

##### Transformações

###### Translations
```css
div {
  /* Move o elemento no eixo horizontal */
  transform: translateX(50px);
}
```

###### Rotação
```css
div {
   transform: rotate(-10deg);
}
```
##### Scale
```css
div { 
   transform: scale(1.2);
}
```

#### Document Object Model - DOM
![Arvore do DOM (Document Object Model)](https://raw.githubusercontent.com/Treinamento-Tools/material-treinamento/master/arvore-dom-2.gif)

#### Javascript
- Linguagem de script que manipula o DOM.
Variáveis:
```js
   var variavel = "";
   variavel = 10;
   variavel = 10.4;
```
Sem tipagem!

##### Objetos (objetos! e não classes!):
```js
    var Produto = function (nome, valor) {
        this.nome = nome;
        this.valor = valor;
        this.descrever = function () {
            console.log('O produto ' + this.nome + ' custa ' + this.valor + ' reais');
        }
    };
    var vinho = new Produto('vinho', 18.5);
```
Ao criar um objeto usando a função acima, o método sempre é criado ocupando a memória;
E se pudéssemos criar métodos (funções em comum) entre os objetos de determinado tipo?
##### Prototype!
```js
    Produto.prototype.descrever = function () {
        console.log('O produto ' + this.nome + ' custa ' + this.valor + ' reais');
    }
```

##### Manipulação do DOM
```js
var elemento = document.getElementById("identificacao");
var elementos = document.getElementsByName("nome-dos-elementos");
var spans = document.getElementsByTagName("span");
var elementos = document.getElementsByClassName("nome-da-classe");
elem.childNodes     // lista completa de filhos
var link = document.getElementById("um-link-qualquer");
console.log(link.href);
var elem = document.createElement("li");
var texto = document.createTextNode("mais um item");
lista.appendChild(elem);
```
#### Twitter Bootstrap
Conjunto de componentes CSS e HTML com JavaScript para desenvolver aplicações web que podem ser responsivos.

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```
Primeira coisa para ativar responsividade é usarmos a metatag viewport definindo a largura inicial como a do dispositivo automaticamente com escala inicial de 1


#####GRID:

 - Container:
   Elemento que envolve todo o conteúdo da página. No framework existem dois tipos:
     - container-fluid: tamanho fluído (width:100%) que aumenta ou diminui de acordo com o viewport.
     - container: tamanho fixo respeitando uma centralização / deixando espaços entre as páginas
 - A largura de todo o site é divido em 12 colunas - os espaços são calculados assim.
```html
<section class="col-xs-12 col-sm-12 col-md-8 col-lg-8">
</section>
```
onde:
```css
col-xs-12 //  Extra small devices (Phones) (<768px)
col-sm-12 //  Small devices Tablets (≥768px)
col-md-8 // Medium devices Desktops (≥992px)
col-lg-8 // Large devices Desktops (≥1200px)
```

![Bootstrap CS](https://raw.githubusercontent.com/Treinamento-Tools/material-treinamento/master/bootstrap-cheat-sheet.png)

##### Referências
Document Object Model Explicado com JS - http://www.devfuria.com.br/javascript/dom/

Seletores CSS - http://code.tutsplus.com/pt/tutorials/the-30-css-selectors-you-must-memorize--net-16048

Tutoriais simples sobre todos os padrões W3C - http://www.w3schools.com/

Twitter Bootstrap - http://getbootstrap.com

Twitter Bootstrap Cheat Sheet - http://creativealive.com/master-cheat-sheet-twitter-bootstrap-3-pdf-download/