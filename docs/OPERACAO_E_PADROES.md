# Operação e Padrões do Repositório

## Objetivo Operacional

Este repositório é um backend estático de conteúdo. Ele não entrega interface, apenas dados e markdown para consumidores externos.

## Princípios

- Fonte única de conteúdo para múltiplos front-ends
- Contrato estável no `posts/index.json`
- Separação entre conteúdo, metadados e assets

## Convenções

- Slug: `kebab-case`, sem acentuação e sem espaços
- Data: `YYYY-MM-DD`
- Arquivos de post: `posts/<slug>.md`
- Assets: manter nomes curtos e descritivos

## Estrutura Recomendada de Item no Manifesto

Exemplo de referência:

```json
{
  "slug": "meu-post-tecnico",
  "title": "Meu Post Técnico",
  "description": "Resumo objetivo do conteúdo.",
  "date": "2026-05-18",
  "tags": ["web", "arquitetura"],
  "coverImage": "assets/capas/meu-post.jpg",
  "contentPath": "posts/meu-post-tecnico.md"
}
```

## Evolução sem Quebra

Quando precisar adicionar campos novos, mantenha compatibilidade com consumidores antigos:

- adicionar campos opcionais
- evitar renomear campos existentes
- evitar alterar tipo de campo já consumido

## Governança Leve

- PRs de conteúdo devem seguir o checklist de publicação
- Mudanças de contrato devem ser documentadas neste arquivo
