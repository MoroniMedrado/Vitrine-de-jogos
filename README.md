# Vitrine-de-jogos
# 🎮 Pixel Vault — Vitrine de Jogos

Página de vitrine de jogos desenvolvida por **Moroni Prates Medrado** como projeto de estudo de HTML e CSS. O site apresenta um catálogo de jogos indies em cards, com um jogo em destaque e layout responsivo.

🔗 **Veja o site:** https://moronimedrado.github.io/Vitrine-de-jogos.git

## O que tem na página

- **Menu fixo no topo**, com links que levam às seções da página.
- **Hero:** seção de apresentação com título e botão.
- **Catálogo:** 6 jogos em cards, cada um com capa, tags, descrição e nota.
- **Jogo do mês:** seção de destaque com a capa em tamanho maior.
- **Sobre e rodapé.**
- **Responsivo:** no celular o layout se reorganiza em uma coluna.

## Tecnologias

- HTML5 (tags semânticas: `header`, `nav`, `main`, `section`, `article`, `footer`)
- CSS3
  - Grid com `auto-fit` para os cards
  - Flexbox
  - Variáveis CSS (`:root`)
  - `position: sticky` no menu
  - Efeitos de `:hover` e `transition`
  - `object-fit: cover` nas capas
  - Media queries para telas pequenas

## Estrutura

```
vitrine-de-jogos/
├── index.html
├── style.css
└── img/
    ├── hades.jpg
    ├── cuphead.jpg
    ├── celeste.jpg
    ├── stardew-valley.jpg
    ├── hollow-knight.jpg
    └── it-takes-two.jpg
```

## Como rodar

1. Clone o repositório:
   ```
   git clone https://github.com/MoroniMedrado/Vitrine-de-jogos.git
   ```
2. Abra a pasta e dê dois cliques no `index.html`.

## Aprendizados

Neste projeto, pratiquei a criação de layouts com Grid e Flexbox, a estilização de cards com efeitos de hover, o uso de variáveis CSS para manter o visual consistente e a adaptação da página para telas pequenas com media queries.

## Observação

As capas e os nomes dos jogos pertencem aos seus respectivos desenvolvedores e são usados aqui apenas para fins de estudo. As notas e os textos são opiniões pessoais.

## Autor

- GitHub: https://github.com/MoroniMedrado