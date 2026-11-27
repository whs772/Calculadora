# Calculadora (PWA)

Calculadora estilo Samsung, feita só com HTML, CSS e JavaScript. Funciona offline e pode ser instalada na tela inicial.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub e envie todos os arquivos desta pasta para a raiz dele.
2. Vá em **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)`, e clique em **Save**.
4. Em alguns minutos o app estará em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

Todos os caminhos são relativos, então funciona tanto em `usuario.github.io/repo/` quanto em um domínio próprio.

## Instalar

- **Android (Chrome):** menu ⋮ → **Instalar app**.
- **iPhone (Safari):** botão Compartilhar → **Adicionar à Tela de Início**.
- **Computador (Chrome/Edge):** ícone de instalação na barra de endereço.

## Atualizar o app

O service worker guarda os arquivos no cache. Depois de alterar qualquer arquivo, aumente a versão em `sw.js` (por exemplo, de `calculadora-v3` para `calculadora-v4`) para que os usuários recebam a atualização.

## Testar localmente

```
python3 -m http.server 8000
```

Abra `http://localhost:8000`. O service worker só funciona em `localhost` ou HTTPS.

## Arquivos

- `index.html`: o app (HTML, CSS e JavaScript)
- `manifest.webmanifest`: nome, cores e ícones do app
- `sw.js`: service worker (funcionamento offline)
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`: ícones
