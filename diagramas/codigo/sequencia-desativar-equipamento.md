# Código PlantUML · SEQ15 UC-035 Desativar equipamento cultural (A2)

Fonte: [`docs/diagramas/sequencia-desativar-equipamento.puml`](../../docs/diagramas/sequencia-desativar-equipamento.puml)

```text
@startuml
title SEQ15 · UC-035 A2 Desativar equipamento cultural (CRUD Equipamento: Delete lógico · evento "desativar" do ST03)
caption Responsável: Gabriel | Revisor: pendente | Rota POST /api/v1/locais/{id}/estado {acao: "desativar"} · rascunho gerado com IA em 02/12, a revisar
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 13
skinparam titleFontSize 18
skinparam sequenceMessageAlign center
skinparam responseMessageBelowArrow true
skinparam maxMessageSize 260
skinparam sequence {
  ParticipantBackgroundColor #F8FAFC
  ParticipantBorderColor #334155
  ActorBorderColor #334155
  ActorBackgroundColor #F8FAFC
  BoundaryBorderColor #334155
  ControlBorderColor #334155
  LifeLineBorderColor #64748B
  ArrowColor #334155
  GroupBorderColor #64748B
  GroupBackgroundColor #F1F5F9
  GroupHeaderFontStyle bold
  ReferenceBackgroundColor #EEF2FF
}
skinparam note {
  BackgroundColor #FFFBEB
  BorderColor #B45309
}
hide footbox
autonumber

actor "Administrador\nda plataforma" as ator
boundary ":FormEquipamento" as ui
control ":API /locais/{id}/estado" as api
participant "adm:AdministradorPlataforma" as adm
participant "AbcLocal" as AbcLocal
participant "equip:EquipamentoCultural" as equip
participant "Evento" as Evento
participant "ev:Evento" as ev
participant "a:Atracao" as a
participant "RegistroAuditoria" as RA

ator -> ui : pedir desativação do equipamento
ui --> ator : pedir confirmação
break administrador cancela
  ui --> ator : manter o equipamento como está
end
ator -> ui : confirmar
ui -> api : POST /locais/{id}/estado(token, acao = "desativar")
activate api
ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm

api -> AbcLocal : findOneById(id)
activate AbcLocal
AbcLocal --> api : equip
deactivate AbcLocal

break equip = null
  api --> ui : 404 "Local não encontrado"
end

api -> adm : assertCan("inactivate:local", null)
activate adm
adm --> api
deactivate adm

break adm não é AdministradorPlataforma (E1 · RN-023)
  api --> ui : 403 ForbiddenError
end

api -> equip : inactivate()
activate equip

break equip.estado = INATIVO (ST03 · evento recusado)
  equip --> api : ConflictError
  api --> ui : 409 "O local já está inativo"
end

rnote over equip : {estado = INATIVO}
equip -> equip : aoMudarEstado()
note right of equip : RN-071, RN-072: conteúdos\nvinculados saem do público

equip -> Evento : findAllByLocalId(equip.id)
activate Evento
Evento --> equip : eventos sediados
deactivate Evento
loop para cada ev em eventos sediados
  equip -> ev : updateVisibility()
  activate ev
  rnote over ev : {estado = PENDENTE}
  ev --> equip : estado
  deactivate ev
end

loop para cada a em equip.findAllAtracoes()
  equip -> a : updateVisibility()
  activate a
  rnote over a : {estado = PENDENTE}
  a --> equip : estado
  deactivate a
end

equip --> api : INATIVO
deactivate equip

api -> RA : create(adm.id, EDICAO, "EquipamentoCultural", id, {estado anterior})
activate RA
RA --> api : registro
deactivate RA

api --> ui : 200 equip (INATIVO)
deactivate api
ui --> ator : equipamento e atrações fora da exibição pública

note over ator, api
  Reativar: mesma rota com acao = "reativar" → reactivate() → PENDENTE,
  exigindo nova verificação dos dados mínimos (ST03).
end note
@enduml
```
