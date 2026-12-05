# Página de links — GitHub Pages

Modelo responsivo inspirado no formato de páginas como o Linktree, feito apenas com HTML, CSS e JavaScript.

## Arquivos

- `index.html`: conteúdo, foto, descrição e botões.
- `style.css`: cores, tipografia, espaçamentos e responsividade.
- `script.js`: ponto de partida para pequenas interações futuras.

## Personalização

Abra `index.html` e altere:

1. `Seu nome ou marca` pelo nome que deseja exibir.
2. A frase dentro de `class="bio"` pela sua descrição.
3. O endereço da imagem em `src` pela URL da sua foto ou logotipo.
4. O `href` e o texto de cada botão pelos seus links reais.
5. Se não precisar de algum botão, remova o bloco `<a class="link-card"...>` correspondente.

Para adicionar um botão, copie um bloco `<a class="link-card"...>` dentro de `<nav class="links">` e altere o endereço e o texto.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `meus-links`).
2. Envie os arquivos `index.html`, `style.css`, `script.js` e `README.md` para a raiz do repositório.
3. No repositório, acesse **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
6. Aguarde a publicação. O GitHub mostrará o endereço da página na seção Pages.

O endereço normalmente terá o formato `https://SEU-USUARIO.github.io/meus-links/`.

## Observações

- Não é necessário instalar dependências nem executar um processo de build.
- Os links de exemplo devem ser substituídos antes de publicar.
- A foto de exemplo usa uma imagem externa do Unsplash. Para maior controle, você pode colocar uma imagem sua no repositório (por exemplo, `assets/perfil.jpg`) e apontar o `src` para esse arquivo.
