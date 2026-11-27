# luciano

## 1. construção de textos e parágrafos com HTML

### A Exemplo:

```html

<p id ='p1' onclick = "mudar_cor()"> Aqui vai qualquer texto ou frase que queira </p>

```

### B. Adicionando CSS  aos parágrafos

#### Exemplo adicionado cores:

```css

#p1{

    color: blue;

}

```

### C. Adicionando javascript aos paragráfos 

#### Exemplo mudando cores

```js

function mudar_cor(){

    document.getelementyid("p1").style.color =  "brown";
}

```

#### observe que o mesmo p1 está repetido no HTML,CSS e javascript!!!


<br>

## 2. construção de titulos e substitulos 

### A. toda pagina possui um tema. para isso, use h1

```html

<h1 id = "h1" onclick ="mudar_h1()"> tema da minha página</h1>

```

<br>

### B. Adicionando CSS ao tema 

#### exemplo adicionando um tipo de capitalização:

```css

#h1{
    
    text-transform: lowercase;

}

```


<br>

### C. adicionando javascript ao tema 

#### exemplo mundando a capitalização padrão do CSS:

```js

function mudar_h1(){
    
    document.getElementByid("h1").styletextTransform = "uppercase";

}

```

### D. toda pagina pode ter subtitulos para cada pedaço de conteudo , assim como um mercado possui um nome para cada corredor. para isso, use h2.

```html

<h2 id = "h2" onclick ="mudar_h2()"> subtitulo da seção frutas</h2>

<h2 id = "h_2" omouseeter= "mudar_h2()"> subtitulo da seção frutas</h2>

```

<br>

### E. adicionando CSS aos subtitulos

#### exemplos adicionais cor de fundo e alterando alinhamento:

```css

#h2{

    background-color: cyan;

}

#h_2{

    text-align: right;

}

```

<br>

### F.adicionando javaScript ao subtitulos

#### exemplo mundando a cor de fundo e o alinhamento padrão do CSS.

```js

function mudar_h2{

    document.getElementByid("h2"). style. backroucolor = "yellow";

}

function mudar_h_2{

   document.getElementByid("h_2"). style. textAlingn = "left";
    
}

```
<br>

## 3. contrução lista ordenadas e desordenada 

<br>

### A) listas ordenadas: agrupar itens que possuem uma relação de ordem cresente ou decrescente entre si.

### exemplo
```html
<h1>seleções nacionais mais vencedoras da copa do mundo FIFA:<h1>

<ol id = "ol1" onclick = "mudar_ol1()">
    <li>brasil - 5</li>
    <li>Alemanha - 4</li>
    <li>Itália - 4</li>
    <li>Argentina - 3</li>
    <li>Uruguai - 2</li>
    <li>frança - 2</li>
    <li>Espanha - 2</li>
    <li>Inglatera - 1</li>
</ol>
```
<br>

### B) customizando com o CSS

#### Exemplo alterando o tipo de ordenamento e sua cor:

```css

#ol{

    list-style-type: lower alpha;

}

#ol1 > li::marker{

color: red;
}
```

<br>

### C) Adicionando interação com o Js.

#### Exemplo modificando o tipo de ordenamento:

```css

function mudar_ol1(){

    document.getElementByid("ol1").style.listStyleType = "decimal",

}

```

<br>

### D) Listas Não ordenadas: agrupar intens que não possuem uma relação de oredem crescente ou decrescente entre si.

```css

#p1{


    color: blue;

}

```

### exemplo 
```html
<h1>os assuntos mais comuns em estatistica</h1>

<ul id = "ul1" onclick ="mudar_ul1()">
    <li>Média</li>
    <li>Moda</li>
    <li>Mediana</li>
    <li>Variancia</li>
    <li>Amostragem</li>
    <li>Desvio padrão</li>
    <li>Intervalo de confiança</li>

</ul>
```

<br>

### E) customizando com o CSS

#### Exemplo alterando o simbolo de destaque ao nome e sua cor:

```css

#ul1{

    list-style-tyle: square;

}



#ul1 > li::marker{

    color: coral;

}

```

<br>

### F) Adicionando interação com o  JS.

#### Exemplo modificando o simbolo de destaque 

```js

function mudar_ul1(){

    document.getElementByid("ul1").style.listStyleType = "circle";

}

```
<br>

## 4. imagens 

<br>

### A) imagens por padrão em um sute:

#### Exemplo
```html
<figure>

<img id ="gif0" onmouseenter ="mudar_gif0()" src= "./imagens/html-css-js.gif"alt="GIF com a diferença entre HTML, CSS e javascript" width="480" height="480">
```
</figure>

### B) Customizando com o CSS

#### Exemplo adicionando arredondamento da borda, opacidade,borrão, e sombreado de uma imagem:

<br>

```css

#gif0{

    border-radius: 30px;
    opacity: 0.8;
    filter: blur(2px) brightness(150%) drop-shadow(10px 10px 1px red);

}
```
<br>

### C) Adicionando interação com JS.

#### Exemplo modificando a imagem:

```js

functin mudar_gif0(){

    document.getElementByid("gif0")style.bordearRadius = "15px";
    document.getElementByid("gif0")style.opactiy = "0.7";
    document.getElementByid("gif0")style.filter = "blur(3px)";
    document.getElementByid("gif0")style.filter = "brightness(70%)";
    document.getElementByid("gif0")style.filter = "drop-shadow(6px 7px 2px coral)";
}

```
<br>

## 5. videos

<br>

### A) videos por padrão em um site 

#### exemlo

```html

<video id="video_0" width ="640" height="360" controls>

 <source src+"videos/moviel.mp4"btype="video="/mp4">

 </video>
```

 <br>

 ### B) Videos vindo do youtube com iframe 

 #### Exemplo:

```html

<iframe width="640" height="360" src="https://www.youtube.com/embed/LX3EKWsInQ"title="COSTA RICA IN 4K 60fps (ULTRA HD)" allowfullscreen>< /iflame>

```
<br>

### C) Customizando com CSS

#### Exemplo adicionando arredondamento da borda e sombreado no video:

<br>

```css
#video_0{

    border-radius: 10x;
    filter: drop-shadow(2px 2px 5px gray);
    
}
```
<br>

## 6.Hiperlinks

<br>

### A) Hiperlinks para outros sites

#### Exemplo abrindo o link em outra aba navegador: 
```html
<nav>

<a id="link_0" href="https://WWW.google.com"target ="_blank">Google</a>

</nav>
```

<br>

```css
/*a aparẽncia padrão do link */
#link_0:link {

    colar: magenta;
    transmition: font-size 2s;

}

/* segundos após o link ser clicado a aparẽncia do link é alterada 
#link_0:visited {

    color: none;
    
}

/* altera a aparẽncia quando o mouse passa por cima (houver) do link */
#link_0:hover {

    color: hotpink;
    font-size:  2em;
    transition: font-size 2s;

}

/* altera a cor no texto momento que o link é clicado com o mouse */
#link_0:active {

    color: none;

}
```