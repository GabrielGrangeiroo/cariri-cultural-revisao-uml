# Diagramas de estados

## Estados do Equipamento Cultural

**Responsável:** Gabriel · Tarefa: [#18](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/18) · [página do diagrama](../modelos/estados-equipamento-cultural)

![Diagrama de estados do Equipamento Cultural](../docs/diagramas/estados-equipamento-cultural.png)

- [Código PlantUML](diagramas/codigo/estado-equipamento-cultural)

## Estados da Oferta

**Responsável:** Alan · Tarefa: [#17](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/17) · [página do diagrama](../modelos/estados-oferta)

![Diagrama de estados da Oferta](../docs/diagramas/estados-oferta.png)

**ST02** · Autor: Alan · Revisor: Gabriel. Mostra o ciclo de vida de uma oferta com os estados de `EnumEstadoPublicacao` (CLS01): nasce `PUBLICADO` ou `PENDENTE` conforme os dados mínimos e o estabelecimento ativo (UC-044), alterna entre esses dois estados nas edições (UC-045) e quando o estabelecimento é inativado, e termina `INATIVO` pela remoção (UC-046) ou `ARQUIVADO` pela expiração da validade (RN-073). As setas tracejadas em vermelho são transições inválidas que o sistema bloqueia.

A issue #17 propunha os estados rascunho, ativa, expirada e removida. Eles correspondem, nessa ordem, a `PENDENTE`, `PUBLICADO`, `ARQUIVADO` e `INATIVO`; foram usados os nomes do diagrama de classes para manter a consistência.

- [Código PlantUML](diagramas/codigo/estado-oferta)
