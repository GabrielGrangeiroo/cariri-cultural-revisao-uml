# Diagramas de atividades

Todos em PlantUML (fonte editável). Os quatro diagramas originais do Lucidchart (UC-004, UC-005, UC-006 e UC-069) foram redesenhados em 02/12 para corrigir notação; as versões SVG antigas continuam em `docs/diagramas/` e no [Lucidchart](https://lucid.app/lucidchart/a0988134-e9a6-4a5f-bc28-76d14ac6e03a/edit?invitationId=inv_dbee2ad8-0e27-4ec3-8fe7-8f6db7d3ab2). Material-base: [atividades da wiki de IHC](../atividades/base-ihc).

## ACT01 · UC-004 Pesquisar locais e eventos por termo

**Responsável:** Cícero · **Revisor:** pendente · Tarefa: [#12](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/12) · [página do diagrama](../modelos/atividade-uc-004)

Laço de pesquisa e refinamento com validação (UC-069), sugestões (A1) e falha de consulta (E1).

**Decisão:** v2 em PlantUML: o refinamento volta pelo nó de junção do laço (antes, a ação tinha duas entradas sem merge e o ramo E1 não terminava).

![ACT01 · UC-004 Pesquisar locais e eventos por termo](../docs/diagramas/atividade-uc-004.png)

- [Código PlantUML](codigo/atividade-uc-004)

## ACT07 · UC-005 Filtrar locais e eventos por categoria e público

**Responsável:** Cícero · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/atividade-uc-005)

Laço de aplicar/alterar filtros (A1), resultado parcial (A2) e falha mantendo o resultado anterior (E1).

**Decisão:** v2: retiradas as barras pretas horizontais (em UML, barra é fork/join, não separador de etapas).

![ACT07 · UC-005 Filtrar locais e eventos por categoria e público](../docs/diagramas/atividade-uc-005.png)

- [Código PlantUML](codigo/atividade-uc-005)

## ACT08 · UC-006 Consultar perfil do local

**Responsável:** Cícero · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/atividade-uc-006)

Publicação (E1), procedência (UC-071, E2), horário regular ou excepcional (A1), mídias (E3), compartilhar (UC-033) e calendário (UC-009).

**Decisão:** Procedência é sinalizada sem ocultar o dado (RN-081): o visitante decide se confia.

![ACT08 · UC-006 Consultar perfil do local](../docs/diagramas/atividade-uc-006.png)

- [Código PlantUML](codigo/atividade-uc-006)

## ACT10 · UC-069 Validar parâmetros de busca

**Responsável:** Cícero · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/atividade-uc-069)

Taxonomia (E1) e formato/cardinalidade (E2), devolvendo a rejeição ao caso base.

**Decisão:** v2: o nó inicial não recebe fluxo (antes havia uma seta entrando nele) e a correção ficou no caso base.

![ACT10 · UC-069 Validar parâmetros de busca](../docs/diagramas/atividade-uc-069.png)

- [Código PlantUML](codigo/atividade-uc-069)

## ACT09 · UC-033 Compartilhar perfil de local ou evento

**Responsável:** Cícero (ajuste: Alan) · **Revisor:** Neto · Tarefa: sem tarefa própria · [página do diagrama](../modelos/atividade-uc-033)

Compartilhamento por aplicativo ou cópia do link (A1) e perfil indisponível para o destinatário (E1).

**Decisão:** Compartilhar não exige login: o visitante não tem conta (DEC-002).

![ACT09 · UC-033 Compartilhar perfil de local ou evento](../docs/diagramas/atividade-uc-033.png)

- [Código PlantUML](codigo/atividade-uc-033)

## ACT04 · UC-034 Cadastrar equipamento cultural

**Responsável:** Gabriel · **Revisor:** Cícero · Tarefa: [#15](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/15) · [página do diagrama](../modelos/atividade-uc-034)

Sessão (E1), duplicidade (A2, desvia para UC-035) e decisão PUBLICADO/PENDENTE (A1) com auditoria.

**Decisão:** Duplicidade desvia para a edição em vez de criar outro cadastro (RN-095).

![ACT04 · UC-034 Cadastrar equipamento cultural](../docs/diagramas/atividade-uc-034.png)

- [Código PlantUML](codigo/atividade-uc-034)

## ACT03 · UC-038 Autenticar administrador

**Responsável:** Neto · **Revisor:** pendente · Tarefa: [#14](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/14) · [página do diagrama](../modelos/atividade-uc-038)

Credenciais inválidas (E1), conta inativa (E2) e conta sem vínculo com permissões limitadas (A1).

**Decisão:** Os três perfis administrativos usam o mesmo fluxo de autenticação; só as permissões mudam (polimorfismo de can()).

![ACT03 · UC-038 Autenticar administrador](../docs/diagramas/atividade-uc-038.png)

- [Código PlantUML](codigo/atividade-uc-038)

## ACT02 · UC-039 Cadastrar atração

**Responsável:** Alan · **Revisor:** Gabriel · Tarefa: [#13](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/13) · [página do diagrama](../modelos/atividade-uc-039)

Vínculo (E1), laço de correção de dados (E2), cancelamento (A2) e PUBLICADO ou PENDENTE (A1), sempre com auditoria.

**Decisão:** Pendência de dados mínimos não impede salvar: o cadastro fica PENDENTE (DEC-005).

![ACT02 · UC-039 Cadastrar atração](../docs/diagramas/atividade-uc-039.png)

- [Código PlantUML](codigo/atividade-uc-039)

## ACT05 · UC-045 Editar oferta

**Responsável:** Neto · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/atividade-uc-045)

Escopo (E1), cancelamento (A2), dados inválidos (E2), estabelecimento inativo (A1) e falha ao salvar (E3).

**Decisão:** Conteúdo anterior preservado na auditoria a cada edição (RN-075).

![ACT05 · UC-045 Editar oferta](../docs/diagramas/atividade-uc-045.png)

- [Código PlantUML](codigo/atividade-uc-045)

## ACT06 · UC-046 Remover oferta

**Responsável:** Neto · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/atividade-uc-046)

Oferta inexistente ou inativa (E2), escopo (E1), cancelamento (A1) e falha ao inativar (E3).

**Decisão:** A expiração automática (RN-073) não inicia este caso de uso (DEC-007).

![ACT06 · UC-046 Remover oferta](../docs/diagramas/atividade-uc-046.png)

- [Código PlantUML](codigo/atividade-uc-046)
