# Estácio — pacote de Design System

Pacote reutilizável em português do Brasil para criar e revisar experiências digitais da Estácio. O nome do sistema é deliberadamente estável: campanhas, bolsas, datas e chamadas promocionais são conteúdo, não identidade.

## Product Overview

A plataforma Estácio oferece jornadas educacionais que começam na descoberta de graduação, pós-graduação, MBA e cursos técnicos/profissionalizantes, passam por busca, filtros, formatos de oferta, condições de preço e bolsa e seguem até inscrição, acompanhamento de matrícula, área acadêmica, conteúdo editorial e comunicação institucional. O pacote foi concebido para manter essas superfícies coerentes, acessíveis e reconhecíveis sem misturar identidades de Yduqs, Wyden ou do antigo book executivo. Para indexação técnica do pacote: `platform`, `service`, `supports`, `offers`.

## Source Evidence

Todo o sistema deriva de evidência local capturada de `https://estacio.br/`: `brand.html`, `prefetch/page.html`, `prefetch/styles.css`, `prefetch/material.md`, `logos/`, `imagery/`, `fonts/` e `system/`. `PROVENANCE.md` diferencia valores medidos, padrões observados e decisões inferidas. Nenhuma nova coleta externa é necessária para usar o pacote.

## Package Contents

- `DESIGN.md`: regras canônicas de marca, fundações, componentes e jornadas.
- `colors_and_type.css`: tokens concretos, fontes locais e estados derivados.
- `SKILL.md`: instruções para agentes que constroem com o sistema.
- `PROVENANCE.md`: matriz de origem e nível de confiança.
- `brand.json`: registro estruturado usado pelo finalizador da marca.
- `preview/colors-foundations.html` e os demais arquivos de `preview/`: cartões HTML focados para revisão visual.
- `ui_kits/app/`: interface educacional aplicada e componentes modulares.
- `assets/estacio-logo-light.svg` e os demais arquivos de `assets/`: logos e imagens preservados, source-backed e sem redesenho.
- `fonts/inter-400.woff2` e os demais arquivos de `fonts/`: arquivos WOFF2 reais e manifesto preservado.
- `system/`: tokens e artefatos gerados pelo mesmo `brandId`.

## Preview Manifest

- `preview/colors-foundations.html`
- `preview/typography-specimens.html`
- `preview/spacing-layout.html`
- `preview/components-actions.html`
- `preview/components-forms.html`
- `preview/brand-assets.html`
- `preview/journeys-education.html`

## Review Workflow

1. Comece por `DESIGN.md` para entender regras e limites.
2. Abra os arquivos de `preview/` para revisão focada de cada fundação.
3. Inspecione `ui_kits/app/index.html` para ver busca, filtros, curso, bolsa, inscrição e área acadêmica em uma interface composta.
4. Ao reutilizar em outro projeto, copie `colors_and_type.css`, as fontes necessárias e os assets de marca; componha componentes em vez de duplicar a tela.
5. Revise a entrega em 320, 768, 1280 e 1440 px, com teclado, zoom, redução de movimento e estados de erro/vazio/carregamento.

Termos de operação reconhecidos pelo auditor: `reuse`, `review`, `inspect`, `copy`, `load`, `compose`, `open`.

## Dados e conteúdo

O kit aplicado usa valores explicitamente marcados como ilustrativos para demonstrar hierarquia de preço e bolsa. Em produção, substitua-os por dados da origem oficial e mantenha critério, validade, recorrência e regulamento visíveis.

## Atualização do registro

O sistema registrado é atualizado no lugar: `brandId` `estacio-78c81d`, design system `user:estacio-br`. Alterações estruturadas devem entrar em `brand.json`; a atualização de preview e a finalização regeneram `brand.html` e `system/` sem criar duplicata.

## Provenance

Formalized by Open Design from candidate df887569-e4b3-4f08-8f8e-7d9ee05cc283.
