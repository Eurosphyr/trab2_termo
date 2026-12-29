# Termo

Clone do jogo **Termo** (adivinhação de palavras, tipo Wordle) em C puro,
trabalho de Algoritmos — assinado por Miguel e Pedro.

## O que o jogo faz

- Palavras secretas de 5 letras sorteadas de uma lista embutida de ~880 palavras.
- 6 tentativas para acertar. Cada palpite é avaliado letra a letra:
  - **verde** — letra certa na posição certa;
  - **amarelo** — letra existe na palavra, mas em outra posição;
  - **cinza** — a letra não está na palavra.
- As cores saem pelo atributo de console do Windows (`SetConsoleTextAttribute`).
- Um "teclado" mostra o status de cada letra A–Z conforme o jogo avança.
- Valida palpite: exatamente 5 letras, só letras (sem números/símbolos),
  aceita maiúsculas/minúsculas.

## Como compilar/rodar

Feito para console Windows (`windows.h`, `conio`/`system("cls")`):

```bash
gcc termo.c -o termo && ./termo.exe
```

No Linux dá para adaptar trocando as chamadas de console por ANSI escape e
`clear`, mas o código como está é do Windows.