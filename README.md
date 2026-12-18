# Star Enterprises: site

Site estático (HTML, CSS e JavaScript puros), sem build e sem dependências.
Idiomas: português, inglês e espanhol. Modo claro e escuro.

## Estrutura

```
render.yaml          configuração para o Render publicar sozinho
public/
  index.html         a página
  css/style.css      o visual (cores, fontes, modo escuro)
  js/main.js         traduções (PT/EN/ES) e botão claro/escuro
  img/               logos e ícone do site
```

## Publicar: GitHub

1. No GitHub, clique em **New repository**, dê o nome `star-enterprises` e crie (pode deixar público ou privado).
2. Na página do repositório, clique em **uploading an existing file**.
3. Arraste para lá **o conteúdo desta pasta** (`public`, `render.yaml`, `README.md` e `.gitignore`), não a pasta de fora. O `render.yaml` precisa ficar na raiz do repositório.
4. Clique em **Commit changes**.

## Publicar: Render

1. No Render, clique em **New +**, depois **Blueprint**.
2. Conecte o repositório `star-enterprises`. O Render lê o `render.yaml` e já configura tudo.
3. Clique em **Apply** e espere terminar. O endereço aparece no painel (algo como `star-enterprises.onrender.com`).

Sem Blueprint: **New + > Static Site**, escolha o repositório e preencha
*Build Command* vazio (ou `echo ok`) e *Publish Directory* `public`.

Cada vez que você alterar um arquivo no GitHub, o Render publica de novo sozinho.

## Onde mudar as coisas

- **Textos e traduções:** `public/js/main.js` (blocos `pt`, `en` e `es`). O texto em português também está no `index.html`.
- **Texto da Fly AI (ainda com colchetes):** chaves `fly_ph` e `fly_p` em `public/js/main.js`, e a linha `[O que a Fly AI faz na prática]` no `index.html`.
- **E-mail de contato:** `stareditionsoficial01@gmail.com`, no `index.html` (duas vezes).
- **Links das empresas:** `perfectcosmetics.meloja.com.br` e `flyai-com-br.onrender.com`, no `index.html`.
- **Cores e fontes:** começo do `public/css/style.css`.
- **Logos:** troque os arquivos em `public/img/` mantendo os nomes. Os logos `-dark` são as versões com texto claro, usadas no modo escuro.
- **Ano do rodapé:** `© 2026-2027`, no `index.html`.
