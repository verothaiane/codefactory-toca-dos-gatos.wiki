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
```

## 2. Padrões de Imagem
Para manter a consistência visual da vitrine, atente-se às seguintes regras para a tag `<img>`:
* A imagem deve estar no formato **.jpg** ou **.png**.
* A altura (height) é fixada pelo CSS em `200px`, mas certifique-se de que a imagem original tenha boa resolução para evitar pixelização.
* A propriedade `object-fit: cover;` já está configurada no CSS para garantir o enquadramento automático, então não é necessário forçar tamanhos inline.
* **Acessibilidade:** A tag `alt` é obrigatória e deve descrever brevemente o animal (ex: "Foto da gatinha frajola de olhos verdes").

## 3. Diretrizes de Texto (Tom de Voz)
A tag `<p>` com a descrição de cada animal deve ser concisa (no máximo 3 linhas) e seguir um tom amigável, acolhedor e transparente.
* **Destaque a personalidade:** Informe se o gato é brincalhão, tranquilo, observador ou carente.
* **Necessidades especiais:** Se o animal precisar de cuidados específicos de saúde ou preferir lares sem outros pets, informe de forma clara, mas mantendo a positividade.

## 4. Fluxo de Atualização (Regras DevOps)
Lembre-se do nosso padrão de versionamento para garantir a Integração Contínua:
1. Nunca faça o commit do novo cadastro diretamente na branch `main`.
2. Crie uma branch temporária para a tarefa: `git checkout -b feature/cadastro-[nome-do-gato]`.
3. Após finalizar as edições no HTML, suba as alterações e abra um **Pull Request** no GitHub para a revisão do Analista de Sistemas.