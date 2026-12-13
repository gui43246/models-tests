# Página de jogo — O Último Lançamento

Interface de jogo de RPG feita em HTML, CSS e JavaScript. O layout visual foi planejado no Figma e implementado e refinado com apoio de inteligência artificial.

## O que foi feito

- Cena ilustrada, texto do narrador e objetivo atual.
- Ficha do personagem com corações, infecção, atributos, equipamento e inventário.
- Lista de ameaças, com destaque para o alvo e para inimigos críticos.
- Dado d20 3D feito com Three.js, animação de rolagem e efeito especial para o resultado 20. Se o WebGL2 não estiver disponível, a página usa um dado visual de reserva.
- Partículas e vinheta de atmosfera que podem mudar de acordo com o ambiente informado pelo servidor (`floresta`, `pantano`, `caverna` ou `ruinas`).
- Ajustes para telas pequenas, movimento reduzido, recolhimento de painéis e feedback visual das ações.

## Arquivos

- `jogo.html`: estrutura da página e import map do Three.js.
- `jogo.css`: layout, cores, responsividade e animações.
- `jogo.js`: dado, interações da página e comunicação com o backend.

## Como abrir e testar a interface

Os módulos JavaScript não devem ser abertos diretamente como `file://`. Sirva os arquivos por HTTP local:

1. Abra um terminal na pasta `pagina-de-jogo`.
2. Inicie o servidor:

   ```bash
   python3 -m http.server 8001
   ```

3. Abra [http://localhost:8001/jogo.html](http://localhost:8001/jogo.html).
4. Deixe o terminal aberto enquanto testa. Para encerrar o servidor, pressione `Ctrl+C`.

Confira o dado, os controles para recolher a ficha, mochila e ameaças, o layout em uma janela estreita e os efeitos de foco e hover. O resultado crítico acontece quando a rolagem aleatória cai em 20.

Para testar a mudança de atmosfera sem uma resposta do backend, edite temporariamente `data-ambiente` no `<body>` de `jogo.html`, por exemplo, para `pantano`, `caverna` ou `ruinas`, e recarregue a página.

## Ligação com o backend

O `<body>` tem os atributos `data-campanha-id` e `data-url-acao`. Preencha-os no template da aplicação antes de testar o envio. A página envia um `POST` JSON com esta estrutura:

```json
{
  "campanha_id": 1,
  "acao": "Avançar em silêncio",
  "rolagem": 14
}
```

`rolagem` fica `null` quando o jogador não rolou o dado. O JavaScript envia o cookie `csrftoken` no cabeçalho `X-CSRFToken`, como esperado por uma aplicação Django.

A resposta pode incluir `narracao`, `local_atual`, `ambiente`, `personagem` e `inimigos`. O campo `ambiente` também pode se chamar `tipo_ambiente` ou `environment`. Para os inimigos, a interface marca como crítico quem vier com `critico: true` ou com um coração ou menos.

Sem preencher `data-url-acao` e `data-campanha-id`, a interface abre, mas enviar uma ação mostra que o servidor ainda não está conectado.

## Problemas comuns

### Erro CORS ao abrir `file:///.../jogo.html`

Abra a página por `http://localhost:8001/jogo.html` usando o servidor local acima. Navegadores bloqueiam módulos JavaScript carregados diretamente pelo protocolo `file://`.

### `Address already in use` ao iniciar o servidor

A porta escolhida já está ocupada. Encerre o servidor antigo com `Ctrl+C` no terminal em que ele está rodando ou use outra porta, como `8002`. A URL deve usar a mesma porta:

```bash
python3 -m http.server 8002
```

Depois abra `http://localhost:8002/jogo.html`.

### Página retorna 404

O servidor precisa ser iniciado dentro da pasta `pagina-de-jogo` para usar `/jogo.html`. Se ele foi iniciado na pasta `Modelos`, use `/pagina-de-jogo/jogo.html` no endereço.

### O dado 3D não aparece

O dado usa Three.js carregado do CDN `unpkg.com`, então precisa de conexão à internet. Verifique também se o navegador e o dispositivo suportam WebGL2. Se WebGL2 falhar, o jogo mostra o dado de reserva; se o próprio módulo Three.js não carregar, confira a conexão e o console do navegador.

### O envio da ação falha

Confira se `data-url-acao` aponta para um endpoint acessível, se `data-campanha-id` está preenchido e se o servidor aceita o JSON enviado. Em Django, confirme também que o cookie `csrftoken` está presente e que o endpoint aceita o cabeçalho `X-CSRFToken`.

### Os efeitos de ambiente não mudam depois de enviar uma ação

Confira se a resposta JSON contém `ambiente` com um dos valores conhecidos (`floresta`, `pantano`, `caverna`, `ruinas`). Outros valores recebem partículas neutras.

