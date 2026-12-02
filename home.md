# Cariri Cultural: TP1 de Modelagem e Design de Software (UFCA 2026.2)

Equipe 2 (Grupo 02): Alan, Cícero, Neto e Gabriel.

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Modelagem funcional](#2-modelagem-funcional)
3. [Modelagem estrutural](#3-modelagem-estrutural)
4. [Modelagem comportamental](#4-modelagem-comportamental)
5. [Responsáveis por integrante](#5-responsáveis-por-integrante)
6. [Implementação](#6-implementação)
7. [Referências e material de apoio](#7-referências-e-material-de-apoio)
8. [Gestão](#8-gestão)

## 1. Visão geral

[Visão geral do sistema](visao-geral): problema, propósito, funcionalidades, atores e escopo.

## 2. Modelagem funcional

### 2.1 Diagrama de casos de uso

| ID | Diagrama | Responsável | Tarefa |
| --- | --- | --- | --- |
| DCU | [Diagrama de casos de uso (v2, PlantUML)](modelos/casos-de-uso) | Gabriel | [#3](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/3) |

### 2.2 Especificações dos casos de uso

[Índice das especificações](casos-de-uso/indice)

| Caso de uso | Nome |
| --- | --- |
| [UC-004](casos-de-uso/UC-004) | Pesquisar locais e eventos por termo |
| [UC-005](casos-de-uso/UC-005) | Filtrar locais e eventos por categoria e público |
| [UC-006](casos-de-uso/UC-006) | Consultar perfil do local |
| [UC-009](casos-de-uso/UC-009) | Consultar calendário e programação de eventos |
| [UC-033](casos-de-uso/UC-033) | Compartilhar perfil de local ou evento |
| [UC-034](casos-de-uso/UC-034) | Cadastrar equipamento cultural |
| [UC-035](casos-de-uso/UC-035) | Editar equipamento cultural |
| [UC-038](casos-de-uso/UC-038) | Autenticar administrador |
| [UC-039](casos-de-uso/UC-039) | Cadastrar atração |
| [UC-040](casos-de-uso/UC-040) | Editar atração |
| [UC-041](casos-de-uso/UC-041) | Remover atração |
| [UC-043](casos-de-uso/UC-043) | Cadastrar estabelecimento gastronômico |
| [UC-044](casos-de-uso/UC-044) | Cadastrar oferta |
| [UC-045](casos-de-uso/UC-045) | Editar oferta |
| [UC-046](casos-de-uso/UC-046) | Remover oferta |
| [UC-069](casos-de-uso/UC-069) | Validar parâmetros de busca |
| [UC-070](casos-de-uso/UC-070) | Buscar por proximidade |
| [UC-071](casos-de-uso/UC-071) | Consultar procedência do dado e abrir canal externo |
| [UC-080](casos-de-uso/UC-080) | Sinalizar e acompanhar dado incorreto |
| [UC-090](casos-de-uso/UC-090) | Cadastrar evento (fora dos 14 priorizados) |

## 3. Modelagem estrutural

| ID | Diagrama | Responsável | Tarefa |
| --- | --- | --- | --- |
| CLS01 | [Diagrama de classes do domínio](modelos/classes) | Alan | [#10](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/10) |

[Decisões de modelagem do diagrama de classes](classes/diagrama-de-classes)

## 4. Modelagem comportamental

> **Revisão UML de 02/12:** achados de notação e de lógica, correções aplicadas e a matriz CRUD dos diagramas de sequência estão em [revisão UML e de consistência](diagramas/revisao-uml).

### 4.1 Máquinas de estados

| ID | Diagrama | Responsável | Revisor | Tarefa |
| --- | --- | --- | --- | --- |
| ST01 | [Atração](modelos/estados-atracao) | Alan | pendente | — |
| ST02 | [Oferta](modelos/estados-oferta) | Alan | Gabriel | [#17](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/17) |
| ST03 | [Equipamento Cultural](modelos/estados-equipamento-cultural) | Gabriel | Cícero | [#18](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/18) |
| ST04 | [Evento](modelos/estados-evento) | Alan | pendente | — |

### 4.2 Diagramas de atividades

| ID | Diagrama | Responsável | Revisor | Tarefa |
| --- | --- | --- | --- | --- |
| ACT01 | [UC-004 — Pesquisar locais e eventos por termo](modelos/atividade-uc-004) | Cícero | pendente | [#12](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/12) |
| ACT07 | [UC-005 — Filtrar locais e eventos por categoria e público](modelos/atividade-uc-005) | Cícero | pendente | — |
| ACT08 | [UC-006 — Consultar perfil do local](modelos/atividade-uc-006) | Cícero | pendente | — |
| ACT10 | [UC-069 — Validar parâmetros de busca](modelos/atividade-uc-069) | Cícero | pendente | — |
| ACT09 | [UC-033 — Compartilhar perfil de local ou evento](modelos/atividade-uc-033) | Cícero (ajuste: Alan) | Neto | — |
| ACT04 | [UC-034 — Cadastrar equipamento cultural](modelos/atividade-uc-034) | Gabriel | Cícero | [#15](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/15) |
| ACT03 | [UC-038 — Autenticar administrador](modelos/atividade-uc-038) | Neto | pendente | [#14](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/14) |
| ACT02 | [UC-039 — Cadastrar atração](modelos/atividade-uc-039) | Alan | Gabriel | [#13](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/13) |
| ACT05 | [UC-045 — Editar oferta](modelos/atividade-uc-045) | Neto | pendente | — |
| ACT06 | [UC-046 — Remover oferta](modelos/atividade-uc-046) | Neto | pendente | — |
| ACT11 | [UC-035 — Editar equipamento cultural](modelos/atividade-uc-035) | Gabriel | pendente | — |
| ACT12 | [UC-043 — Cadastrar estabelecimento gastronômico](modelos/atividade-uc-043) | Gabriel | pendente | — |
| ACT13 | [UC-090 — Cadastrar evento](modelos/atividade-uc-090) | Alan | pendente | — |
| ACT14 | [UC-040 — Editar atração](modelos/atividade-uc-040) | Alan | pendente | — |
| ACT15 | [UC-041 — Remover atração](modelos/atividade-uc-041) | Alan | pendente | — |
| ACT16 | [UC-044 — Cadastrar oferta](modelos/atividade-uc-044) | Neto | pendente | — |

### 4.3 Diagramas de sequência

Organizados por contexto CRUD: cada operação (Create, Read, Update, Delete) tem diagrama próprio, como pede a especificação.

| ID | Diagrama | Responsável | Revisor | Tarefa |
| --- | --- | --- | --- | --- |
| SEQ01 | [UC-004 — Pesquisar locais e eventos por termo · Busca](modelos/sequencia-uc-004) | Cícero | Neto | [#19](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/19) |
| SEQ02 | [UC-005 — Filtrar locais e eventos por categoria e público · Busca](modelos/sequencia-uc-005) | Cícero | Neto | [#25](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/25) |
| SEQ03 | [UC-038 — Autenticar administrador · Acesso](modelos/sequencia-uc-038) | Neto | Alan | [#20](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/20) |
| SEQ03-B | [UC-038 — Verificar sessão administrativa (fragmento) · Acesso](modelos/sequencia-verificar-sessao) | Neto | pendente | — |
| SEQ07 | [UC-034 — Cadastrar equipamento cultural · Equipamento · Create](modelos/sequencia-uc-034) | Gabriel | Cícero | [#22](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/22) |
| SEQ08 | [UC-006 — Consultar perfil do local · Equipamento · Read](modelos/sequencia-uc-006) | Gabriel | Cícero | [#28](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/28) |
| SEQ14 | [UC-035 — Editar equipamento cultural · Equipamento · Update](modelos/sequencia-uc-035) | Gabriel | pendente | — |
| SEQ15 | [UC-035 — Desativar equipamento cultural (A2) · Equipamento · Delete lógico](modelos/sequencia-desativar-equipamento) | Gabriel | pendente | — |
| SEQ05 | [UC-039 — Cadastrar atração · Atração · Create](modelos/sequencia-uc-039) | Alan | Gabriel | [#21](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/21) |
| SEQ09 | [UC-040/041 — Consultar atrações do equipamento · Atração · Read](modelos/sequencia-listar-atracoes) | Cícero | pendente | — |
| SEQ10 | [UC-040 — Editar atração · Atração · Update](modelos/sequencia-uc-040) | Alan | pendente | — |
| SEQ11 | [UC-041 — Remover atração · Atração · Delete lógico](modelos/sequencia-uc-041) | Alan | pendente | — |
| SEQ06 | [UC-044 — Cadastrar oferta · Oferta · Create](modelos/sequencia-uc-044) | Alan | Gabriel | [#27](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/27) |
| SEQ12 | [UC-045/046 — Consultar ofertas do estabelecimento · Oferta · Read](modelos/sequencia-listar-ofertas) | Cícero | pendente | — |
| SEQ04 | [UC-045 — Editar oferta · Oferta · Update](modelos/sequencia-uc-045) | Neto | Alan | [#26](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/26) |
| SEQ13 | [UC-046 — Remover oferta · Oferta · Delete lógico](modelos/sequencia-uc-046) | Neto | pendente | — |
| SEQ16 | [UC-043 — Cadastrar estabelecimento gastronômico · Estabelecimento · Create](modelos/sequencia-uc-043) | Gabriel | pendente | — |
| SEQ17 | [UC-090 — Cadastrar evento · Evento · Create](modelos/sequencia-uc-090) | Alan | pendente | — |

Visão em página única: [estados](diagramas/indice-estados), [atividades](diagramas/indice-diagramas) e [sequência](diagramas/indice-sequencia).

Os diagramas sem tarefa própria no quadro têm a autoria registrada pela wiki e pelo histórico de commits. "Revisor: pendente" indica revisão ainda não registrada.

## 5. Responsáveis por integrante

| Integrante | Diagramas |
| --- | --- |
| Alan | [CLS01](modelos/classes), [ST01](modelos/estados-atracao), [ST02](modelos/estados-oferta), [ST04](modelos/estados-evento), [ACT02](modelos/atividade-uc-039), [SEQ05](modelos/sequencia-uc-039), [SEQ06](modelos/sequencia-uc-044), [SEQ10](modelos/sequencia-uc-040), [SEQ11](modelos/sequencia-uc-041), [ACT13](modelos/atividade-uc-090), [ACT14](modelos/atividade-uc-040), [ACT15](modelos/atividade-uc-041), [SEQ17](modelos/sequencia-uc-090) |
| Cícero | [ACT01](modelos/atividade-uc-004), [ACT07](modelos/atividade-uc-005), [ACT08](modelos/atividade-uc-006), [ACT09](modelos/atividade-uc-033), [ACT10](modelos/atividade-uc-069), [SEQ01](modelos/sequencia-uc-004), [SEQ02](modelos/sequencia-uc-005), [SEQ09](modelos/sequencia-listar-atracoes), [SEQ12](modelos/sequencia-listar-ofertas) |
| Neto | [ACT03](modelos/atividade-uc-038), [ACT05](modelos/atividade-uc-045), [ACT06](modelos/atividade-uc-046), [SEQ03](modelos/sequencia-uc-038), [SEQ03-B](modelos/sequencia-verificar-sessao), [SEQ04](modelos/sequencia-uc-045), [SEQ13](modelos/sequencia-uc-046), [ACT16](modelos/atividade-uc-044) |
| Gabriel | [DCU](modelos/casos-de-uso), [ST03](modelos/estados-equipamento-cultural), [ACT04](modelos/atividade-uc-034), [SEQ07](modelos/sequencia-uc-034), [SEQ08](modelos/sequencia-uc-006), [SEQ14](modelos/sequencia-uc-035), [SEQ15](modelos/sequencia-desativar-equipamento), [ACT11](modelos/atividade-uc-035), [ACT12](modelos/atividade-uc-043), [SEQ16](modelos/sequencia-uc-043) |

## 6. Implementação

- [Repositório de código](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural)
- [Instruções de execução e tabela de rastreabilidade](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/blob/main/README.md)
- [Tags do repositório](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/tags)

## 7. Referências e material de apoio

- [Regras de negócio (IHC)](referencias-ihc/business-rules)
- [Regras de negócio priorizadas (IHC)](referencias-ihc/priorizated-br)
- [Requisitos funcionais priorizados (IHC)](referencias-ihc/priorizated-fr)
- [Material-base de atividades (IHC)](atividades/base-ihc)

Páginas marcadas com "Origem: wiki de IHC" vêm do trabalho de IHC (equipe 6) e são citadas como referência no TP1.

## 8. Gestão

Sprints = milestones, tarefas = issues, [quadro "Kanban TP1"](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/boards). Diagramas exigem call da equipe inteira (label `call em equipe`).

- [Atas e registros de condução do trabalho (PDF)](docs/ES_MS_TrabalhoPratico_Equipe2_Atas.pdf): ATA-001 (15/06) e ATA-002 (30/11), contribuições, decisões, pendências e declaração de uso de IA.
