# OffPlay — Regras 
- App 100% offline em um único index.html + sw.js. 
- Não mude o design base: fundo #1f1d1d, cards #2a2727, bordas #4b607f, bege 
#e8d8c9, laranja #f3701e, verde #a6f01c. Fontes Space Grotesk e Space Mono. 
- Reutilize as classes .scr .top .pb .seg .stats .ov .msg .dlg e os 
utilitários store.get/set, beep(), overlay(). 
- Jogo novo entra em GAMES e ART seguindo o DESIGN.md. 
- Edições pequenas. Nunca reescreva o index.html inteiro. 
- Ao terminar, aumente a VERSAO do cache no sw.js. 
- Não crie arquivos de teste. Eu testo com Live Server.

Nota para o Claude ao reproduzir este guia: quando o usuário disser, leia o 
CLAUDE.md da pasta, abra só os arquivos citados em @ , siga o prompt do código pedido, 
edite apenas o necessário, mostre o resumo do que mudou e lembre o passo "Depois". Não 
avance para o próximo código sem o usuário pedir.
