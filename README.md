# OffPlay

Quinze jogos num app só, que funciona **sem internet** depois da primeira visita e pode ser instalado na tela inicial do celular.

| Jogo | Como funciona |
|---|---|
| **Teclas Pretas** | Toque só nas teclas pretas, de baixo para cima. Modo clássico (50 teclas contra o relógio) e modo arcade (vai acelerando), com 4, 5 ou 6 colunas e recordes separados. |
| **Xadrez** | Peças em pixel no estilo tapeçaria, com visão em perspectiva opcional. Contra o celular (fácil, médio ou difícil) ou com um amigo no mesmo aparelho. Roque, en passant e promoção. |
| **Deslize** | Quebra-cabeça de números em 3×3, 4×4 ou 5×5. |
| **Campo Minado** | Fácil, médio e difícil. Segure uma casa (ou use o botão direito) para pôr bandeira. |
| **Dobra** | Junte números iguais até chegar a 2048. Deslize o dedo ou use as setas. |
| **Sudoku** | Três níveis, com notas, dicas e contagem de erros. |
| **Cobrinha** | Coma as frutas e cresça; três velocidades, setas, deslize ou botões. |
| **Paciência** | Klondike virando 1 ou 3 cartas; toque na carta e ela vai para o melhor lugar, com desfazer e completar automático. |
| **Palpite** | Descubra a palavra de 5 letras em 6 tentativas, com acentos automáticos e estatísticas. |
| **Jogo da Velha** | Contra o celular (fácil ou impossível) ou 2 jogadores. |
| **Ligue 4** | Contra o celular em três níveis ou 2 jogadores. |
| **Pizzaria** | Fila de até 3 clientes com paciência, dias de 10 pedidos com resumo, molho e queijo espalhados com o dedo, sabores da casa, pedidos desenhados, meio a meio, cortador que você arrasta, borda recheada, pizzas doces e loja com melhorias. |
| **Sorveteria** | Milkshakes com fila de clientes: copo, sabores, misturas, liquidificador no ponto, chantilly, calda com o dedo e coberturas. Loja e receitas da casa. |
| **Sushi Bar** | Folha, arroz espalhado com o dedo, recheios, enrolar no ponto, cortar com a faca, gergelim e molho tarê. Loja e receitas da casa. |
| **Truco Mineiro** | Marcador de pontos até 12: mão 2, truco 4, seis 6, nove 10, doze 12, aviso de mão de dez e mão de ferro, desfazer, partidas vencidas e tela sempre acesa. |

Recordes e partidas em andamento ficam salvos no próprio aparelho (`localStorage`). Não há anúncios, contas nem rastreamento.

**Backup:** no fim do menu, "Salvar backup" gera um arquivo `.json` com recordes e partidas (no iPhone, escolha *Salvar em Arquivos → iCloud Drive*). "Restaurar backup" lê esse arquivo e, depois de confirmar, substitui os dados do aparelho. "Copiar código" e "Colar código" fazem o mesmo pelo texto, para guardar numa nota.

## Publicar no GitHub Pages

1. Crie um repositório **público** no GitHub (por exemplo `offplay`).
2. Envie todos os arquivos desta pasta para a raiz do repositório, incluindo `.nojekyll` e os quatro ícones `.png` (todos ficam soltos na raiz, sem pastas).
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
*.png                 ícones do app (apple-touch-icon.png é o do iPhone)
```

Ao alterar qualquer arquivo, aumente a versão em `sw.js` (`offplay-v1` → `offplay-v2`) para que os aparelhos baixem a atualização.

## Licença

O código do OffPlay está sob a licença [MIT](LICENSE).

A lista de palavras do Palpite vem de [pythonprobr/palavras](https://github.com/pythonprobr/palavras), baseada no dicionário pt_BR do LibreOffice, e continua sob a [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/).
