# Rokudenashi Kenzo — Blog

Blog pessoal estático. Três páginas HTML + uma folha de estilo CSS.

## Estrutura

```
index.html   → lista de posts
post.html    → template de post individual (duplicar para novos posts)
sobre.html   → página sobre
style.css    → estilos globais
```

## Como hospedar gratuitamente

### GitHub Pages (recomendado)

1. Crie um repositório no GitHub (pode ser privado ou público)
2. Faça upload dos quatro arquivos
3. Vá em **Settings → Pages**
4. Em "Branch", selecione `main` e clique em Save
5. Aguarde 1-2 minutos — seu blog estará em `https://seuusuario.github.io/nome-do-repo`

### Netlify (drag & drop)

1. Acesse [netlify.com](https://netlify.com) e crie uma conta grátis
2. Na dashboard, arraste a pasta inteira para a área de deploy
3. Pronto — URL gerada na hora. Dá pra conectar domínio próprio depois.

## Como criar um novo post

1. Copie o arquivo `post.html` e renomeie (ex: `berserk-composicao.html`)
2. Edite o conteúdo dentro de `.post-header` e `.post-body`
3. No `index.html`, adicione um novo `<article class="post-card">` apontando para o novo arquivo
4. Faça o upload/push do arquivo novo + o `index.html` atualizado

## Tipografia

- Display: DM Serif Display (Google Fonts)
- Body: DM Sans (Google Fonts)

## Paleta

- Papel: `#f7f6f2`
- Tinta: `#1a1a18`
- Acento: `#c0392b`
