# Diagramas de sequência

Os diagramas estão organizados pelo número do caso de uso.

## Sequência — UC-006

![Diagrama de sequência do UC-006](../docs/diagramas/sequencia-uc-006.png)

- [Código PlantUML](diagramas/codigo/sequencia-uc-006)

## Sequência — UC-034

![Diagrama de sequência do UC-034](../docs/diagramas/sequencia-uc-034.png)

- [Código PlantUML](diagramas/codigo/sequencia-uc-034)

## Sequência — UC-038

![Diagrama de sequência do UC-038](../docs/diagramas/sequencia-uc-038.svg)

- [Código PlantUML](diagramas/codigo/sequencia-uc-038)
- [Arquivo PlantUML editável](../docs/diagramas/sequencia-uc-038.puml)

## Sequência — UC-039

![Diagrama de sequência do UC-039](../docs/diagramas/sequencia-uc-039.png)

**SEQ05** · Autor: Alan · Revisor: Gabriel. Mostra o fluxo principal do cadastro de atração com as classes e métodos do CLS01: a sessão é validada (`Sessao.findOneValidByToken`), o perfil é autorizado (`AdministradorEquipamento.can`), `Atracao.create` define o estado por `getMissingData` e `updateVisibility` e grava a operação com `RegistroAuditoria.create`. Os blocos `alt` mostram E1, E2 e A1.

- [Código PlantUML](diagramas/codigo/sequencia-uc-039)

## Sequência — UC-044

![Diagrama de sequência do UC-044](../docs/diagramas/sequencia-uc-044.png)

**SEQ06** · Autor: Alan · Revisor: Gabriel. Mesmo padrão do SEQ05, aplicado à oferta: autorização por `AdministradorEstabelecimento.can`, criação por `Oferta.create`, estado definido por `getMissingData` e `updateVisibility` (RN-069, RN-071, RN-072) e registro em `RegistroAuditoria.create`. Os blocos `alt` mostram E1 (estabelecimento de outro administrador), E2 (período de validade inválido) e A1 (oferta pendente).

- [Código PlantUML](diagramas/codigo/sequencia-uc-044)

## Sequência — UC-045

![Diagrama de sequência do UC-045](../docs/diagramas/sequencia-uc-045.svg)

- [Código PlantUML](diagramas/codigo/sequencia-uc-045)
- [Arquivo PlantUML editável](../docs/diagramas/sequencia-uc-045.puml)
