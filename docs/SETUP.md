# Setup — Publicação da Aquare

Site estático, sem backend. Mesma estrutura de hospedagem usada no projeto Animagem (GitHub + Cloudflare Pages).

## 1. Criar o repositório no GitHub (2 min)

1. Crie um repositório novo em https://github.com/new (ex: `aquare`), vazio, sem README.
2. Rode localmente:
   ```
   git init
   git remote add origin https://github.com/SEU-USUARIO/aquare.git
   git branch -M main
   git add -A
   git commit -m "Landing page inicial da Aquare"
   git push -u origin main
   ```

## 2. Conectar Cloudflare Pages ao GitHub

1. https://dash.cloudflare.com → **Workers & Pages → Create → Pages → Connect to Git** → escolha o repo `aquare`.
2. Build settings: **Build command vazio**, **Build output directory: `public`** (o redirecionamento de rotas já está em [`public/_redirects`](../public/_redirects)).
3. Nenhuma variável de ambiente é necessária — é HTML/CSS/JS puro, sem chamadas a banco de dados.

## 3. Domínio (opcional)

Em **Workers & Pages → seu projeto → Custom domains**, adicione o domínio da Aquare quando for registrado (ex: aquare.com.br).

---

Depois desses passos, o site fica versionado no GitHub e publicado no Cloudflare Pages a cada push em `main` — igual ao fluxo do Animagem.

## Pendências para o cliente preencher

- Número de WhatsApp real (hoje está com placeholder `5519999999999` em `public/index.html`, nos dois links — botão fixo e CTA final).
- Endereço/contato adicional, se quiser incluir no rodapé.
