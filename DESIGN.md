# DESIGN.md — Sistema visual do OffPlay

Retrô de fliperama: cartucho-etiqueta sobre mesa escura. Use estes tokens e classes; não crie variações.

## 1. Paleta (`:root`, escuro)
- `--bg` #1f1d1d — fundo da página
- `--bg2` #2a2727 — cards, `.seg`, `.st`, campos
- `--bg3` #353131 — divisórias, fundo de peças
- `--ink` #e8d8c9 — texto principal
- `--mut` #a89c91 — texto secundário, legendas
- `--sl` #4b607f — ardósia: bordas de botões, trilhos
- `--or` #f3701e — laranja: ação principal (`.pb.f`), pílula ativa
- `--be` #e8d8c9 — bege: peças, bordas de `.pb`, botões claros
- `--lime` #a6f01c — verde: foco, `.pb.on`, acerto
- `--pink` #f08ad8 · `--lil` #c49cf2 · `--yel` #f2ec1f · `--blu` #1e9be8 — acentos de jogo
- `--bad` #ff4d5e — erro, mina, perda
- `--k` #1f1d1d — texto sobre cores claras
- `--mono` Space Mono · `--disp` Space Grotesk

Modo escuro total: `html.preto` redefine `--bg:#000`, `--bg2:#121212`, `--bg3:#1c1c1c`.
## 2. Tipografia
- Títulos e rótulos: Space Grotesk 700, letter-spacing -0.02 a -0.04em. Menu `clamp(52px,13vw,128px)` lh .88; `.top h2` 22px (18px no celular); `.cart h3` 28px.
- Placares, botões, selos: Space Mono. `.pb` 14px/700; `.st b` 22px/700; `.st span` 12px.
- Corpo: Space Grotesk 16px/1.5.

## 3. Componentes (reutilizar)
- `.scr` tela (só a `.on` aparece); `.top` barra sticky (`.pb` "‹ Jogos", `h2`, `.pb.snd`).
- `.gb` área centralizada; `.row` botões com quebra.
- `.pb` pílula, min-height 44px. `.pb.f` laranja (principal), `.pb.on` verde (ativo).
- `.seg` + `button.on` seletor de modo/nível; `.stats` > `.st` (`b` valor, `span` rótulo).
- `.msg` status central; `.wrap` > `.ov.on` > `.tag` overlay; `.dlg.on` > `.tag` diálogo.
- `.cart` cartucho do menu (cor em `--c`).

Exemplo mínimo:
```html
<section class="scr" id="s-meujogo">
  <div class="top"><a class="pb" href="#">‹ Jogos</a><h2>Meu Jogo</h2><button class="pb snd">Som</button></div>
  <div class="gb">
    <div class="seg"><button class="on" data-m="1">Fácil</button><button data-m="2">Difícil</button></div>
    <div class="stats"><div class="st"><b id="pts">0</b><span>pontos</span></div></div>
    <div class="wrap"><canvas id="mcv"></canvas><div class="ov" id="mov"></div></div>
    <div class="msg" id="mmsg"></div>
    <div class="row"><button class="pb f" id="mnew">Novo jogo</button></div>
  </div>
</section>
```

## Exceções dos jogos de percepção
- Pattern: painel `#000`, casas arredondadas em degradê (topo `#f8c95a`→`#45d5a8`→`#3aa8ff`, base `#3a961c`→`#007585`→`#6a3aa8`); o matiz gira a cada nível.
- Tempo e Som: palco `#000` com anéis ou ondas em `--lil`/`--blu`; placar grande em Space Grotesk.
- Cor por Memória: o palco inteiro é a cor; sliders H, S, B verticais com a prévia ao lado.

## 4. Novo jogo
1. Em `const ART={…}` (antes de `GAMES`): `meujogo:` + SVG `viewBox="0 0 120 100"`, traço `${K}` 2–3px, `stroke-linecap:round`. Chapado: `${K}`, `#f5efe4`, `#e8d8c9` e um acento (`#f3701e`, `#a6f01c`, `#1e9be8`, `#f08ad8`). Sem gradiente nem sombra.
2. Em `const GAMES=[…]`: `{id:'meujogo',n:'Meu Jogo',d:'Frase curta.',c:'var(--lime)'}`. `c` é a cor do cartucho.
3. Crie `<section class="scr" id="s-meujogo">` como no exemplo.
4. Estilos novos no `<style>`, em bloco `/* meu jogo */`, usando só as variáveis.

## 5. Responsividade e toque
- Altura de tela: `100dvh`, nunca `100vh` (no Safari do iPhone a barra some e corta a tela).
- Alvos de toque: `min-height:44px` (`.pb`); 40px só em barras compactas.
- Tabuleiros e canvas: `touch-action:none`; botões: `touch-action:manipulation`; `body.nozoom` evita zoom no duplo toque.
- Áreas seguras: `env(safe-area-inset-top|bottom)`.
- Grade de cartuchos: `repeat(auto-fill,minmax(min(100%,290px),1fr))`; até 640px, gaps menores e `.stats` em linha única.
- `prefers-reduced-motion`: desligue animações e transições.
