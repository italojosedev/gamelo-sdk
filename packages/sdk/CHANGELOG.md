# Changelog

Todas as mudanças do `@gamelo/sdk`. O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e as versões seguem o [versionamento semântico](https://semver.org/lang/pt-BR/).

## [0.7.0] - 2026-12-12

### Adicionado

- Modo Tela: `"mode": "screen"` no `game.json` (e no `game.schema.json`) marca um jogo para TV de sala de espera, fila ou evento, sem live, chat nem presentes. O dono da sala aperta **Jogar** no painel e o jogo abre em tela cheia numa página da Gamelo; todo mundo joga pelo controle remoto, que fica sempre ligado (`remote` passa a ser obrigatório nesse modo). Na página de controle, `remote.state.screen` diz se o jogo é do Modo Tela. Precisa da API com o Modo Tela no live-engine.

## [0.6.0] - 2026-12-03

### Adicionado

- Pix: plataforma `pix`. Cada Pix chega como presente "Pix" (`giftId` `pix`, `count` 1, `coins` = valor convertido, R$ 1 ≈ 18 moedas) com `pix: { amount, message }` (centavos de real e mensagem). Regras `"on": "gift"` e pontos por presente já valem para o Pix. Novo evento `live.on('pix')` (tipo `PixEvent`), `live.test.pix(reais, mensagem?)`, botão 💸 no painel de teste e Pix no demo.json (`{ "kind": "gift", "platform": "pix", "amount": 5, "text": "..." }`, também no `demo.schema.json`). Os testes da API aceitam `platform: 'pix'` e `amount`. Precisa da API com o Pix no motor (live-engine #93). Na live, os Pix vêm do LivePix que o streamer conecta no perfil (live-engine #93).

## [0.5.0] - 2026-11-03

### Adicionado

- Plataforma `instagram`: comentários de live do Instagram chegam como `chat` (`platform: 'instagram'`, `viewer.id` com `ig:`). O Instagram não manda `gift`, `like`, `follow`, `share` nem `join`. `live.state.source` pode ser `instagram`, e os testes aceitam `platform: 'instagram'`. Precisa da API com o Instagram (live-engine #85).

## [0.4.0] - 2026-10-30

### Adicionado

- Botões do streamer: o `game.json` declara `controls` (`id`, `label`, `hint`, `input` com texto, `confirm`) e o streamer aperta no painel, na seção nova **Controle ao vivo do jogo** do Controle da sala (só aparece se o jogo declarar). Cada clique chega em todos os overlays da sala como o evento `control` (`{ id, value }`): `live.on('control')` ou `live.onControl(id, fn)`. Serve para comandos que antes iam por comentário de teste (ex.: `!votacao`, `!alerta texto` do Impostor) e que qualquer espectador poderia digitar. Na sala de teste: botões 🎛 no painel de teste, `live.test.control(id, texto?)` e `api.control(sala, id, texto?)`. Precisa da API com a rota `POST /sdk/dev-rooms/<sala>/control` e o evento `control`.
- `game.schema.json` com `controls`.

### Mudou

- O painel só mostra a seção **Presentes** (e os botões de presente de cada plataforma no Testar) se o jogo tiver regra `"on": "gift"`.

## [0.3.0] - 2026-10-28

### Adicionado

- Estado do jogo para o controle remoto: `live.shareRemote(dados)` guarda na sala um JSON de até 2 KB que as páginas de controle leem em `remote.state.shared` (a cada `pollMs`, agora com mínimo de 1 s). O SDK só manda quando o estado muda e repete ao reconectar. Usado pelo Termelo para pintar o teclado do celular com as letras já testadas. Precisa da API com a mensagem `remote` e o campo `shared` em `GET /remote/<chave>` e `GET /sdk/dev-room/remote`.

## [0.2.0] - 2026-10-26

O SDK passa a ser só cliente: o motor da Gamelo não vem mais no pacote. No desenvolvimento o jogo roda na **sala de teste** da Gamelo, aberta com o **token de teste**; versões vão com o **token de publicação**.

### Quebra compatibilidade

- Sai o modo `local` (o motor dentro da página) e o modo `dev` vira `test`. `createLive()` sem `?room=` na URL abre a sala de teste e precisa do `token` de teste (`lgt_...`); sem ele, `start()` explica o que falta. O mesmo vale para `createRemote()` (sai o `BroadcastChannel` do modo local).
- Dois tokens por jogo no painel do publisher, em **Tokens do SDK**: o de teste (`lgt_`) só abre a sala de teste; o de publicação (`lgp_`) só envia versões. O `lg_` de antes vale como de publicação.
- Variáveis do projeto: `VITE_LIVE_TOKEN` e `VITE_LIVE_ENGINE` → `VITE_GAMELO_TEST_TOKEN` (teste, só com `import.meta.env.DEV`), `GAMELO_PUBLISH_TOKEN` (deploy, sem `VITE_`, o CLI recusa com `VITE_`) e `VITE_GAMELO_API` (opcional). Atualize o `.env.local` e o `createLive` como no `.env.example` e no `src/main.ts` do modelo.
- A API padrão é `https://api.gamelo.com.br`; `engine` só é preciso para outro ambiente.
- Pontos na sala de teste (`addPoints`, `viewerPoints`, `ranking`) ficam na memória da API, não mais na da página.
- A prévia do build no painel e a demonstração da loja rodam numa sala no servidor (modo `room`), não mais no modo local.

### Adicionado

- `createApi({ token, engine })` (também em `@gamelo/sdk/api`, para scripts no Node): `game()`, `openTestRoom()`, `test()`, `ranking()`, `viewerPoints()`, `uploadBuild()` e `builds()`, com erros `ApiError` em português. `createLive` e o CLI usam ele por dentro; `live.api` dá acesso ao cliente do jogo.
- CLI: `gamelo builds` lista as versões enviadas, a revisão de cada uma e qual é a atual; `gamelo deploy` mostra o link da prévia.
- Pontos dados pelo jogo: `live.addPoints(quem, pontos, id?)` grava na pontuação do jogo do streamer (soma entre lives, cada `id` uma vez) e `live.viewerPoints(quem)` lê os pontos e a posição de um espectador, por exemplo para um comando "!pontos". Precisa do motor com a mensagem `points` e a rota `/sdk/rooms/<chave>/points/viewer`.
- Controle remoto por QR code: o jogo declara `remote.page` no `game.json` e leva a própria página de controle no zip; a página usa `createRemote()` (token do jogo no dev, link público do QR na live) e os toques chegam ao jogo como eventos `remote`. Veja a seção do controle remoto no `EVENTS.md`.

## [0.1.0] - 2026-10-26

Primeira versão pública, separada do repositório da plataforma. Antes se chamava `@live-engine/sdk` (nunca foi publicado no npm).

### Adicionado

- `createLive()` com os modos `room` (na live, pelo link do overlay), `dev` (sala de desenvolvimento com o token do jogo) e `local` (motor dentro da página com o público do `demo.json`).
- Eventos da audiência (`chat`, `gift`, `like`, `follow`, `share`, `join`), ações das regras do `game.json` (`onAction`), rodada (`phase`, `round.end`, `endRound`), ajustes da sala, `save()`, `avatar()`, pontuação da audiência e o painel de teste.
- CLI `gamelo`: `init` (modelo, `AGENTS.md`, skill `live-game` e `docs/EVENTS.md`), `pack` (`game.zip` com `game.json` e `demo.json` na raiz) e `deploy` (envia uma versão nova).
- Schemas `game.schema.json` e `demo.schema.json`.
- Build para `<script>` sem bundler: `dist/gamelo-sdk.iife.js` com `window.GameloSDK`.

### Mudou (para quem usava o `@live-engine/sdk` dentro do monorepo)

- Pacote `@live-engine/sdk` → `@gamelo/sdk`.
- CLI `live-sdk` → `gamelo` (`npm run pack` e `npm run deploy` dos projetos chamam `gamelo pack` / `gamelo deploy`).
- `dist/live-sdk.iife.js` / `window.LiveSDK` → `dist/gamelo-sdk.iife.js` / `window.GameloSDK`.
- `$schema` do `game.json` e do `demo.json`: `../node_modules/@gamelo/sdk/...`.

[0.2.0]: https://github.com/italojosedev/gamelo-sdk/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/italojosedev/gamelo-sdk/releases/tag/v0.1.0
