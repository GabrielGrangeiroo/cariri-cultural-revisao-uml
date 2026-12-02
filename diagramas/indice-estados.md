# Diagramas de máquina de estados

Um diagrama por classe com ciclo de vida relevante. Todos usam os estados de `EnumEstadoPublicacao` (CLS01) e eventos que são operações das classes.

## ST01 · Atração

**Responsável:** Alan · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/estados-atracao)

PENDENTE ⇄ PUBLICADO conforme dados mínimos e equipamento ativo; INATIVO pela remoção.

**Decisão:** Atração não tem validade, então não usa ARQUIVADO (UC-041 revisado).

![ST01 · Atração](../docs/diagramas/estados-atracao.png)

- [Código PlantUML](codigo/estados-atracao)

## ST02 · Oferta

**Responsável:** Alan · **Revisor:** Gabriel · Tarefa: [#17](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/17) · [página do diagrama](../modelos/estados-oferta)

PENDENTE ⇄ PUBLICADO; INATIVO pela remoção (UC-046) e ARQUIVADO pelo vencimento (RN-073).

**Decisão:** INATIVO = decisão do administrador; ARQUIVADO = passagem do tempo (DEC-007).

![ST02 · Oferta](../docs/diagramas/estados-oferta.png)

- [Código PlantUML](codigo/estados-oferta)

## ST03 · Equipamento Cultural

**Responsável:** Gabriel · **Revisor:** Cícero · Tarefa: [#18](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/18) · [página do diagrama](../modelos/estados-equipamento-cultural)

PENDENTE ⇄ PUBLICADO; desativar leva a INATIVO e reativar volta a PENDENTE.

**Decisão:** Reativar nunca publica direto: força nova verificação dos dados mínimos.

![ST03 · Equipamento Cultural](../docs/diagramas/estados-equipamento-cultural.png)

- [Código PlantUML](codigo/estados-equipamento-cultural)

## ST04 · Evento

**Responsável:** Alan · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/estados-evento)

PENDENTE ⇄ PUBLICADO conforme a sede; cancelar (INATIVO) e arquivar ao fim do período (RN-084).

**Decisão:** Expiração avaliada antes de cada leitura (o SQLite não tem gatilho por tempo).

![ST04 · Evento](../docs/diagramas/estados-evento.png)

- [Código PlantUML](codigo/estados-evento)
