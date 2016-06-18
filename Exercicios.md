# Plataforma de Exercícios:

Acesse o [HackerRank](https://www.hackerrank.com/domains/java).

Após submeter o exercício acesse "Submissions" > "View Results" - Copie a URL do browser e envie o link para o instrutor.


**Aula I:**

Resolva:
* [Java Stdin e Stout](https://www.hackerrank.com/challenges/java-stdin-and-stdout-1) ([[ view | Exercício-Java-Stdin-e-Stout]])
* [Int to String](https://www.hackerrank.com/challenges/java-int-to-string) ([[ view | Exercício-Int-to-String]])
* [Generics](https://www.hackerrank.com/challenges/java-generics) ([[ view | Exercício-Generics]])
* [Comparator](https://www.hackerrank.com/challenges/java-comparator) ([[ view | Exercício-Comparator]])
* [Abstract Class](https://www.hackerrank.com/challenges/java-abstract-class) ([[ view | Exercício-Abstract-Class]])
* [Interfaces](https://www.hackerrank.com/challenges/java-interface) ([[ view | Exercício-Interfaces]])
* [Try-catch](https://www.hackerrank.com/challenges/java-exception-handling-try-catch) ([[ view | Exercício-Try-catch]])

**Aula II:**
Esta é a interface gráfica antiga do formulário de avaliação:
![Interface Antiga](https://raw.githubusercontent.com/Treinamento-Tools/material-treinamento/master/prototipo-antigo.png )

Construir uma interface utilizando a biblioteca bootstrap. Esta interface nova deve ser separada em 4 seções: Importação de arquivo, Informações Gerais, Avaliação do Profissional e Conclusão

1 - Construa as 4 abas das funcionalidades em uma pagina inicial (vide exemplo abaixo).

2 - Separar estas quatro seções em 4 arquivos distintos dentro do projeto que construímos em aula.
 
3 - Unir todos os arquivos em cada seção de uma aba.


Para auxílio no exercício, user a documentação do twitter bootstrap: http://getbootstrap.com/components/#nav-tabs
```html
<ul class="nav nav-tabs" role="tablist">
    <li role="presentation" class="active">
        <a href="#passo1" data-toggle="tab" aria-controls="passo1" role="tab" title="Step 1">
            <span class="round-tab">
                <i class="glyphicon glyphicon-folder-open"></i>
            </span>
        </a>
    </li>
    <li role="presentation">
        <a href="#passo2" data-toggle="tab" aria-controls="passo2" role="tab" title="Step 2">
            <span class="round-tab">
                <i class="glyphicon glyphicon-tags"></i>
            </span>
        </a>
    </li>
</ul>

<div class="tab-content">
    <div class="tab-pane active" role="tabpanel" id="passo1">
        <h1>Tab1</h1>
    </div>
    <div class="tab-pane" role="tabpanel" id="passo2">
        <h1>Tab2</h1>
    </div>
    
</div>
```


Exemplo de tela construída: 
![Interface Nova imp](https://raw.githubusercontent.com/Treinamento-Tools/material-treinamento/master/importacao-arquivo.png)
![Interface Nova](https://raw.githubusercontent.com/Treinamento-Tools/material-treinamento/master/prototipo-novo.png)

O que deve ser exercitado (obrigatório):
- Uso da grid do bootstrap e tratamento de estilos CSS próprios.
- Uso de formulários do bootstrap.
- Uso de ícones e tipografia.
- Usar Abas para separar as funcionalidades, Por exemplo:
![Tabs](https://raw.githubusercontent.com/Treinamento-Tools/material-treinamento/master/tabs.png)
- tags: ```html <form>, <input type="text">, <input type="date">, <button> ```


Algumas considerações:
    - Neste exercício não serão avaliadas técnicas JavaScript para adicionar comportamento no formulário visto que o mesmo visa o uso da biblioteca sem dar fluxo total na funcionalidade.
    - O exercício em questão considera o uso de scripts já desenvolvidos e disponíveis como no http://bootsnipp.com/ desde que a intenção seja de aprimorar a interface gráfica apresentando mais experiência ao usuário.


