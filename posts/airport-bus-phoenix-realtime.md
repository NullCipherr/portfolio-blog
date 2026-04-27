# Airport Bus: operações aeroportuárias realtime com Phoenix e Vue

O Airport Bus centraliza operações críticas com abordagem realtime-first. A combinação entre API em Phoenix, autenticação stateless e frontend Vue 3 garante fluxo claro para operação diária e evolução segura do produto.

## Fluxo principal de execução

1. Frontend autentica com `POST /api/auth/login`.
2. Backend valida credenciais e emite token assinado com `Phoenix.Token`.
3. Rotas privadas passam pelo plug de autorização.
4. Regras de negócio ficam centralizadas no contexto `Ops`.
5. Eventos são publicados em `ops:lobby` para atualização sem refresh.

## Escolhas de engenharia com foco operacional

- Contexto de domínio único para reduzir duplicação de regra em controllers.
- Channels como mecanismo nativo de realtime com boa relação custo/valor.
- Pipeline shell de validação com relatórios versionados em `docs/reports/`.
- Separação backend/frontend para deploy independente.

## Interlinks recomendados

- [Repositório: Airport Bus](https://github.com/NullCipherr/Airport-Bus)
- [Próxima leitura: Mercury Server e backend low-level](https://nullcipherr.github.io/blog/post.html?slug=mercury-server-zig-http11)
- [CTA: conversar sobre produto realtime](https://nullcipherr.github.io/#contato)
