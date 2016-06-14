##HTML
Esta é a página de introdução ao HTML apresentado na aula de desenvolvimento WEB

#### DOCTYPES
Doctype (Document Type Declaration) é o modelo (conjunto de definições) usado na criação da página html definido pela W3C.

Atualmente existem vários doctypes desde modelos que aceitam entre duas versões quando os modelos estritos:

#### Estrutura do HTML 4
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


#### Estrutura do HTML 5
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