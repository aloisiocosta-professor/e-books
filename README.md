# e-books

Plataforma independente para criação de livros infantis personalizados.

## Estado

MVP em desenvolvimento. Não utilizar dados reais de crianças nesta fase.

## Experimentar o MVP local

A branch `main` documenta o projeto. O MVP executável está em [feature/mvp-001-local](https://github.com/aloisiocosta-professor/e-books/tree/feature/mvp-001-local). Depois de clonar, execute `git switch feature/mvp-001-local`, `npm test` e `npm start` com Node.js 20 ou maior (o CI usa Node 22). Abra http://localhost:3000.

Use dados fictícios, como Lia, 8 anos, tema Floresta. Espere quatro páginas de texto gerado pelo simulador; a impressão é do navegador. Esta execução não chama um provedor pago. O workflow de Pages publica apenas a parte estática por execução manual e não implanta a API Node.

## Diretrizes

- HTML, CSS e JavaScript no frontend.
- Node.js no backend.
- Geração simulada local antes de integrar provedores pagos de IA.
- Privacidade e revisão humana antes da publicação.
