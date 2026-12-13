# O Último Lançamento

## Por que foi criada

A página foi criada para oferecer uma interface simples e imersiva para jogar uma campanha de RPG. O visual foi planejado no Figma e desenvolvido com apoio de inteligência artificial.

## O que faz

Mostra a cena e a narração da campanha, a ficha do personagem, a mochila e as ameaças. Também permite escrever e enviar ações e rolar um dado d20 em 3D.

## Arquivos

- `jogo.html`: estrutura da página
- `jogo.css`: visual e responsividade
- `jogo.js`: dado, ficha e comunicação com o servidor

## Como abrir

O `jogo.js` é um módulo, então a página não funciona abrindo o arquivo direto (`file://`). Use um servidor local:

```
cd pagina-de-jogo
python3 -m http.server 8080
```

Depois abra `http://localhost:8080/jogo.html`. Para parar o servidor, use `Ctrl+C`.

## Ligação com o servidor

No `<body>` do `jogo.html`, preencha `data-campanha-id` e `data-url-acao`. Ao enviar uma ação, a página faz um POST JSON com o cookie `csrftoken` no cabeçalho `X-CSRFToken`:

```json
{ "campanha_id": 1, "acao": "Avançar em silêncio", "rolagem": 14 }
```

`rolagem` é `null` se o jogador não rolou o dado. A resposta pode trazer `narracao`, `local_atual`, `personagem` e `inimigos`.

## Problemas comuns

**Erro "Módulo fonte URI não é permitido" ou CORS:** a página foi aberta como `file://`. Abra pelo endereço `http://localhost:8080/jogo.html`.

**`Address already in use`:** a porta 8080 já está em uso. Feche o servidor antigo com `Ctrl+C` ou use outra porta, como `python3 -m http.server 8081`, e abra `http://localhost:8081/jogo.html`.

**Erro 404:** o servidor precisa ser iniciado dentro da pasta `pagina-de-jogo`. Se ele foi iniciado na pasta acima, use `/pagina-de-jogo/jogo.html` no endereço.

**O dado 3D não aparece:** ele carrega o Three.js pela internet (`unpkg.com`) e precisa de WebGL2. Confira a conexão e o console do navegador (F12). Se o WebGL falhar, a página mostra um dado simples no lugar.

**O envio da ação falha:** confira se `data-url-acao` e `data-campanha-id` estão preenchidos e se o servidor aceita o JSON e o cabeçalho `X-CSRFToken`.