# Bootstrap

[[Bootstrap](https://getbootstrap.com/)](https://getbootstrap.com/)

# Aula: Aprendendo Bootstrap com uma Receita

## Ingredientes

- **1 xícara de Conhecimento Básico em HTML**
- **1/2 xícara de CSS**
- **1/4 xícara de JavaScript (opcional, mas recomendado)**
- **1 pacote de Bootstrap (download ou CDN)**
- **1 IDE ou editor de texto (como Visual Studio Code ou IDX.google)**

## Modo de Preparo

### Passo 1: Preparando a Cozinha

1. **Escolha um local**: Abra seu editor de texto ou IDE.
2. **Crie uma nova pasta**: Nomeie como `minha-receita-bootstrap`.

### Passo 2: Montando a Estrutura

href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css"

```html
!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Página Bootstrap</title>
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.2/css/bootstrap.min.css">
</head>
<body>

    <nav class="navbar navbar-expand-lg navbar-light bg-light">
        <a class="navbar-brand" href="#">Minha Página</a>
        <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
            <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
            <ul class="navbar-nav">
                <li class="nav-item active">
                    <a class="nav-link" href="#">Home <span class="sr-only">(atual)</span></a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#">Sobre</a>
                </li>
            </ul>
        </div>
    </nav>

 
</body>
</html>
```

CSS

```css
.video-container{
    position: relative;
    overflow: hidden;
    padding-top:56.25% ; /*Proporção 16:9*/
    max-width: 100%;
    margin:0 auto;
}

.video-container iframe{
    position:absolute;
    top:0;
    left:0;
    width: 100%;
    height: 100%;
}
```

Passo 3 Tempero :