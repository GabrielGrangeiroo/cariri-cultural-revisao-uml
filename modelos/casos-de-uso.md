# DCU · Diagrama de casos de uso

**Responsável:** Gabriel · **Revisor:** Cícero · **Tarefa no Kanban:** [#3](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/3)

**O que mostra:** os quatro atores, os 14 casos priorizados, o UC-090 (cadastrar evento), os auxiliares UC-069 e UC-071 como `«include»` e o UC-033 como `«extend»` do perfil e do calendário. Todo caso administrativo inclui o UC-038 (RN-023).

**Decisão de modelagem:** os três perfis administrativos especializam um ator abstrato `Administrador`, que se associa ao UC-038; reserva (UC-081 a UC-083) ficou fora do escopo (decisão de 11/11).

![DCU · Diagrama de casos de uso (v2)](../docs/diagramas/casos-de-uso.png)

- [Abrir a imagem](../docs/diagramas/casos-de-uso.png)
- [Arquivo editável PlantUML](../docs/diagramas/casos-de-uso.puml)
- [Página do diagrama e link do Miro (v1)](../casos-de-uso/diagrama-base-ihc)
- [Revisão UML de 02/12](../diagramas/revisao-uml)

A v1 (Miro, atualizada por Cícero em 01/12) continua em [`Diagramadecasosdeuso-Cariri Cultural-MDS.jpg`](../docs/diagramas/Diagramadecasosdeuso-Cariri%20Cultural-MDS.jpg). A v2 mantém os mesmos casos e relações e corrige a notação: uma linha por associação ator–caso (na v1 as linhas saíam de um tronco comum), ator abstrato com generalização, pontos de extensão declarados e texto legível.

[Voltar ao sumário](../home)
