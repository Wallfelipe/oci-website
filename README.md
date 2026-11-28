# Onda Certa Natação — site

Site estático (um único `index.html`) das aulas particulares de natação da Onda Certa em Ilhabela.

## Publicar no GitHub Pages

1. Envie os arquivos para a branch `main` deste repositório.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **Source: Deploy from a branch**, branch `main`, pasta `/ (root)` e clique em **Save**.
4. Em 1–2 minutos o site fica no ar em `https://wallfelipe.github.io/oci-website/`.

Para usar um domínio próprio (ex.: `ondacertanatacao.com.br`), preencha **Custom domain** na mesma tela e crie no provedor do domínio um registro `CNAME` apontando para `wallfelipe.github.io`.

## Formulário (n8n)

O formulário envia um POST em JSON para o webhook de produção do n8n, já configurado no `index.html`:

```js
const N8N_WEBHOOK_URL = "https://wall-unifecaf.app.n8n.cloud/webhook/onda-certa-aulas";
```

São dois workflows na instância `wall-unifecaf`:

1. **Onda Certa · 1. Webhook de pedidos de aula**: valida e normaliza o pedido e lê os contatos já recebidos na planilha Google Sheets **Onda Certa · Contatos** (aba `pedidos`). Se o **e-mail ou o WhatsApp** já estiver lá, o pedido é tratado como duplicado: o webhook responde ao site e soma a tentativa na linha original (`tentativas_repetidas`, `ultima_tentativa_em`). Se o contato for novo, salva a linha, responde com o protocolo e chama o workflow 2 sem esperar por ele.
2. **Onda Certa · 2. Processar pedido (IA)**: consulta a região do DDD na BrasilAPI e classifica o pedido com IA (prioridade, resumo, tags, professora sugerida e rascunho de WhatsApp). A classificação e um `link_whatsapp`, que abre a conversa com o rascunho pronto, vão para a mesma linha da planilha.

A comparação ignora maiúsculas no e-mail e a formatação do WhatsApp (`(12) 98111-0000`, `12981110000` e `5512981110000` contam como o mesmo número). Pedidos sem e-mail são checados só pelo WhatsApp. O cabeçalho da planilha (26 colunas) está em [`n8n/planilha-pedidos.csv`](n8n/planilha-pedidos.csv): para recriá-la, importe esse arquivo numa aba chamada `pedidos`.

Respostas do webhook:

| Situação | HTTP | Corpo |
|---|---|---|
| Contato novo | 200 | `{"ok":true,"protocolo":"…"}` |
| E-mail ou WhatsApp já recebido | 200 | `{"ok":true,"duplicado":true,"motivo":"email"\|"whatsapp","protocolo":"…"}` |
| Dados inválidos | 422 | `{"ok":false,"erros":[…]}` |

O CORS libera o site na Vercel (`https://oci-website-eosin.vercel.app`), `https://wallfelipe.github.io` e `localhost`/`127.0.0.1` nas portas 8000 e 5500. O webhook ignora robôs pelo user-agent, então para testar com `curl` passe um user-agent de navegador completo (só `Mozilla/5.0` é barrado). Há payloads de exemplo em [`n8n/testes/`](n8n/testes/):

```bash
curl -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/18.0 Safari/605.1.15" -H "Content-Type: application/json" --data @n8n/testes/pedido-valido.json https://wall-unifecaf.app.n8n.cloud/webhook/onda-certa-aulas
```

Se o n8n estiver fora do ar ou recusar o envio, o formulário mostra a mensagem de erro com os links de WhatsApp da Iris e da Iza, então ninguém fica sem caminho para entrar em contato.

## Editar conteúdo

- Professoras, telefones e passos do "Como funciona": arrays `teachers` e `steps` no `<script>` do `index.html`.
- Cores e tipografia: variáveis CSS em `:root` no topo do arquivo.
- Logo: `assets/logo-ondacerta.png` (nav e rodapé), `assets/favicon.png` e `assets/apple-touch-icon.png` (ícone da aba e do celular). Vieram da foto de perfil do Instagram, que só existe publicamente em 150×150 px; para um logo mais nítido, substitua esses arquivos pelo original em alta (PNG ou SVG) mantendo os mesmos nomes.
