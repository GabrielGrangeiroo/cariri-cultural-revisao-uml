# Código PlantUML · ST01 Estados da Atração

Fonte: [`docs/diagramas/estados-atracao.puml`](../../docs/diagramas/estados-atracao.puml)

```text
@startuml
title ST01 · Máquina de estados da Atração
caption Responsável: Alan | Revisor: pendente | Estados de EnumEstadoPublicacao (CLS01) · rascunho gerado com IA em 02/12, a revisar
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 13
skinparam titleFontSize 18
skinparam ArrowColor #334155
skinparam state {
  BackgroundColor #F8FAFC
  BorderColor #334155
  StartColor #0F172A
  EndColor #0F172A
  AttributeFontSize 12
}
skinparam note {
  BackgroundColor #FFFBEB
  BorderColor #B45309
}
hide empty description

state c <<choice>>
state PENDENTE
PENDENTE : entry / ocultar do público e informar pendências
state PUBLICADO
PUBLICADO : entry / exibir no perfil do equipamento
state INATIVO
INATIVO : entry / RegistroAuditoria.create(REMOCAO)
INATIVO : update(id, dados) / recusar (ConflictError)
INATIVO : inactivateById(id) / recusar (E2 do UC-041)

[*] --> c : / create(equipamentoId, dados)\n(UC-039)
c --> PUBLICADO : [dados mínimos completos e\nequipamento ativo]
c --> PENDENTE : [else] (A1 · RN-068, RN-072)

PENDENTE --> PUBLICADO : update(id, dados) [dados mínimos completos\ne equipamento ativo] (UC-040)
PENDENTE --> PUBLICADO : when(equipamento ativo)\n[dados mínimos completos] / updateVisibility()
PUBLICADO --> PENDENTE : update(id, dados) [deixa de atender RN-068]
PUBLICADO --> PENDENTE : when(equipamento não ativo)\n/ updateVisibility() (RN-071, RN-072)

PUBLICADO --> INATIVO : inactivateById(id) (UC-041)
PENDENTE --> INATIVO : inactivateById(id) (UC-041)

note right of PUBLICADO
  "Equipamento ativo" = equipamento em PUBLICADO
  (AbcLocal.isAtivo()). Ao desativar o equipamento
  (SEQ15), EquipamentoCultural.aoMudarEstado()
  dispara updateVisibility() em cada atração.
end note

note bottom of INATIVO
  A atração não tem período de validade,
  por isso não usa ARQUIVADO (UC-041 revisado).
end note
@enduml
```
