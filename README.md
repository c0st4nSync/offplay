# OffPlay

Seis jogos clássicos num app só, que funciona **sem internet** depois da primeira visita e pode ser instalado na tela inicial do celular.

| Jogo | Como funciona |
|---|---|
| **Teclas Pretas** | Toque só nas teclas pretas, de baixo para cima. Modo clássico (50 teclas contra o relógio) e modo arcade (vai acelerando). |
| **Xadrez** | Contra o celular (fácil, médio ou difícil) ou com um amigo no mesmo aparelho. Roque, en passant e promoção. |
| **Deslize** | Quebra-cabeça de números em 3×3, 4×4 ou 5×5. |
| **Campo Minado** | Fácil, médio e difícil. Segure uma casa (ou use o botão direito) para pôr bandeira. |
| **Dobra** | Junte números iguais até chegar a 2048. Deslize o dedo ou use as setas. |
| **Sudoku** | Três níveis, com notas, dicas e contagem de erros. |

Recordes e partidas em andamento ficam salvos no próprio aparelho (`localStorage`). Não há anúncios, contas nem rastreamento.

## Publicar no GitHub Pages

1. Crie um repositório **público** no GitHub (por exemplo `offplay`).
2. Envie todos os arquivos desta pasta para a raiz do repositório, incluindo `.nojekyll` e a pasta `icons/`.
   Pelo site: **Add file → Upload files**, arraste tudo e clique em **Commit changes**.
3. Vá em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. Em um ou dois minutos o jogo fica em `https://SEU-USUARIO.github.io/offplay/`.

## Instalar no celular

- **Android (Chrome):** abra o link, toque no menu ⋮ e em **Instalar app** ou **Adicionar à tela inicial**.
- **iPhone (Safari):** abra o link, toque em **Compartilhar** e em **Adicionar à Tela de Início**.

Depois de abrir uma vez com internet, o OffPlay funciona em modo avião.

## Rodar no computador

O modo offline (service worker) só funciona servido por `http://`, não abrindo o arquivo direto. Na pasta do projeto:

```bash
npx serve .
# ou
python3 -m http.server 8000
```

## Estrutura

```
index.html            o app inteiro (HTML, CSS e JavaScript)
manifest.webmanifest  nome, cores e ícones para instalar
sw.js                 guarda os arquivos para jogar offline
icons/                ícones do app
```

Ao alterar qualquer arquivo, aumente a versão em `sw.js` (`offplay-v1` → `offplay-v2`) para que os aparelhos baixem a atualização.

## Licença

[MIT](LICENSE)
