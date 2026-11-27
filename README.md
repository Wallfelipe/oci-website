# Onda Certa Natação — site

Site estático (um único `index.html`) das aulas particulares de natação da Onda Certa em Ilhabela.

## Publicar no GitHub Pages

1. Envie os arquivos para a branch `main` deste repositório.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **Source: Deploy from a branch**, branch `main`, pasta `/ (root)` e clique em **Save**.
4. Em 1–2 minutos o site fica no ar em `https://wallfelipe.github.io/oci-website/`.

Para usar um domínio próprio (ex.: `ondacertanatacao.com.br`), preencha **Custom domain** na mesma tela e crie no provedor do domínio um registro `CNAME` apontando para `wallfelipe.github.io`.

## Formulário (n8n)

O formulário envia um POST em JSON para o webhook do n8n. Antes de divulgar o site, troque a constante no `index.html`:

```js
const N8N_WEBHOOK_URL = "https://SEU-N8N.app.n8n.cloud/webhook/onda-certa-aulas";
```

pela URL de **produção** do nó Webhook (método POST, workflow ativo). No nó Webhook, em **Options → Allowed Origins (CORS)**, libere o domínio do site (ex.: `https://wallfelipe.github.io`), senão o navegador bloqueia o envio.

Enquanto a URL não for configurada, o formulário mostra a mensagem de erro com os links de WhatsApp da Iris e da Iza, então ninguém fica sem caminho para entrar em contato.

## Editar conteúdo

- Professoras, telefones e passos do "Como funciona": arrays `teachers` e `steps` no `<script>` do `index.html`.
- Cores e tipografia: variáveis CSS em `:root` no topo do arquivo.
- Logo: `assets/logo-ondacerta.png` (nav e rodapé), `assets/favicon.png` e `assets/apple-touch-icon.png` (ícone da aba e do celular). Vieram da foto de perfil do Instagram, que só existe publicamente em 150×150 px; para um logo mais nítido, substitua esses arquivos pelo original em alta (PNG ou SVG) mantendo os mesmos nomes.
