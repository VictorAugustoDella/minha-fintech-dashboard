# Minha Fintech

Dashboard **Visão geral** da conta pessoal, desenvolvido para uma atividade do curso de Análise e Desenvolvimento de Sistemas da FIAP. A tela resume o saldo, as receitas, as despesas e as movimentações de outubro de 2026.

## Abrir a tela

Abra o arquivo `index.html` diretamente no navegador. Mantenha as pastas `css` e `assets` junto ao HTML para carregar os estilos e fontes via `file://`. A tela funciona offline, sem servidor ou instalação de dependências.

## Tecnologias

A interface usa HTML5 semântico, Tailwind CSS, CSS personalizado, fontes locais Inter e Manrope e ícones Lucide em SVG incorporados ao HTML.

## Estrutura e recompilação

- `index.html` contém a única tela do projeto.
- `css/` contém a entrada do Tailwind, o CSS compilado e os estilos da tela.
- `assets/` reúne as fontes locais e as licenças das fontes e dos ícones.
- `package.json` e `package-lock.json` definem o comando de build e fixam as dependências de compilação.

Para recompilar o Tailwind após alterar as classes do HTML ou os tokens em `css/input.css`, execute os comandos abaixo na pasta do projeto com Node.js e npm instalados.

```sh
npm ci
npm run build
```

O comando gera `css/tailwind.css`. Mantenha esse arquivo compilado na entrega. Os estilos específicos da tela ficam em `css/style.css`.

## Dados da demonstração

Os valores e as movimentações são demonstrativos. A distribuição semanal do fluxo de caixa é ilustrativa e totaliza R$ 7.800,00 em receitas e R$ 3.520,00 em despesas. O período é fixo e as ações de cadastro, histórico completo e navegação para outras telas estão indisponíveis nesta versão.

As licenças de Inter, Manrope e Lucide estão em `assets/fonts` e `assets/icons`. A licença MIT do Tailwind CSS acompanha o CSS compilado em `css/LICENSE-tailwind.txt`.
