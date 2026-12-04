# Código PlantUML · SEQ07 UC-034 Cadastrar equipamento cultural

Fonte: [`docs/diagramas/sequencia-uc-034.puml`](../../docs/diagramas/sequencia-uc-034.puml)

```text
@startuml
title SEQ07 · UC-034 Cadastrar equipamento cultural (CRUD Equipamento: Create) (v2)
caption Autor: Gabriel | Revisor: Cícero | Rota POST /api/v1/equipamentos · operações do CLS01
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
control ":API /equipamentos" as api
participant "adm:AdministradorPlataforma" as adm
participant "EquipamentoCultural" as EC
participant "RegistroAuditoria" as RA

ator -> ui : informar os dados do equipamento e confirmar
ui -> api : POST /equipamentos(token, dados)
activate api
ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm

api -> adm : assertCan("create:equipamento", null)
activate adm
adm --> api
deactivate adm

break adm não é AdministradorPlataforma (E1 · RN-023)
  api --> ui : 403 ForbiddenError
end

api -> EC : create(dados)
activate EC
EC -> EC : validateRequired(dados)

break nome, cidade ou categoria ausentes (E2)
  EC --> api : ValidationError(campos)
  api --> ui : 400 campos a corrigir
end

EC -> EC : validateUniqueNome(nome, cidade)
note right of EC
  Divergência pendente: RN-095 usa CNPJ quando informado;
  sem CNPJ, exige nome + endereço + categoria. O código
  atual verifica somente nome + cidade.
end note

break equipamento já cadastrado (A2 · RN-095)
  EC --> api : ConflictError
  api --> ui : 409 cadastro existente
  ui --> ator : sugerir edição
  ref over ator, ui : SEQ14 · UC-035 Editar equipamento cultural
end

create "equip:EquipamentoCultural" as equip
EC -> equip : «create»
EC -> equip : updateVisibility()
activate equip
equip -> equip : getMissingData()
alt getMissingData() vazio (RN-068)
  rnote over equip : {estado = PUBLICADO}
else senão (A1 · RN-068)
  rnote over equip : {estado = PENDENTE}
end
equip --> EC : estado
deactivate equip
EC --> api : equip
deactivate EC

api -> RA : create(adm.id, CRIACAO, "EquipamentoCultural", equip.id)
activate RA
RA --> api : registro
deactivate RA

api --> ui : 201 equip + pendências
deactivate api
ui --> ator : mostrar identificador, estado e pendências
@enduml
```
