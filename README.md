# OffPlay

30 jogos num app só, que funciona **sem internet** depois da primeira visita e pode ser instalado na tela inicial do celular. Sem anúncios, sem contas e sem marcas.

### Jogos

| Jogo | Como funciona |
|---|---|
| **Teclas Pretas** | Toque só nas teclas pretas, de baixo para cima. 16 músicas de domínio público e três modos: Clássico (contra o relógio), Arcade (vai acelerando) e Infinito (3 vidas). 4, 5 ou 6 colunas e botão de tela cheia. |
| **Xadrez** | Contra o celular (fácil, médio ou difícil) ou com um amigo no mesmo aparelho. Peças deslizam pelo tabuleiro; cinco estilos de peças, oito tabuleiros, perspectiva opcional, setas e marcas, pré-jogadas contra o bot. Roque, en passant e promoção. |
| **Damas** | Regras brasileiras: captura obrigatória, lei da maioria e dama voadora. Contra o celular em três níveis ou com um amigo. Usa os mesmos estilos de peças e tabuleiros do Xadrez. |
| **Deslize** | Quebra-cabeça de números em 3×3, 4×4 ou 5×5. |
| **Campo Minado** | Fácil, médio e difícil. Segure uma casa para pôr bandeira. |
| **Dobra** | Junte números iguais até chegar a 2048; os blocos deslizam e se fundem. |
| **Sudoku** | Três níveis, com notas, dicas e contagem de erros. |
| **Cobrinha** | Cobra desenhada com corpo arredondado, olhos e língua, andando de forma suave. Três velocidades. |
| **Paciência** | Klondike virando 1 ou 3 cartas, com desfazer e completar automático. |
| **Palpite** | Descubra palavras de 5 letras. Modos **Solo** (1 palavra, 6 tentativas), **Dueto** (2 palavras, 7 tentativas) e **Quarteto** (4 palavras, 9 tentativas), com teclado colorido por palavra. |
| **Jogo da Velha** | Contra o celular ou 2 jogadores. |
| **Ligue 4** | Contra o celular em três níveis ou 2 jogadores. |
| **Última Carta** | Jogo de cartas coloridas para 2 a 4 jogadores: combine cor ou número, use Pula, Inverte, +2, Coringa e Coringa +4, e grite "Última!" antes de ficar com uma carta. Cada lugar pode ser uma pessoa (o aparelho passa de mão em mão e as cartas ficam escondidas) ou o celular. |
| **Truco Mineiro** | Marcador de pontos até 12: mão 2, truco 4, seis 6, nove 10, doze 12, mão de dez e mão de ferro, desfazer e tela sempre acesa. |

### Restaurantes

Sete restaurantes com fila de clientes, dias de 10 pedidos, loja com 30 itens cada, decorações e moedas próprias. O tracejado mostra o lugar ideal de cada ingrediente, mas você põe onde quiser.

| Restaurante | Como funciona |
|---|---|
| **Pizzaria** | Molho e queijo espalhados com o dedo, sabores da casa, pedidos desenhados, meio a meio, borda recheada e pizzas doces. Forno com ponteiro; dá para voltar ao forno e assar mais. Cortador que você arrasta. |
| **Sorveteria** | Milkshakes: copo, sabores, misturas, liquidificador no ponto, chantilly, calda que escorre e coberturas que caem. |
| **Sushi Bar** | Rolo ou temaki: arroz com o dedo, recheios, enrolar no ponto, cortar, gergelim e tarê. |
| **Hamburgueria** | Pão, chapa no ponto, camadas que caem onde você solta e molho. |
| **Panquecaria** | Massa, frigideira no ponto, manteiga e chantilly passados com o dedo (o chantilly sai em ondas fofas, como de bico de confeiteiro), coberturas e calda. |
| **Cupcakeria** | Forminha, massa, forno, cobertura em andares, confeitos que caem e calda que escorre. |
| **Taqueria** | Tortilha, grelha no ponto, recheios, molho; o taco é servido fechado. |

Conquistas (botão no menu) dão moedas ao restaurante correspondente. Ajustes de som, vibração e modo escuro total.

Recordes e partidas em andamento ficam salvos no próprio aparelho (`localStorage`), com cópia automática ao sair (até 5 cópias) e botão de restaurar. Não há anúncios, contas nem rastreamento.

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
