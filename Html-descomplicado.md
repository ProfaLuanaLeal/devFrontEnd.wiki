# Html

[[interactive-content-html-estruturabasica](https://view.genial.ly/62abfe4a32f7b800138e66c5/interactive-content-html-estruturabasica)](https://view.genial.ly/62abfe4a32f7b800138e66c5/interactive-content-html-estruturabasica)

```
<!DOCTYPE html><html>
<head>
    <title>Site da profa leal</title>
</head>
<body>
    Eu sou um desenvolvedor web!
</body>
</html>
```

1. `<!DOCTYPE html>`: é **sempre** a primeira linha e diz ao navegador qual o tipo de documento que ele deve apresentar na tela para o usuário. Nesse caso, nossa tag significa que este é um documento HTML5, a versão mais recente e compatível com todos navegadores modernos;
2. `<html>` e `</html>`: todo o conteúdo de uma página deve ficar entre a tag de abertura e fechamento `html`;
3. `<head>` e `</head>`: o conteúdo desse elemento, com exceção do elemento `title` (que fica visível na janela do navegador, como na imagem do capítulo 2), não aparece para o usuário e geralmente é usado para inserir estilo e códigos relativos ao funcionamento do site, que se comunicam diretamente com o navegador;
4. `<title>` e `</title>`: título da página, visível no nome da aba/janela do navegador;
5. `<body>` e `</body>`: habitat de todos os elementos que são visíveis na tela do usuário. Menus, imagens, links, enfim, tudo que você vê na tela fica aqui dentro.

# **Olá mundo!**

A partir deste capítulo você já poderá se considerar um desenvolvedor web! É o que diz a Wikipedia:

> Desenvolvimento web é o termo utilizado para descrever o desenvolvimento de sites
> 

Vamos criar nosso primeiro site:

1. Na área de trabalho do seu computador, crie uma pasta chamada "meu-site" (note que estamos utilizando as mesmas regras de nomes para arquivos HTML aqui);
2. Abra seu editor de texto e crie um novo arquivo;
3. Copie o seguinte código dentro deste arquivo:

`<!DOCTYPE html><html>
<head>
    <title>Site do Estevan Maito</title>
</head>
<body>
    Eu sou um desenvolvedor web!
</body>
</html>`

1. Altere o título para o seu nome;
2. Salve o arquivo como `index.html`;
3. Abra a pasta "meu-site" se já não estiver aberta e abra o arquivo `index.html` (com dois cliques ou selecione um navegador para *abrir com*).

Aí está! Sua primeira página para o mundo!

Mas o que está acontecendo aqui? Por que preciso escrever tantos "<", "/" e ">"?

Tags, leitor. Leitor, tags.

Tags são usadas em HTML para criar elementos e, assim, **estruturar uma página**. Geralmente, as tags aparecem em pares, uma tag de abertura e outra de fechamento. A tag de abertura consiste no nome do elemento (`title`, por exemplo) cercado por `<` e `>`, resultando em `<title>`, enquanto que a tag de fechamento é praticamente igual, com a exceção de que o nome do elemento (no nosso caso ainda é o `title`) é precedido por `/`, resultando em `</title>`.

Tudo o que estiver entre o `<` da tag de abertura e o `>` da tag de fechamento é considerado um **elemento**. No exemplo acima, `<title>Site do Estevan Maito</title>` é o nosso elemento `title`.

Faça os exercícios propostos para este capítulo em:

# **Estrutura básica**

No capítulo anterior vimos a seguinte estrutura, que é o mínimo para termos um documento HTML:

`<!DOCTYPE html><html>
<head>
    <title>Site do Estevan Maito</title>
</head>
<body>
    Eu sou um desenvolvedor web!
</body>
</html>`

Você já conhece as tags e sabe que uma de suas funções é prover estrutura para a página web, então vamos analisar linha a linha qual o papel de cada tag no documento HTML.

1. `<!DOCTYPE html>`: é **sempre** a primeira linha e diz ao navegador qual o tipo de documento que ele deve apresentar na tela para o usuário. Nesse caso, nossa tag significa que este é um documento HTML5, a versão mais recente e compatível com todos navegadores modernos;
2. `<html>` e `</html>`: todo o conteúdo de uma página deve ficar entre a tag de abertura e fechamento `html`;
3. `<head>` e `</head>`: o conteúdo desse elemento, com exceção do elemento `title` (que fica visível na janela do navegador, como na imagem do capítulo 2), não aparece para o usuário e geralmente é usado para inserir estilo e códigos relativos ao funcionamento do site, que se comunicam diretamente com o navegador;
4. `<title>` e `</title>`: título da página, visível no nome da aba/janela do navegador;
5. `<body>` e `</body>`: habitat de todos os elementos que são visíveis na tela do usuário. Menus, imagens, links, enfim, tudo que você vê na tela fica aqui dentro.

Nenhum desses elementos pode ser repetido.

Faça os exercícios propostos para este capítulo em:

# **Parágrafos**

Abra o arquivo `index.html` que você criou no capítulo anterior e adicione uma linha abaixo de "Eu sou um desenvolvedor web!" dizendo "E eu sou incrível!". Você deverá ter isso dentro do elemento `body`:

`Eu sou um desenvolvedor web!
E eu sou incrível!`

Agora execute novamente o arquivo `index.html`, da mesma forma que foi realizado no passo 6 do capítulo anterior.

Você escreveu exatamente como eu mostrei, não foi? E por que o navegador está mostrando:

> Eu sou um desenvolvedor web!E eu sou incrível!
> 

O problema é que o navegador não reconhece uma nova linha da mesma forma com a qual estamos acostumados em editores de texto (como o Word, por exemplo). Ele simplesmente elimina todos os espaços entre os elementos e apresenta o resultado na tela.

Se você quiser mostrar dois parágrafos, terá que criar dois elementos que digam isso ao navegador. Faremos isso colocando nossas frases dentro das tags `<p>` e `</p>`, que compõem o elemento **parágrafo**.

Altere as duas frases dentro do elemento `body`, no arquivo `index.html`, para que se pareçam com isso:

`<p>Eu sou um desenvolvedor web!</p>
<p>E eu sou incrível!</p>`

Execute o arquivo `index.html` para ver o resultado.

Talvez você já tenha percebido:

- Escrevemos as tags sempre em letras minúsculas;
- Não há espaços entre as tags e o conteúdo delas;
- A menos que o elemento utilizado tenha apenas umas tag, sempre adicione a tag de fechamento.

Faça os exercícios propostos para este capítulo em:

# **Cabeçalhos**

Já sabemos escrever parágrafos, mas imagine se um jornal, um trabalho escolar ou um site tivessem *todo* o seu conteúdo escrito em um mesmo tamanho de fonte. Seria praticamente impossível de localizar diferentes seções no texto. É por isso que utilizamos cabeçalhos.

Cabeçalhos estão disponíveis em HTML em seis níveis, sendo `h1` o mais importante (e maior) e `h6` o menos (e menor).

É aconselhável ter um `h1` por página. Nenhum ou mais que um poderia deixar confuso um visitante sobre qual o tema ou título principal da página. Além disso, buscadores como Google e Bing utilizam os cabeçalhos para criar uma estrutura da página e isso é importante no ranking dos resultados. Com exceção dessa regra, você pode ter quantos cabeçalhos de outros níveis precisar.

Vamos alterar o código do nosso site, no arquivo `index.html`, para mostrar alguns cabeçalhos. Antes da primeira frase, insira um elemento `h1` e, antes da segunda frase, insira um elemento `h2` com o conteúdo que você quiser. O resultado dever ser parecido com isso:

`<h1>Seja bem-vindo ao meu site!</h1>
<p>Eu sou um desenvolvedor web!</p>
<h2>Sobre mim</h2>
<p>E eu sou incrível!</p>`

Veja o resultado no navegador.

Faça os exercícios propostos para este capítulo em:

# **Imagens**

Ao inserir um elemento de imagem no documento HTML, não estamos adicionando a imagem em si, e sim um *caminho* para ela. É como se disséssemos ao navegador: "por favor, coloque neste espaço a seguinte imagem que está disponível neste caminho".

O caminho pode ser a URL para uma imagem em outro site ou a localização dela dentro do nosso servidor. Nesse último caso, digamos que dentro da pasta "meu-site" haja outra pasta chamada "imagens", e dentro dela tenhamos todas as imagens de nosso site. Poderíamos adicionar uma dessas fotos ao documento HTML da seguinte forma:

`<img src="imagens/minha-foto.jpg">`

Onde quer que adicionemos esta imagem, é lá que ela irá aparecer quando apresentada ao usuário, ou seja, será respeitada a ordem em que ela se encontra dentro do documento.

Note que o elemento `img` não possui tag de fechamento! Além disso, este elemento possui um componente que não havia aparecido até agora, o **atributo** `src`. Veremos muitos outros atributos ao longo deste livro, mas saiba por ora que atributos estendem a funcionalidade de um elemento. Nesse caso, além de indicarmos que queremos uma imagem naquele local, estamos dizendo que "queremos esta imagem especificamente".

Crie uma pasta chamada "imagens" dentro da pasta "meu-site", salve a seguinte imagem nela e insira-a no documento HTML com um elemento `img`. Depois, veja o resultado no navegador.

http://i.imgur.com/ixsAXVk.jpg

Também é possível adicionar a imagem inserindo a URL acima diretamente no atributo `src`.

Faça os exercícios propostos para este capítulo em:

# **Tamanho e acessibilidade em imagens**

Agora que temos uma imagem em nosso site, vamos acrescentar alguns detalhes. Começaremos pelo indispensável atributo `alt`. Este atributo é responsável por fornecer ao navegador um texto **alt**ernativo à imagem, dessa forma, caso o navegador falhe em apresentar a imagem ou alguém visite seu site através de um leitor de tela (muito comum entre portadores de deficiências visuais), este texto será apresentado no lugar da imagem. Forneça sempre uma breve descrição da imagem, o suficiente para saber do que se trata sem vê-la.

A imagem anterior ficará assim em nosso site:

`<img src="imagens/minha-foto.jpg" alt="Foto do autor do site">`

Os dois atributos que compõem nossa imagem atualmente (`src` e `alt`) estarão presentes **sempre** em nossas imagens, mas além deles, podemos ter outros atributos opcionais, como altura (`height`) e largura (`width`), que dizem ao navegador qual o tamanho adequado para mostrar a imagem (implicitamente a medida utilizada é o pixel).

Não é aconselhável redimensionar imagens no navegador pois isso afeta a performance do carregamento do site como um todo. Por exemplo, se o arquivo "minha-foto.jpg" tem 100 pixels de altura e 50 pixels de largura e eu gostaria de apresentá-lo com a metade do tamanho, poderia inserí-la no documento HTML da seguinte forma:

`<img src="imagens/minha-foto.jpg" alt="Foto do autor do site" width="50" height="25">`

Note alguns detalhes nesse exemplo:

- O tamanho foi reduzido proporcionalmente;
- Tome cuidado ao trabalhar com alturas e larguras para que a imagem não fique distorcida;
- Fornecendo uma largura e uma altura às imagens, o navegador "reservará" um espaço exatamente daquele tamanho para a imagem enquanto ela não carrega, o que melhora a performance no carregamento do site.

Faça os exercícios propostos para este capítulo em:

# **Listas**

Em HTML há duas opções de listas:

- ordenadas (**o**rdered **l**ists): listas numeradas automaticamente e identificadas pela tag `<ol>`; e
- desordenadas (**u**nordered **l**ists): listas com marcadores e identificadas pela tag `<ul>`.

Cada item da lista (**l**ist **i**tem), tanto para listas ordenadas quanto desordenadas, é identificado pela tag `<li>`.

Sendo assim, adicionaremos uma receita ao nosso site! Listaremos os ingredientes, que não precisam de ordem e os passos que devem ser seguidos em uma ordem específica (não levaremos o bolo ao forno antes de misturar os ingredientes, *eu* acho).

Adicione este trecho de código depois da imagem, no arquivo `index.html`:

`<h2>Bolo Delícia</h2>
<h3>Ingredientes</h3>
<ul>
    <li>2 xícaras de farinha de trigo</li>
    <li>2 ovos</li>
    <li>1/2 xícara de leite</li>
</ul>
<h3>Modo de preparo</h3>
<ol>
    <li>Misture os ingredientes</li>
    <li>Despeje no lixo</li>
    <li>Não repita isso em casa</li>
</ol>`

O exemplo completo (com o código desde o início) está [[aqui](https://jsfiddle.net/estevanmaito/mo0jxLd9/)](https://jsfiddle.net/estevanmaito/mo0jxLd9/).

Execute o arquivo `index.html` e veja o resultado no navegador.

Faça os exercícios propostos para este capítulo em:

# **Links**

A primeira linha, do primeiro capítulo deste livro, diz que HTML significa **Hypertext** Markup Language. Hypertext é o nome complicado para Hyperlink, que é o nome complicado para **link**! Os links são parte fundamental da internet. Através deles podemos ir de um site para outro em apenas um clique ou executar alguma outra funcionalidade dentro do próprio site.

Por padrão, links têm um estilo diferente do texto comum. Eles são azuis e sublinhados.

O elemento a seguir cria um link para o site da Mozilla:

`<a href="https://www.mozilla.org">[Conheça a Mozilla!](https://www.mozilla.org/)</a>`

Que resultará no seguinte elemento em nossa página:

[Conheça a Mozilla!](https://www.mozilla.org/)

Vamos analisar o que compõe um link, em partes:

1. O elemento `<a>` `</a>` representa uma âncora, que será o texto que estiver entre as tags (não dentro da tag de abertura). Ele é responsável por transformar um mero texto ("Conheça a Mozilla!") em um caminho para onde você definir no...
2. atributo `href`, que representa uma **ref**erência a um **h**ypertexto (**h**ypertext **ref**erence), ou simplesmente diz ao navegador: "me leve para:".
3. O conteúdo do atributo `href` pode ser um outro site ou uma página em nosso próprio site (também pode nos conduzir a outro ponto dentro da mesma página, como ainda veremos).

Para criar um link para uma outra página dentro de nosso site, basta indicar o nome do arquivo `.html` que desejamos visitar (similar ao estudado no elemento `img`). Se a página de nosso site encontra-se na mesma pasta do arquivo que está solicitando (digamos que o arquivo `contato.html` esteja junto com o arquivo `index.html`), criamos um link da seguinte forma:

`<a href="contato.html">Fale conosco!</a>`

Caso o arquivo esteja em outro diretório, simplesmente adicionamos o caminho para o arquivo no destino:

`<a href="produtos/smartphone.html">Smartphones</a>`

Aqui vimos apenas texto como conteúdo do link (a âncora), porém, saiba que é possível inserir praticamente qualquer elemento dentro de um link, inclusive imagens, e tornar este elemento interativo. Um breve exemplo que nos levaria à página do Google ao clicar sobre seu logo:

`<a href="https://www.google.com">
    <img src="logo-google.png" alt="Logotipo Google">
</a>`

Faça os exercícios propostos para este capítulo em:

# **Tabelas**

Até a criação do CSS (lá por 1996), usava-se tabelas para criar layouts (rodapés, cabeçalhos, etc.). Se você não está em 1995, sugiro que *nunca* use tabelas para organizar conteúdo em uma página.

Tabelas são criadas com o elemento `table` e precisamos definir a estrutura das tabelas célula a célula, linha a linha.

Cada **linha** é criada utilizando o elemento `tr` (**t**able **r**ow) e cada coluna é criada a partir de células contidas na linha, representadas pelo elemento `td` (**t**able cell/**d**ata).

Uma tabela com duas linhas e duas colunas é criada da seguinte forma:

`<table>
    <tr>
        <td>Linha 1, azul</td>
        <td>Linha 1, vermelho</td>
    </tr>
    <tr>
        <td>Linha 2, azul</td>
        <td>Linha 2, vermelho</td>
    </tr>
</table>`

Insira esta tabela após o link criado no capítulo anterior, no arquivo `index.html` e abra-o no navegador.

O resultado pode parecer um pouco confuso. Apesar de nossas células conterem cores, elas não estão pintadas. Isso só será possível com CSS, na segunda parte do livro. É possível ver também que as células "azuis" formaram a primeira coluna, enquanto que as "vermelhas" a segunda.

Faça os exercícios propostos para este capítulo em:

# **12 - Tabelas avançadas**

Por padrão, o texto dos elementos `td` têm o mesmo estilo de parágrafos, ou seja, em fonte e tamanhos normais. Porém, assim como textos, tabelas também têm cabeçalhos, que neste contexto será o elemento `th` (**t**able **h**eader).

Um cabeçalho é criado simplesmente substituindo um elemento `td` por um `th`:

`<table>
    <tr>
        <th>Cabeçalho coluna 1</th>
        <th>Cabeçalho coluna 2</th>
    </tr>
    <tr>
        <td>Linha 2, azul</td>
        <td>Linha 2, vermelho</td>
    </tr>
</table>`

Um tabela pode ter uma célula que se estende por mais de uma linha. Isso é alcançado com o atributo `rowspan` e a quantidade de células a ocupar. No exemplo abaixo, "Química" ocupará toda a coluna "Segunda-feira".

`<table>
    <tr>
        <th>Segunda-feira</th>
        <th>Terça-feira</th>
    </tr>
    <tr>
        <td rowspan="2">Química</td>
        <td>Matemática</td>
    </tr>
    <tr>
        <td>Matemática</td>
    </tr>
</table>`

Pode-se expandir uma célula por mais de uma coluna também, através do atributo `colspan` e a quantidade de células a ocupar. No exemplo abaixo, "Química" ocupará a primeira linha tanto de "Segunda-feira" quanto de "Terça-feira".

`<table>
    <tr>
        <th>Segunda-feira</th>
        <th>Terça-feira</th>
    </tr>
    <tr>
        <td colspan="2">Química</td>
    </tr>
    <tr>
        <td>Matemática</td>
        <td>Matemática</td>
    </tr>
</table>`

Temos [[este código](https://jsfiddle.net/estevanmaito/mo0jxLd9/1/)](https://jsfiddle.net/estevanmaito/mo0jxLd9/1/) até aqui.

Faça os exercícios propostos para este capítulo em:

# **Formulários**

Uma das principais formas de interação entre um site e seus usuários, é através de formulários. Eles permitem que o usuário faça contato com o site, forneça dados de cartão de crédito para uma compra, cadastre-se em um rede social, entre diversas outras opções.

O elemento essencial para criar um formulário é o `form`. Grande parte dos formulários começa da seguinte forma:

`<form action="/obrigado-contato" method="post">

</form>`

Aqui temos dois atributos analisados em detalhes:

- `action`: define a localização para onde os dados do formulário serão enviados, geralmente algum lugar especificado no servidor onde o site está hospedado. Ao chegar no destino, os dados são tratados e o usuário recebe uma resposta de sucesso ou erro. No lado do servidor, existem várias linguagens de programação que podem ser utilizadas para analisar e processar os dados enviados pelo formulário, entre diversas outras temos: Javascript, PHP, Ruby, C#, Java, Python, etc.
- `method`: define qual o método de envio dos dados do formulário. Pode ser `get` ou `post`.

Ainda sobre o atributo `method` e os valores que ele aceita, usamos `post` quando queremos enviar mais que algumas palavras e de forma mais privada (a solicitação para o servidor é enviada longe dos olhos do usuário comum), enquanto que o método `get` é usado para envio de pequenos formulários, como campos de busca e cadastro de e-mails, quando a solicitação para o servidor é enviada na URL do navegador, como no exemplo abaixo de uma busca no Google sobre "métodos http":

[[https://www.google.com.br/search?q=métodos+http](https://www.google.com.br/search?q=m%C3%A9todos+http)](https://www.google.com.br/search?q=m%C3%A9todos+http)

Faça os exercícios propostos para este capítulo em:

# **Formulários: entrada de texto curta**

Criaremos um formulário simples de contato e, para isso, o usuário precisa de um local para inserir seu nome. Esse local é o elemento `input`.

`<form action="/obrigado-contato" method="post">
    <label>
        Nome:
        <input type="text" name="nome">
    </label>
</form>`

Insira este trecho de código no arquivo `index.html` e veja o resultado no navegador. Experimente clicar sobre o título do campo "Nome". Observe como ao clicar sobre o título, o cursor vai automaticamente para dentro da caixa de texto.

Temos dois elementos novos aqui: `input` e `label`.

Label significa rótulo e é exatamente para isso que este elemento serve. Ele rotula outros elementos e é usado principalmente em formulários para facilitar a usabilidade dos usuários e auxiliar quem depende da acessibilidade de seu site. O texto dentro dele é o texto que antecederá a caixa de texto.

O elemento `input` define uma caixa de texto simples, de apenas uma linha e é ideal para dados curtos como nome, e-mail, telefones, etc. Nosso elemento possui dois atributos:

- `type="text"`: significa que nossa caixa receberá texto do usuário. `type` também pode ter outros valores, entre eles: `number`, `email`, `tel`, `password` (esconde os caracteres) e etc.
- `name="nome"`: o nome do campo que será enviado junto com os dados do formulário. Pode ser qualquer valor, desde que não tenha espaços.

Uma forma alternativa de escrever o código anterior e que tem o mesmo resultado é atribuindo um **id**entificador (`id`) ao `input` e conectando este identificador ao atributo `for`, do `label`.

`<form action="/obrigado-contato" method="post">
    <label for="campoNome">Nome:</label>
    <input type="text" name="nome" id="campoNome">
</form>`

O `id` pode ter qualquer valor, desde que não contenha espaços, seja único no documento inteiro e seja o único ID do elemento em questão. Portanto, no exemplo anterior onde utilizamos "campoNome", poderíamos, para simplificar, utilizar apenas "nome".

Você escolhe qual dos dois modos utilizar.

Faça os exercícios propostos para este capítulo em:

# **Formulários: entrada de texto longa**

Para campos de texto com mais de uma linha (onde um `input` seria insuficiente), usamos o elemento `textarea`.

`<form action="/obrigado-contato" method="post">
    <label>
        Nome:
        <input type="text" name="nome">
    </label>
    <br>
    <label>
        Mensagem:
        <textarea name="mensagem" rows="4" cols="20"></textarea>
    </label>
</form>`

Primeiro, adicionamos um rótulo (`label`) que está conectado ao `textarea` através do atributo `for`. Em seguida, adicionamos o elemento `textarea`. Vamos aos detalhes:

1. Não temos um atributo `type`, já que está explícito no nome do elemento que teremos apenas texto (**text**area);
2. O atributo `name` tem a mesma função já vista;
3. `rows` e `cols` definem quantas **linhas** e **colunas** o campo terá. Se omitidos, o elemento assume um tamanho padrão de acordo com cada navegador;
4. Por fim, mas não menos importante, temos uma tag de fechamento `</textarea>`, coisa que não temos no elemento `input`. Isso porque podemos inserir texto que será carregado por padrão no campo, entre as tags de abertura e fechamento.

A **br**uxaria aqui fica por conta do elemento `br`, que cria uma quebra de linha (line **br**eak) e deixa nosso formulário mais legível (eu disse legível, não bonito). Apesar de apresentá-lo este elemento somente agora, ele pode ser usado em qualquer lugar, desde dentro de um parágrafo ou cabeçalho até entre elementos, como no exemplo acima.

Faça os exercícios propostos para este capítulo em:

# **Formulários: radio buttons**

*Radio buttons* permitem que o usuário selecione apenas uma opção entre várias. Abaixo do `label` do nosso `textarea`, insira o seguinte trecho de código e veja o resultado no navegador.

`<br><br>
O que você está achando deste livro até agora?
<br>
<label>
    <input type="radio" name="qualidade" value="otimo" checked>
    Ótimo
</label>
<label>
    <input type="radio" name="qualidade" value="bom">
    Bom
</label>
<label>
    <input type="radio" name="qualidade" value="razoável">
    Razoável
</label>`

Poucas novidades por aqui.

1. `type`, que era `text`, passou a ser `radio`;
2. O que dá a funcionalidade que queremos de selecionar apenas uma opção entre várias é que todos `radio`s compartilham do mesmo `name`;
3. O atributo `value` é o valor que será enviado ao servidor no momento da submissão do formulário, de acordo com a opção selecionada;
4. O atributo `checked`, no caso de botões radio, só pode ser usado em um elemento e selecionará por padrão este elemento, podendo ser alterado pelo usuário.

Faça os exercícios propostos para este capítulo em:

# **Formulários: checkboxes**

Enquanto que os `radio` buttons permitem a seleção de apenas uma opção, as `checkbox`es (caixas de seleção) não têm limites.

Abaixo do nosso último exemplo, insira o seguinte código e visualize o resultado no navegador:

`<br><br>
Quem além de você poderia aprender HTML e CSS?
<br>
<label>
    <input type="checkbox" name="indicado" value="mãe" checked>
    Mãe
</label>
<label>
    <input type="checkbox" name="indicado" value="pai">
    Pai
</label>
<label>
    <input type="checkbox" name="indicado" value="amigos">
    Amigos
</label>`

Esta frase está ficando frequente. Isso significa que você já tem um conhecimento significativo.

> Sem novidades por aqui.
> 

Faça os exercícios propostos para este capítulo em:

# **Formulários: select**

O elemento de seleção, ou `select` é o elemento ideal para quando o usuário precisa selecionar apenas uma opção entre várias, similar ao `radio` button, mas existem muitas opções ou você quer deixar as opções mais organizadas.

Insira o seguinte trecho de código após as checkboxes do exemplo anterior e execute o arquivo:

`<br><br>
Como você prefere ser chamado(a)?
<br>
<select name="tratamento">
    <option value="senhor">Senhor</option>
    <option value="mestre">Mestre</option>
    <option value="senhora">Senhora</option>
    <option value="deusa" selected>Deusa</option>
</select>`

Aqui temos algumas diferenças em relação aos últimos elementos do formulário:

1. O elemento `select` é o único que contém o atributo `name` e contém todas as opções dentro dele;
2. Cada opção (`option`) tem um valor (`value`) que corresponde ao apresentado ao usuário entre as tags `<option></option>`;
3. Assim como em outros tipos de `input`, podemos apresentar ao usuário uma resposta pré-selecionada, neste caso, usando o atributo `selected` (não confunda com `checked` do `checkbox` e `radio`).

Faça os exercícios propostos para este capítulo em:

# **Formulários: envio**

O envio do formulário é feito através do botão de submissão, ou `submit`. Através dele, quando o usuário envia o formulário, os dados deste são enviados ao servidor (geralmente) para que sejam processados.

Antes da tag `</form>`, adicione um botão para enviar o formulário, execute o arquivo `index.html` no navegador e veja o resultado.

`<br>
<input type="submit" value="Enviar formulário sem noção">`

Talvez este seja o elemento mais simples do formulário. O atributo `type="submit"` indica que este elemento submeterá os dados para o valor que estiver no atributo `action` da tag `<form>`, enquanto que o atributo `value` representa o texto que será visível no botão, ao usuário.

Faça os exercícios propostos para este capítulo em:

# **Formulários: grupos**

Apesar de nosso formulário atual ser bem pequeno, os olhos de alguns usuários podem sangrar com tanta desorganização e falta de estrutura. Sem alterar o estilo dele ainda (veremos em breve como melhorar isso com CSS), usaremos dois elementos muito simples para melhorar a usabilidade deste formulário: `fieldset` e `legend`. Nosso formulário completo, com a adição destes dois elementos ficará da seguinte forma. Faça as alterações necessárias em seu documento HTML e execute-o para visualizar os resultados.

`<form action="/obrigado-contato" method="post">
    <fieldset>
        <legend>Contato</legend>
        <label>
            Nome:
            <input type="text" name="nome">
        </label>
        <br>
        <label>
            Mensagem:
            <textarea name="mensagem" rows="4" cols="20"></textarea>
        </label>
    </fieldset>
    <fieldset>
        <legend>Perguntas</legend>
        O que você está achando deste livro até agora?
        <br>
        <label>
            <input type="radio" name="qualidade" value="Ótimo" checked>
            Ótimo
        </label>
        <label>
            <input type="radio" name="qualidade" value="Bom">
            Bom
        </label>
        <label>
            <input type="radio" name="qualidade" value="Razoável">
            Razoável
        </label>
        <br><br>
        Quem além de você poderia aprender HTML e CSS?
        <br>
        <label>
            <input type="checkbox" name="indicado" value="Mãe" checked>
            Mãe
        </label>
        <label>
            <input type="checkbox" name="indicado" value="Pai">
            Pai
        </label>
        <label>
            <input type="checkbox" name="indicado" value="Amigos">
            Amigos
        </label>
        <br><br>
        Como você prefere ser chamado(a)?
        <br>
        <select name="tratamento">
            <option value="senhor">Senhor</option>
            <option value="mestre">Mestre</option>
            <option value="senhora">Senhora</option>
            <option value="deusa" selected>Deusa</option>
        </select>
    </fieldset>
    <br>
    <input type="submit" value="Enviar formulário sem noção">
</form>`

O que foi feito aqui:

1. Separamos o formulário em duas seções: "contato" e "perguntas";
2. Cada seção é criada a partir de um `fieldset` que circunda os elementos daquele grupo;
3. O nome de cada grupo é atribuído através do elemento `legend`, que está posicionado imediatamente após a tag de abertura do `fieldset`;
4. Com inclusão da "moldura" proporcionada pelo `fieldset`, pudemos eliminar algumas quebras de linha (`br`).

Faça os exercícios propostos para este capítulo em:

# **Indentação**

Ou "da arte de tornar o código legível". Uma das principais virtudes de um bom código não está no que você escreveu e sim no **espaço em branco**. Note que até aqui, todo nosso código foi inserido com um padrão de espaço em branco entre os elementos. O navegador não se importa com este espaço deixado **fora** dos elementos. Portanto, podemos abusar dessa virtude para deixar nosso código melhor organizado.

Veja dois exemplos de organização:

`<!DOCTYPE html><html>
<head>
<title>Meu documento desorganizado</title>
</head>
<body>
<h1>Seja bem-vindo</h1>
<p>Este é o pior site do mundo</p>
<form action="/ilegível" method="post">
<label>
Mensagem
<textarea name="mensagem" rows="3" cols="30"></textarea>
</label>
<input type="submit" value="Enviar">
</form>
</body>
</html>`

`<!DOCTYPE html><html>
<head>
    <title>Meu documento organizado</title>
</head>
<body>
    <h1>Seja bem-vindo</h1>
    <p>Este é o melhor site do mundo (ou pelo menos o mais organizado)</p>
    <form action="/sucesso-garantido" method="post">
        <label>
            Mensagem
            <textarea name="mensagem" rows="3" cols="30"></textarea>
        </label>
        <input type="submit" value="Enviar">
    </form>
</body>
</html>`

Os dois códigos apresentarão o mesmo resultado ao navegador. Em qual dos dois padrões você acredita que será mais fácil fazer alterações, encontrar determinado elemento e encontrar uma tag que você esqueceu de fechar?

A esta organização chamamos de indentação, que nada mais é que organizar de forma hierárquica os elementos. Se um elemento (que chamaremos de pai) tem outro elemento (filho) contido nele, o filho deverá estar localizado alguns espaços à frente. Quantos? Você define o que é melhor. Os espaçamentos mais utilizados variam de dois a quatro espaços ou um "tab". Neste livro, estou utilizando quatro espaços a cada "tab".

Faça os exercícios propostos para este capítulo em:

# **Comentários**

Nem sempre apenas o espaçamento tornará o código mais compreensível. Às vezes você precisa deixar mensagens no código para um colega ou para você mesmo no futuro, sobre o porque de um determinado elemento estar naquela posição ou para descrever melhor para qual seção do código está olhando ou até mesmo para excluir da visualização do navegador um trecho de código sem removê-lo definitivamente do documento HTML.

`<!DOCTYPE html><html>
<head>
    <title>Site do Estevan Maito</title>
</head>
<body>
    <!-- Um comentário de uma linha pode ser escrito assim -->
    <!--
        Um comentário
        com mais de uma
        linha pode ser
        escrito assim.
    -->
    <h1>Seja bem-vindo ao meu site!</h1>
    <p>Eu sou um desenvolvedor web!</p>
    <h2>Sobre mim</h2>
    <!-- O trecho de código abaixo foi substituído até você ser incrível -->
    <!-- O código abaixo não aparecerá no navegador -->
    <!-- <p>E eu sou incrível!</p> -->
    <!-- Mas este irá! -->
    <p>E eu sou legal!</p>
</body>
</html>`

De agora em diante, deixaremos comentários em nosso código, iniciando com `<!--` e terminando com `-->`.

Faça os exercícios propostos para este capítulo em:

# **Seções**

A partir deste capítulo veremos como estruturar nossas páginas de forma semântica e organizada, ou seja, cada elemento é tão descritivo por si só que não há necessidade de apelar para comentários, classes e ids (veremos estes dois em breve) para entender o que ele significa. Estes elementos têm função apenas de **identificar uma determinanda seção com base em sua funcionalidade**.

Uma página muito simples se parece com essa imagem:

[](https://camo.githubusercontent.com/72f5c092c37fe9682256d9e3a09918b526423e7563820172d588b0d3c8bcb70a/687474703a2f2f692e696d6775722e636f6d2f795276514974372e706e67)

Além das facilidades que estas estruturas proporcionam a nós desenvolvedores, elas também auxiliam na acessibilidade, identificando cada seção para programas leitores de tela, por exemplo.

Faça os exercícios propostos para este capítulo em:

# **Seções: cabeçalho e navegação**

O elemento `header` define um cabeçalho. Não confunda este cabeçalho com aqueles que identificam textos, como `h1` e `h2`. O `header` tem o papel de agrupar elementos introdutórios, como logos, alguns menus e títulos, mas sem limitar-se ao topo da página, já que também podemos ter cabeçalhos em artigos e diversos outros lugares da página.

Já o elemento `nav` é responsável por identificar uma seção de navegação. Aqui podem ser agrupados links que levam a outras páginas do site, pequenos formulários de busca, menus e etc.

`<!DOCTYPE html><html>
<head>
    <title>Exemplo de seções</title>
</head>
<body>
    <header>
        <img src="imagens/logo.jpg" alt="Logo da empresa">
        <p>Site oficial da Estevan Corp.</p>
    </header>
    <nav>
        <p>
            <a href="/contato.html">Contato</a>
        </p>
        <p>
            <a href="/sobre-nos.html">Sobre nós</a>
        </p>
    </nav>
</body>
</html>`

Faça os exercícios propostos para este capítulo em:

# **Seções: principal e secundária**

O elemento `main` corresponde ao principal conteúdo da página e deve ser usado apenas uma vez, dentro do `body`. Dentro dele teremos formulários, artigos e tudo mais que considerarmos como conteúdo principal da página.

Conteúdo *à parte* do principal, que não tem relação direta com este, como glossário, biografia do autor, links relacionados, etc., serão englobados pelo elemento `aside`.

`<!-- O código anterior ao body, inclusive, foi omitido para simplificar o exemplo -->
<!-- cabeçalho principal -->
<header>
    <img src="imagens/logo.jpg" alt="Logo da empresa">
    <p>Site oficial da Estevan Corp.</p>
</header>
<!-- navegação do site -->
<nav>
    <p>
        <a href="/contato.html">Contato</a>
    </p>
    <p>
        <a href="/sobre-nos.html">Sobre nós</a>
    </p>
</nav>
<!-- conteúdo principal, formulários de contato, imagens, vídeos -->
<main>
    <h1>Seja bem-vindo</h1>
    <p>Somos uma empresa com mais de 150 anos no mercado [...]</p>
</main>
<!-- conteúdo que faz parte do site mas que não é necessariamente principal -->
<aside>
    <a href="estevan.html">Saiba mais sobre o autor</a>
    <a href="faq.html">Perguntas frequentes</a>
</aside>
<!-- o restante do código também foi omitido -->`

Faça os exercícios propostos para este capítulo em:

# **Seções: artigos e seções genéricas**

O conteúdo de uma página é geralmente dividido em diversos blocos de conteúdo relacionado, mas que não tem um nome específico como navegação, cabeçalho e rodapé por exemplo. Estes blocos podem ser agrupados em seções chamadas de `section`. Uma `section` pode agrupar outros elementos como também pode estar agrupada dentro de outros elementos, como um `article`, que define um artigo.

`<!-- seção de artigos -->
<section>
    <h2>Artigos</h2>
    <article>
        <h3>HTML é incrível</h3>
        <section>
            <p>Postado em: 20/06/2017</p>
        </section>
        <p>Desenvolva sites e mostre seu poder!</p>
    </article>
    <article>
        <h3>Aprenda a criar sites</h3>
        <p>Criar um site é mais simples do que parece.</p>
    </article>
</section>`

Faça os exercícios propostos para este capítulo em:

# **Seções: rodapé e divs**

Direitos autorais, informações de contato e links úteis também têm um elemento específico para repousar no HTML, é o `footer` (rodapé). Assim como o `header`, a utlização do rodapé não se limita ao final da página, já que podemos ter notas ao final de um artigo, um botão de curtir depois de uma foto, etc.

`<!-- Exemplo de utilização de um footer -->
<footer>
    Todos os direitos reservados a Estevan Maito.
</footer>`

Por fim, temos o controverso elemento `div` (de **div**isão). É muito comum encontrar sites em que **nenhum** dos elementos vistos anteriormente são usados e temos apenas `divs` para separar o conteúdo. Até a introdução da última especificação do HTML, a 5 (o famoso HTML5), não havia outro meio de dividir e organizar o conteúdo senão com `div`. Hoje, já podemos escrever código muito mais claro com o auxílio das seções vistas anteriormente, mas podem existir momentos em que nenhum daqueles elementos se encaixa, como um bloco de botões para redes sociais ou um bloco de elementos que deve ser agrupado unicamente para alterar seu estilo, por exemplo. Nestes casos, pode-se usar `div`.

`<div>
    <p>Um parágrafo que precisa de um estilo único. O diferentão.</p>
</div>`

Faça os exercícios propostos para este capítulo em:

# **ID**

Vimos brevemente o uso de `id`  para conectar um `label` a `inputs`. O `id` define um **id**entificador **único** no elemento que deve ser único também no documento HTML inteiro. Os valores válidos para um `id` são: letras, números, "_", "-" e ".".

Os principais usos do `id` são para identificação de estilos (usando CSS), em algum script e links internos (visto no próximo capítulo).

`<!-- Um bom exemplo de uso de id -->
<p id="erro">Tente novamente mais tarde</p>

<!-- Péssimo uso do id -->
<p id="meu paragrafo">Não espere que funcione como deveria...</p>`

Faça os exercícios propostos para este capítulo em:

# **Links internos**

Já vimos como criar links para outras páginas, tanto dentro de nosso site quanto para outros sites, mas existe mais uma possibilidade que o link nos dá, que é a de criar links dentro da própria página.

Esse tipo de link é muito comum e auxilia os usuários da nossa página a se localizar e navegar mais rápido por ela.

Adicione o seguinte código ao arquivo `index.html`. A primeira linha deve ser inserida imediatamente abaixo da tag `<body>` enquanto que a última, imediatamente antes da tag `</body>`. Feito isso, visualize o resultado no navegador e experimente clicar no link criado no começo da página.

`<!-- linha a ser inserida após a tag <body> -->
<a href="#fim">Ir para o fim da página</a>

<!-- linha a ser inserida antes da tag </body> -->
<p id="fim">Você chegou ao fim!</p>`

O valor do atributo `href` do link acima é igual ao valor do `id` que queremos como destino (nesse caso o destino será o elemento `<p>` com `id="fim"`), acrescido de `#` no começo.

Faça os exercícios propostos para este capítulo em:

# **Áudio e vídeo**

Adicionar áudio e vídeo a uma página vem junto com alguns problemas de compatibilidade entre os navegadores. Isso quer dizer que se o seu objetivo for atingir o máximo de pessoas possíveis para um vídeo ou áudio, talvez você acabe com diversos arquivos apenas para tocar um "bip". Neste livro, manteremos nosso foco em atingir o melhor resultado usando o mínimo de código possível e isso implica em usar apenas um formato para cada mídia: `.mp3` para áudio e `.mp4` para vídeo.

Como criar estes arquivos foge do escopo do livro.

`<audio src="exemplo.mp3" controls></audio>
<video src="exemplo.mp4" width="360" height="240" controls></video>`

Com exceção das próprias tags, quase tudo aqui é conhecido, com exceção do atributo `controls` que, quando presente, adiciona controles (play, pause, barra de tempo, etc.) ao áudio ou vídeo em que for adicionado.

A forma mais segura (e menos custosa) de inserir mídia a uma página é utilizar serviços específicos que disponibilizam seu conteúdo de forma muito fácil, como a opção de incorporar vídeos do YouTube, por exemplo.

Faça os exercícios propostos para este capítulo em:

# **Iframes**

Iframes são responsáveis por carregar páginas web dentro de outras páginas web. Tome cuidado com as páginas que são carregadas dentro de sua página, ou melhor, evite ao máximo fazer isso. Iframes trazem consequências sérias em performance, acessibilidade e segurança. Dados sensíveis podem ser capturados por hackers através de um iframe. Um exemplo muito comum para o uso de iframe é incorporar vídeos do YouTube à página.

`<!-- o próprio YouTube fornece o código pronto -->
<iframe src="https://www.youtube.com/embed/boanuwUMNNQ" width="420" height="315" allowfullscreen></iframe>`

Aqui temos atributos praticamente iguais aos de uma imagem, com exceção do `allowfullscreen`, que dá permissão para a execução do vídeo em tela cheia.

Caso seja imprescindível utilizar um `iframe` que insira uma página de outro site ao seu, use o atributo `sandbox`. Este atributo bloqueia a execução de scripts, formulários, popups, etc., a partir do `iframe`. Não torna o elemento 100% seguro, mas dificulta o caminho do atacante.

`<iframe src="https://developer.mozilla.org" width="100%" height="400" sandbox></iframe>`

Faça os exercícios propostos para este capítulo em:

# **Blocos e linhas**

Cada elemento, por padrão, pode ser apresentado em uma de duas formas ao usuário: em bloco (`block`) ou em linha (`inline`).

Elementos de bloco criam uma nova linha e lá se estabelecem. Sem alterar suas propriedades com CSS, eles não terão nada ao seu lado. Exemplos desses elementos são: `div`, `p`, `h1` e todos os demais cabeçalhos, `footer` e todos os outros elementos dos capítulos de seções, `form`, `ul`, entre outros.

Elementos em linha não criam uma nova linha. Por padrão, mesmo que coloquemos seus códigos um abaixo do outro, eles serão apresentados lado a lado. Exemplos são: `input`, `img`, `a`, `span`, entre outros.

`<h1>Cabeçalhos são blocos</h1>
<p>Parágrafos também</p>

<!-- inputs são elementos em linha -->
<input type="text">
<img src="bem-como-imagens.jpg" alt="Imagem em linha">
<a href="#">Link são elementos em linha e podem aparecer dentro de parágrafos!</a>

<!-- porém, um elemento só é em linha em relação ao contexto em que está inserido -->
<div>
    <a href="#">Sou em linha, mas estou dentro de um bloco!</a>
</div>
<div>
    <input type="text">
    <a href="#">Estou na mesma linha do input, mas separado do link acima.</a>
</div>`

Aprenderemos formas de mudar esse comportante em seguida com CSS!

Faça os exercícios propostos para este capítulo em:

# **Mais texto**

Os seguintes elementos alteram o estilo do texto:

- `em`: torna o trecho itálico, sinalizando ênfase;
- `strong`: torna o texto negrito;
- `mark`: marca o texto em amarelo;
- `u`: sublinha o texto.

Adicione o seguinte trecho de código ao arquivo `index.html` e visualize os resultados no navegador.

`<p>Este texto é <em>itálico</em>.</p>
<p>Este texto é <strong>negrito</strong>.</p>
<p>Este texto está <mark>marcado</mark>.</p>
<p>Este texto está <u>sublinhado</u>.</p>`

Faça os exercícios propostos para este capítulo em:

# **Meta tags**

Meta tags são elementos invisíveis ao usuário, que se comunicam diretamente com o navegador, e que não podem ser representadas por outro elemento HTML.

Saiba que existem diversos formatos e utilidades para as meta tags. Exploraremos aqui seu uso mais básico.

Insira o seguinte código dentro do elemento `head`; É lá que ele ficará em todos os casos.

`<meta charset="utf-8">
<meta name="description" content="A melhor página do mundo, para os melhores usuários do universo. Aqui você encontra tudo sobre ABC.">`

A primeira tag informa ao navegador qual conjunto de caracteres estamos utilizando (`charset`). As chances são grandes de que você sempre utilizará o valor `utf-8`.

A última, dá uma breve introdução ao conteúdo que será encontrado na página e é utilizada principalmente pelos mecanismos de busca para complementar o resultado para seu site.

Ao final do livro criaremos uma página de exemplo com outras `meta`. Por enquanto, estas serão o suficiente.

Faça os exercícios propostos para este capítulo em:

# **Validando HTML**

É fundamental testar seu código HTML contra os padrões da linguagem. Este passo pode te mostrar problemas que você não tinha percebido enquanto escrevia seu código e ainda garante que este está em conformidade com o que os navegadores esperam receber, ou seja, seu código será apresentado ao usuário da forma que você espera.

A principal ferramenta para realizar esta validação é desenvolvida pelo próprio comitê responsável pelo desenvolvimento dos padrões da Web (World Wide Web Consortium, ou W3C), e está disponível gratuitamente no endereço abaixo:

https://validator.w3.org/

Treinar:

# https://www.w3schools.com/html/html_editor.asp