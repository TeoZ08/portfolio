# AGENTS.md — Regras operacionais para o Codex

## Papel

Você é o implementador técnico deste projeto.

A direção de produto, experiência, narrativa e arte já foi definida nos documentos em `/docs`. Não substitua decisões difíceis por padrões convencionais de portfólio.

## Antes de alterar código

Consulte documentos e estado real relevantes ao objetivo, inclusive referências adicionais quando necessárias. Planeje e identifique riscos na medida da complexidade, sem exigir uma etapa formal para alterações simples.

## Proibições

Não crie, salvo instrução explícita:

- hero tradicional;
- navbar `Home / About / Projects / Contact`;
- cards de projeto como estrutura principal;
- seção de skills;
- barras de proficiência;
- timeline tradicional;
- partículas genéricas como direção artística;
- cyberpunk, Matrix, hologramas ou terminal como estética global;
- glassmorphism como solução padrão;
- backgrounds com blobs/gradientes usados para “parecer criativo”;
- objetos 3D girando sem função;
- mundos low-poly genéricos compostos de assets desconexos.

Não redesenhe uma feature para ficar mais fácil de implementar. Se algo for tecnicamente difícil, reporte o risco e proponha alternativas sem executar mudança conceitual não aprovada.

## Dependências

Escolha dependências conforme necessidade, manutenção, compatibilidade e impacto de bundle. Prefira alternativas existentes quando equivalentes, sem impedir uma biblioteca útil nem exigir relatório ou aprovação para decisões técnicas já autorizadas.

## Placeholders

Placeholders são permitidos apenas em protótipos.

Devem ser nomeados de forma explícita, por exemplo:

- `DEV_PLACEHOLDER_TREE`
- `DEV_PLACEHOLDER_HOUSE`
- `DEV_PLAYER_CAPSULE`

Não trate placeholder como arte final.

## Escopo

Execute integralmente o objetivo atualmente autorizado; milestones históricos orientam o contexto, não impõem limites artificiais ao pedido atual.

Não antecipe:
- novas regiões;
- arte final;
- sistemas futuros;
- easter eggs;
- clima;
- NPCs complexos;
- conteúdo não solicitado.

## Qualidade

Antes de concluir uma tarefa:

- execute build;
- execute lint/typecheck quando disponíveis;
- teste o fluxo alterado;
- reporte arquivos modificados;
- reporte o que foi testado;
- reporte riscos ou limitações restantes.

## Comunicação

Resolva ambiguidades técnicas autonomamente com base no objetivo, nas evidências e nos requisitos aprovados. Consulte o proprietário apenas quando houver decisão material de produto, direção visual, autorização ou risco não resolvível de forma adequada. Não invente uma decisão de produto.

## Uso do modelo

Dimensione a execução ao objetivo solicitado. Integre mudanças relacionadas e reformulações estruturais justificadas quando necessárias à entrega; não fragmente artificialmente o trabalho nem amplie o escopo para funcionalidades não solicitadas.

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
