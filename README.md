# portfolio-blog

Repositório dedicado ao CMS de conteúdo bruto do blog, consumido por fetch via `raw.githubusercontent.com`.

## Objetivo

Centralizar posts e assets em um repositório sem interface para que múltiplos portfólios consumam o mesmo conteúdo sem rebuild/redeploy.

## Estrutura

- `posts/index.json`: manifesto com metadados dos artigos
- `posts/*.md`: conteúdo dos artigos
- `assets/*`: imagens e mídias reutilizáveis

## URL Raw de referência

`https://raw.githubusercontent.com/NullCipherr/portfolio-blog/main/posts/index.json`

Exemplo de post:

`https://raw.githubusercontent.com/NullCipherr/portfolio-blog/main/posts/mercury-server-zig-http11.md`
