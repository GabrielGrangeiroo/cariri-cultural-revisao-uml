# Código PlantUML · ST03 Estados do Equipamento Cultural

Fonte: [`docs/diagramas/estados-equipamento-cultural.puml`](../../docs/diagramas/estados-equipamento-cultural.puml)

```text
@startuml
title ST03 · Máquina de estados do Equipamento Cultural (v2)
caption Autor: Gabriel | Revisor: Cícero | Estados de EnumEstadoPublicacao (CLS01) · eventos = operações de AbcLocal/EquipamentoCultural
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
PUBLICADO : entry / exibir na busca, no filtro e no perfil
state INATIVO
INATIVO : entry / aoMudarEstado() (RN-071, RN-072)
INATIVO : update(id, dados) / persistir alterações e manter INATIVO
INATIVO : publish() / recusar (ConflictError)
INATIVO : inactivate() / recusar (ConflictError)

[*] --> c : / create(dados) (UC-034)
c --> PUBLICADO : [dados mínimos completos]\n(RN-068)
c --> PENDENTE : [else] (A1 · RN-068)

PENDENTE --> PUBLICADO : update(id, dados) [dados mínimos completos]
PENDENTE --> PUBLICADO : publish() [dados mínimos completos]
PUBLICADO --> PENDENTE : update(id, dados)\n[deixa de atender RN-068] (A1 do UC-035)

PUBLICADO --> INATIVO : inactivate() (UC-035 A2)
PENDENTE --> INATIVO : inactivate() (UC-035 A2)
INATIVO --> PENDENTE : reactivate()\n/ exigir nova verificação dos dados mínimos

note right of INATIVO
  Ao entrar em INATIVO, aoMudarEstado() chama
  updateVisibility() nas atrações (ST01) e nos
  eventos sediados (ST04): nada vinculado a um
  equipamento inativo fica visível ao público.
end note
@enduml
```
