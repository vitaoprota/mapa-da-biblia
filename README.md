# O Mapa da Bíblia — Página de Vendas

Página de vendas do ebook **"O Mapa da Bíblia — Entenda tudo em 1 olhar"** (Verdade Bíblica Decodificada), em formato low ticket. Site 100% estático: só `index.html` + imagens em `assets/`. Sem build, sem banco de dados.

## O que tem na página (11 seções)

1. Barra de urgência no topo (data de amanhã gerada por JS)
2. Hero com headline, mockup da capa e CTA para a oferta
3. "Veja por dentro" — duas fileiras de páginas reais rolando em loop + galeria clicável
4. Benefícios em 4 cards
5. Prova social (sem depoimento ou número inventado)
6. O que você recebe (ebook + 2 complementos)
7. Bônus / complementos (R$ 9,90 e R$ 14,90 — sugestões, só no plano Completo)
8. Oferta: Básico R$ 15,90 (de R$ 47,00) / Completo R$ 27,90 (de R$ 40,70, você economiza R$ 12,80)
9. Garantia de 30 dias
10. FAQ em acordeão (6 perguntas)
11. CTA final + rodapé

Cores do canal: azul-marinho `#1B2A4A`, laranja queimado `#C85A1E`, creme `#FDF8EE`, dourado, azul-céu. Mobile-first.

## Antes de publicar: conectar o checkout

No topo do `<script>` do `index.html`:

```js
const CHECKOUT_BASICO = "";    /* link do plano Básico (R$ 15,90) */
const CHECKOUT_COMPLETO = "";  /* link do plano Completo (R$ 27,90) */
```

Cole o link de checkout de cada plano no seu campo. Enquanto um campo estiver vazio, o botão daquele plano mostra o aviso "Checkout ainda não conectado".

## Passo a passo: GitHub → Netlify

### 1. Criar o repositório no GitHub

1. No GitHub, clique em **New repository**.
2. Nome sugerido: `mapa-da-biblia-site` (público ou privado, tanto faz).
3. Não marque "Add a README" (o projeto já tem um).

### 2. Subir os arquivos

Na pasta do projeto, no terminal:

```bash
git init
git add .
git commit -m "Página de vendas — O Mapa da Bíblia"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/mapa-da-biblia-site.git
git push -u origin main
```

### 3. Publicar no Netlify

1. Acesse [app.netlify.com](https://app.netlify.com) e clique em **Add new site → Import an existing project**.
2. Escolha **GitHub** e autorize o Netlify.
3. Selecione o repositório `mapa-da-biblia-site`.
4. Build settings: deixe em branco (não há build) — **Publish directory: `.`** (o `netlify.toml` já define isso).
5. Clique em **Deploy site**.

Pronto: o Netlify gera um endereço `https://mapa-da-biblia-site.netlify.app` (ou similar). Para trocar o endereço, em **Site settings → Domain management → Add a custom domain**.

### 4. Atualizar a página depois

Edite os arquivos, faça `git add .`, `git commit` e `git push` — o Netlify republica sozinho a cada push na branch `main`.

## Testar localmente

```bash
python3 -m http.server 8000
```

Depois abra `http://localhost:8000` no navegador.
