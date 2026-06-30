# CondoGest — Landing Page

Landing page de lançamento do **CondoGest**, sistema de gestão condominial que substitui planilhas, papel e aplicativos genéricos por um painel único de despesas, pagamentos, prestadores e relatórios.

🔗 **Link:** CaioEmannuelDiniz.github.io/condogest-landing

## Sobre o projeto

Este repositório contém a landing page de pré-lançamento do CondoGest, desenvolvida como parte da Fase 1 (Marketing) do projeto, na disciplina de [nome da disciplina] — UNIFACISA.

A página apresenta o produto, o problema que ele resolve, as funcionalidades do painel, o público-alvo e a persona principal, encerrando com uma chamada para entrar na lista de espera.

## Tecnologias

- HTML5
- CSS3 (sem frameworks, todo o estilo está embutido no próprio `index.html`)
- JavaScript vanilla (apenas para a animação de *scroll reveal* via `IntersectionObserver`)
- Fontes: [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans), [Inter](https://fonts.google.com/specimen/Inter) e [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono), via Google Fonts

Não há build step, dependências de pacotes ou frameworks — é um único arquivo HTML autocontido, pronto para rodar em qualquer servidor estático.

## Estrutura

```
.
├── index.html        # página completa (HTML + JS)
├── assets/
│   └── images
│   ├──── favicon.jpg   # ícone da marca
│   └── css
│   └───── style   # estilização da pagina 
│
└── README.md
```

## Como rodar localmente

Não é necessário nenhum servidor especial. Basta abrir o arquivo no navegador:

```bash
git clone https://github.com/seu-usuario/condogest-landing-page.git
cd condogest-landing-page
open index.html        # macOS
# ou: start index.html (Windows) / xdg-open index.html (Linux)
```

Ou, para servir localmente com live reload:

```bash
npx serve .
```

## Publicando com GitHub Pages

1. Vá em **Settings → Pages** no repositório.
2. Em **Branch**, selecione `main` e a pasta `/ (root)`.
3. Salve — a página ficará disponível em `https://seu-usuario.github.io/condogest-landing-page/`.

## Identidade visual

| Token | Cor |
|---|---|
| Deep Teal | `#0E3331` |
| Teal | `#134C47` |
| Coral (ação) | `#F2664B` |
| Amber (destaque) | `#F0A93C` |
| Cream (fundo) | `#F3EEE3` |

## Equipe

Matheus Batista Luna · Caio Emmanuel · Gabriel Freitas
Docente: Sheila · UNIFACISA · Campina Grande/PB

## Licença

Projeto acadêmico, desenvolvido para fins de avaliação na disciplina de Marketing Digital — UNIFACISA.