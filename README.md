# Calculadora de ROAS — Fatsuwnk

Dashboard standalone (1 arquivo HTML, sem backend) pra calcular ROAS mínimo, ROAS atual, lucro líquido e ROI por produto, com abas DTF e Camisetas. Os produtos que você adicionar ficam salvos no `localStorage` do navegador (por dispositivo/navegador).

## Deploy no Vercel (mesmo fluxo que você já usa)

**Opção 1 — Git (recomendado, já que você já tem GitHub conectado ao Vercel):**

1. Crie um repositório novo no GitHub (ex: `fatsuwnk-roas-calc`).
2. Suba este arquivo `index.html` (e este `README.md`) pro repositório:
   ```bash
   git init
   git add .
   git commit -m "roas calc inicial"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/fatsuwnk-roas-calc.git
   git push -u origin main
   ```
3. No painel do Vercel, clique em **Add New > Project**, selecione o repositório e clique em **Deploy**. Não precisa configurar nada (é HTML estático puro).
4. Pronto — o Vercel te dá um link tipo `fatsuwnk-roas-calc.vercel.app`.

**Opção 2 — Drag and drop (mais rápido, sem Git):**

1. Acesse [vercel.com/new](https://vercel.com/new).
2. Arraste a pasta `roas-dashboard` (com o `index.html` dentro) pra área de upload.
3. Clique em Deploy.

## Sobre a persistência de dados

Os produtos ficam salvos via `localStorage`, ou seja:
- Ficam salvos **nesse navegador específico**, mesmo depois de fechar a aba ou recarregar a página.
- **Não sincronizam** entre dispositivos diferentes (celular e notebook, por exemplo, teriam listas separadas).
- Se você limpar o cache/dados do navegador, os produtos adicionados manualmente se perdem (os 8 produtos padrão voltam).

Se no futuro você quiser sincronizar entre dispositivos ou ter histórico, o próximo passo seria plugar um banco simples (ex: Google Sheets via API, ou Baserow, que você já usa nos outros projetos) no lugar do localStorage — posso te ajudar com isso quando quiser.

## Sobre a logo

Coloquei um placeholder simples (quadrado laranja com "F"). Se você tiver o arquivo `Prancheta_5_4x.png` (ícone) ou `Prancheta_6_4x.png` (header) da Fatsuwnk, é só substituir o `<div class="brand-mark">F</div>` no `index.html` por uma tag `<img src="logo.png" />` e subir o arquivo de imagem junto no repositório.
