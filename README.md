# Protocolo 72

Guia e ferramentas gratuitas de preparação civil para famílias em Portugal: o que fazer nas primeiras 72 horas de uma emergência.

## O que está neste repositório

- `index.html` — página principal e de venda do guia.
- `checklist.html` — checklist interativo, com progresso guardado localmente.
- `amostra.html` — amostra gratuita: as primeiras 6 horas.
- `plano-familiar.html` — gerador de plano familiar imprimível.
- `manifest.webmanifest`, `sw.js`, `icon.svg` — base PWA para instalação e consulta offline.
- `og-cover.svg` — imagem de partilha.

## Princípios

- Sem alarmismo e sem promessas milagrosas.
- Conteúdo adaptado a Portugal e em português europeu.
- Complementa, nunca substitui, a Proteção Civil e o 112.
- Dados das ferramentas gratuitas ficam no aparelho do utilizador.

## Medição

Eventos principais no Google Analytics:

- `click_checklist`, `click_amostra`, `click_plano_familiar`
- `checklist_open`, `checklist_item`, `checklist_imprimir`
- `amostra_open`, `plano_familiar_open`, `plano_familiar_criado`
- `click_comprar`, `click_comprar_amostra`, `click_partilhar`
- `instalar_click`, `pwa_instalada`

## Próximos passos

Ver `ROADMAP.md`.
