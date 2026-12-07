# Design For Clothing

A four-page clothing store website in HTML and CSS, with editorial styling and Portuguese copy, built from a simulated client brief.

**English** · [Português](#português)

## Overview

Design For Clothing is a static storefront for a fictional fashion brand. It presents the brand, tells its story, displays a photo gallery of looks and offers contact and feedback forms. The emphasis is on art direction: large imagery, serif display typography, warm earthy tones and a fixed desktop canvas.

## Pages

| Page | Purpose |
| --- | --- |
| `index.html` | Home — yellow banner, brand statement, three clickable looks (Confiança, Elegância, Conforto) and a closing call to action. |
| `quem_somos.html` | About — brand history, store image and mission statement. |
| `galeria.html` | Gallery — 37 look thumbnails in a grid; each opens a detail page in a new tab. |
| `contato.html` | Contact — a contact form (name, email, phone) and a separate feedback form, each with submit and reset buttons. |

## Features

- Consistent navigation across all four pages: Principal, Quem somos, Galeria, Contato.
- Reusable footer ("Todos os Direitos Reservados" / "CLOTHING.").
- A separate stylesheet per page, sharing the same typography and color language.
- Google Fonts: Belleza for body text and Cinzel Decorative for headings (Bodoni Moda and Playfair Display are also linked).
- Warm brown and beige palette (`#8d7558`, `#d4ccba`, `#c5b49c`, `#cfcbc1` and related tones).
- Hover effects on images and links; the home-page photos double as gallery links.
- Contact and feedback forms are front-end only (GET, no backend).

## Tech stack

HTML5, CSS3 and Google Fonts. No JavaScript, framework or build step.

## Project structure

```text
design-for-clothing/
├── index.html        # Home
├── quem_somos.html   # About the brand
├── galeria.html      # Photo gallery
├── contato.html      # Contact and feedback forms
└── css/
    ├── estilo.css      # Home styles
    ├── quem_somos.css  # About styles
    ├── galeria.css     # Gallery grid
    └── contato.css     # Form styles
```

> **Asset note:** the pages reference `imagens/` (banner and model photos), and `galeria.html` links to detail pages inside `galeria aberta/`, styled by `galeria aberta css/`. Those images and detail pages belong to the original full project and are **not** part of this code-only repository, so thumbnails and gallery links will not resolve here.

## Getting started

No build or server is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/Wendelljca/design-for-clothing.git
   ```

2. Open `index.html` in a browser and navigate through the menu.

## Notes and limitations

- The layout is built for a fixed 1400 px canvas and has no media queries; on smaller screens it overflows horizontally and requires scrolling.
- Gallery thumbnails are `<a target="_blank">` links; without the `galeria aberta/` pages, clicking them leads to missing files.
- Forms use `method="get"` with an empty `action`; nothing is sent to a server.
- The home and about pages share the same document title ("Design For Clothing Website"); gallery and contact have their own titles.
- The site is entirely in Brazilian Portuguese.

## Course context

Course project (November 2025) with a simulated client brief: a four-page site with custom typography and a photo gallery.

---

## Português

### Visão geral

Design For Clothing é uma vitrine estática de uma marca de moda fictícia. Ela apresenta a marca, conta sua história, exibe uma galeria de fotos de looks e oferece formulários de contato e feedback. A ênfase está na direção de arte: imagens grandes, tipografia serifada de destaque, tons terrosos e uma tela fixa para desktop.

### Páginas

| Página | Propósito |
| --- | --- |
| `index.html` | Principal — banner amarelo, manifesto da marca, três looks clicáveis (Confiança, Elegância, Conforto) e chamada final. |
| `quem_somos.html` | Quem somos — história da marca, imagem da loja e declaração de missão. |
| `galeria.html` | Galeria — 37 miniaturas de looks em grade; cada uma abre uma página de detalhe em nova aba. |
| `contato.html` | Contato — formulário de contato (nome, e-mail, telefone) e formulário separado de feedback, ambos com botões de enviar e limpar. |

### Funcionalidades

- Navegação consistente nas quatro páginas: Principal, Quem somos, Galeria e Contato.
- Rodapé reutilizável ("Todos os Direitos Reservados" / "CLOTHING.").
- Uma folha de estilos por página, compartilhando a mesma tipografia e linguagem de cores.
- Google Fonts: Belleza no corpo do texto e Cinzel Decorative nos títulos (Bodoni Moda e Playfair Display também são carregadas).
- Paleta de marrons e beges (`#8d7558`, `#d4ccba`, `#c5b49c`, `#cfcbc1` e tons relacionados).
- Efeitos de hover em imagens e links; as fotos da página inicial também funcionam como links para a galeria.
- Os formulários de contato e feedback são apenas front-end (GET, sem backend).

### Tecnologias

HTML5, CSS3 e Google Fonts. Sem JavaScript, framework ou build.

### Estrutura

```text
design-for-clothing/
├── index.html        # Principal
├── quem_somos.html   # História da marca
├── galeria.html      # Galeria de fotos
├── contato.html      # Formulários de contato e feedback
└── css/
    ├── estilo.css      # Estilos da página inicial
    ├── quem_somos.css  # Estilos da página Quem somos
    ├── galeria.css     # Grade da galeria
    └── contato.css     # Estilos dos formulários
```

> **Observação sobre assets:** as páginas referenciam `imagens/` (banner e fotos de modelos), e `galeria.html` aponta para páginas de detalhe em `galeria aberta/`, estilizadas por `galeria aberta css/`. Essas imagens e páginas de detalhe pertencem ao projeto completo original e **não** fazem parte deste repositório somente de código, então as miniaturas e os links da galeria não vão funcionar aqui.

### Como executar

Não precisa de build nem de servidor.

1. Clone o repositório:

   ```bash
   git clone https://github.com/Wendelljca/design-for-clothing.git
   ```

2. Abra `index.html` no navegador e navegue pelo menu.

### Observações e limitações

- O layout foi construído para uma tela fixa de 1400 px e não tem media queries; em telas menores o conteúdo ultrapassa a largura e exige rolagem horizontal.
- As miniaturas da galeria são links `<a target="_blank">`; sem as páginas em `galeria aberta/`, clicar leva a arquivos inexistentes.
- Os formulários usam `method="get"` com `action` vazio; nada é enviado a um servidor.
- As páginas inicial e Quem somos compartilham o mesmo título de documento ("Design For Clothing Website"); Galeria e Contato têm títulos próprios.
- O site é inteiramente em português do Brasil.

### Contexto do projeto

Projeto de curso (novembro de 2025) com brief de cliente simulado: site de quatro páginas com tipografia própria e galeria de fotos.
