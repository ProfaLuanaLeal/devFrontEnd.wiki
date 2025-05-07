## 1. Introdução ao JavaScript

### O que é JavaScript?

JavaScript é uma linguagem de programação usada principalmente para criar interatividade em páginas da web. É uma das três tecnologias principais do desenvolvimento front-end, junto com HTML e CSS.

## 2. Estrutura Básica

### Exemplo de Código

html

Copiar

Ver todos

```
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript Descomplicado</title>
</head>
<body>
    <h1>Olá, Mundo!</h1>
    <button id="botao">Clique em mim</button>

    <script>
        document.getElementById('botao').onclick = function() {
            alert('Você clicou no botão!');
        };
    </script>
</body>
</html>

```

html 1

Abrir na tela

### Explicação

- **HTML**: Define a estrutura da página.
- **JavaScript**: Adiciona interatividade. O exemplo acima exibe um alerta quando o botão é clicado.

## 3. Conceitos Básicos

### Variáveis

Utilize `let`, `const` e `var` para declarar variáveis.

javascript

Copiar

`let nome = 'João';
const idade = 30;`

### Funções

Defina funções para organizar o código.

javascript

Copiar

`function saudacao() {
    console.log('Olá, ' + nome);
}
saudacao();`

### Condicionais

Use condicionais para tomar decisões.

javascript

Copiar

`if (idade >= 18) {
    console.log('Maior de idade');
} else {
    console.log('Menor de idade');
}`

### Laços de Repetição

Utilize loops para repetir ações.

javascript

Copiar

`for (let i = 0; i < 5; i++) {
    console.log('Contagem: ' + i);
}`

## 4. Manipulação do DOM

### Selecionando Elementos

javascript

Copiar

`const titulo = document.querySelector('h1');
titulo.textContent = 'Título Alterado!';`

### Adicionando Eventos

javascript

Copiar

`document.getElementById('botao').addEventListener('click', function() {
    alert('Botão clicado!');
});`

## 5. Trabalhando com Arrays

### Criando e Manipulando Arrays

javascript

Copiar

`let frutas = ['maçã', 'banana', 'laranja'];
frutas.push('uva'); // Adiciona 'uva'
console.log(frutas);`

## 6. Dicas e Boas Práticas

- **Consistência**: Use sempre `let` e `const` em vez de `var`.
- **Nomes Descritivos**: Dê nomes claros às variáveis e funções.
- **Comentários**: Comente seu código para facilitar a compreensão.

## 7. Recursos Adicionais

- **MDN Web Docs**: [[Documentação do Mozilla](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
- **W3Schools**: [[Tutorial de JavaScript](https://www.w3schools.com/js/)](https://www.w3schools.com/js/)
- **Codecademy**: [[Curso de JavaScript](https://www.codecademy.com/learn/introduction-to-javascript)](https://www.codecademy.com/learn/introduction-to-javascript)
