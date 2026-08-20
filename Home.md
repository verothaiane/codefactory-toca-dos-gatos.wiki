# Guia de Cadastro de Novos Animais

Bem-vindo à documentação interna da **CodeFactory Solutions** para o projeto **Toca dos Gatos**. 

Este guia define o padrão técnico e de comunicação que a equipe de desenvolvimento deve seguir ao adicionar novos gatos à página principal de adoção, garantindo a organização do projeto.

## 1. Estrutura HTML Padrão
Para adicionar um novo gatinho, você deve copiar o bloco de código abaixo e inseri-lo dentro da `<div class="galeria">` no arquivo `index.html`.

```html
<div class="card">
    <img src="URL_DA_IMAGEM" alt="Foto do gatinho [NOME]" class="card-img">
    <h3>[NOME DO GATO]</h3>
    <p>[DESCRIÇÃO COMPORTAMENTAL]</p>
</div>