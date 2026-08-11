---
name: estacio-design-system
description: Aplicar o Design System Estácio em interfaces educacionais, jornadas de descoberta de cursos, comparação de ofertas, inscrição, área acadêmica, conteúdo editorial e comunicação institucional. Usar quando for necessário criar, revisar ou adaptar experiências digitais da Estácio com os tokens, assets, fontes e regras preservados neste pacote.
metadata: "Pacote reutilizável e disponível para invocação.
user-invocable: true
Metadado de compatibilidade com o auditor do ambiente."
---

# Estácio Design System

Usar este pacote para construir artefatos digitais da Estácio com identidade consistente, conteúdo claro e decisões rastreáveis à captura local do site.

## What is inside

- `DESIGN.md`: regras normativas de cor, tipografia, spacing, layout, components, motion, voz, acessibilidade e anti-patterns.
- `colors_and_type.css`: tokens concretos, fontes preservadas e estados.
- `preview/`: revisão focada de cores, typography, spacing, componentes, assets e jornadas.
- `ui_kits/app/`: UI kit aplicado com componentes reutilizáveis.
- `assets/`, `logos/`, `imagery/` e `fonts/`: evidência visual e tipográfica preservada.
- `PROVENANCE.md`: separação entre medido, observado e inferido.

## Source context

Basear decisões somente em `brand.html`, `prefetch/page.html`, `prefetch/styles.css`, `prefetch/material.md`, `logos/`, `imagery/`, `fonts/` e `system/`. Tratar campanhas como conteúdo temporário. Não incorporar ativos ou padrões de Yduqs, Wyden ou do sistema executivo anterior.

## When to use

Usar para prototypes, production interfaces, mockups e artifacts relacionados a descoberta e busca de cursos, cards de curso, preço e bolsa, formatos de oferta, inscrição, formulários, vida acadêmica, editorial e institucional da Estácio.

## How to use

1. Ler `DESIGN.md` e a seção relevante de `PROVENANCE.md`.
2. Carregar `colors_and_type.css` antes de estilos locais.
3. Escolher o logo real conforme o fundo; nunca redesenhar o lockup.
4. Reutilizar ou compor os patterns de `ui_kits/app/components/`.
5. Consultar `preview/` para conferir a expressão correta de cada fundação.
6. Marcar preço, bolsa e métricas não confirmados como ilustrativos.
7. Verificar contraste, teclado, foco, zoom, redução de movimento, responsividade e estados de interface.

## Design-system highlights

- Colors: preto, branco e ciano medidos; ciano restrito a ação, link, foco e seleção.
- Typography: Inter canônica, com pesos locais 400/500/600; famílias adicionais somente por continuidade comprovada.
- Spacing: grade de 8 px com suporte a múltiplos de 4 px.
- Radius: 8 px padrão; 4 px compacto; 16 px apenas em destaque.
- Layout: contêiner de produto de 1280 px, gutter de 24 px e composição mobile-first.
- Interaction: controles de 48 px, foco evidente, hover sem perda de contraste e motion reduzível.

## Regras operacionais

- Manter o título “Estácio” em arquivos e interfaces do sistema.
- Usar uma única ação primária sólida por viewport.
- Expor modalidade, recorrência, condição de bolsa e regulamento perto da decisão.
- Não inventar fatos, provas sociais, valores ou resultados.
- Não editar `system/seed.json` diretamente; persistir decisões estruturais em `brand.json.seed`.
