# Código PlantUML · SEQ14 UC-035 Editar equipamento cultural

Fonte: [`docs/diagramas/sequencia-uc-035.puml`](../../docs/diagramas/sequencia-uc-035.puml)

```text
@startuml
title SEQ14 · UC-035 Editar equipamento cultural (CRUD Equipamento: Update)
caption Responsável: Gabriel | Revisor: pendente | Rota PATCH /api/v1/equipamentos/{id} · rascunho gerado com IA em 02/12, a revisar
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
control ":API /equipamentos/{id}" as api
participant "adm:AdministradorPlataforma" as adm
participant "AbcLocal" as AbcLocal
participant "EquipamentoCultural" as EC
participant "equip:EquipamentoCultural" as equip
participant "RegistroAuditoria" as RA

ator -> ui : alterar dados do equipamento e confirmar
ui -> api : PATCH /equipamentos/{id}(token, dados)
activate api
ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm

api -> adm : assertCan("update:equipamento", null)
activate adm
adm --> api
deactivate adm

break adm não é AdministradorPlataforma (E1 · RN-023)
  api --> ui : 403 ForbiddenError
end

api -> AbcLocal : findOneById(id)
activate AbcLocal
AbcLocal --> api : equip
deactivate AbcLocal

break equip não é EquipamentoCultural
  api --> ui : 404 "Equipamento cultural não encontrado"
end

api -> equip : toAdmin()
equip --> api : conteudoAnterior

api -> EC : update(id, dados)
activate EC
EC -> EC : validateUniqueNome(nome, cidade, id)
break outro equipamento com o mesmo nome na cidade (RN-095)
  EC --> api : ConflictError
  api --> ui : 409 cadastro duplicado
end
EC -> EC : validateRequired(dados)
break nome, cidade ou categoria ausentes
  EC --> api : ValidationError(campos)
  api --> ui : 400 campos a corrigir
end

EC -> equip : updateVisibility()
activate equip
equip -> equip : getMissingData()
alt equip.estado = INATIVO
  rnote over equip : {estado = INATIVO}
  note right : a edição não reativa\n(ver SEQ15 / ST03)
else getMissingData() vazio
  rnote over equip : {estado = PUBLICADO}
else senão (A1 · RN-068)
  rnote over equip : {estado = PENDENTE}
  note right : retirado da exibição pública
end
equip --> EC : estado
deactivate equip
EC --> api : equip
deactivate EC

api -> RA : create(adm.id, EDICAO, "EquipamentoCultural", id, conteudoAnterior)
activate RA
RA --> api : registro
deactivate RA
note right : RN-075, RN-076

api --> ui : 200 equip + pendências
deactivate api
ui --> ator : mostrar dados atualizados e estado
@enduml
```
