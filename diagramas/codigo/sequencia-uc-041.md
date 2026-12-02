# Código PlantUML · SEQ11 UC-041 Remover atração

Fonte: [`docs/diagramas/sequencia-uc-041.puml`](../../docs/diagramas/sequencia-uc-041.puml)

```text
@startuml
title SEQ11 · UC-041 Remover atração (CRUD Atração: Delete lógico)
caption Responsável: Alan | Revisor: pendente | Rota DELETE /api/v1/atracoes/{id} · rascunho gerado com IA em 02/12, a revisar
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

actor "Administrador de\nequipamento cultural" as ator
boundary ":Atracoes" as ui
control ":API /atracoes/{id}" as api
participant "adm:AdministradorEquipamento" as adm
participant "Atracao" as Atracao
participant "atracao:Atracao" as atracao
participant "RegistroAuditoria" as RA

ref over ator, api : SEQ09 · Consultar atrações do equipamento (lista)

ator -> ui : selecionar atração e pedir remoção
ui --> ator : pedir confirmação

break administrador cancela (A2)
  ui --> ator : manter a atração sem alterações
end

ator -> ui : confirmar remoção
ui -> api : DELETE /atracoes/{id}(token)
activate api
ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm

api -> Atracao : findOneById(id)
activate Atracao
Atracao --> api : atracao
deactivate Atracao

break atracao = null (E2)
  api --> ui : 404 "Atração não encontrada"
end

api -> adm : assertCan("delete:atracao", atracao)
activate adm
adm --> api
deactivate adm

break atracao.equipamentoId fora dos equipamentos de adm (E1 · RN-066)
  api --> ui : 403 ForbiddenError
end

api -> atracao : toJSON()
atracao --> api : conteudoAnterior

api -> Atracao : inactivateById(id)
activate Atracao

break atracao.estado = INATIVO (E2 · ST01)
  Atracao --> api : ConflictError
  api --> ui : 409 "A atração já está inativa"
end

rnote over atracao : {estado = INATIVO}
Atracao --> api : atracao
deactivate Atracao

api -> RA : create(adm.id, REMOCAO, "Atracao", id, conteudoAnterior)
activate RA
RA --> api : registro
deactivate RA
note right : RN-074, RN-075: remoção lógica,\nhistórico preservado

api --> ui : 200 atracao (INATIVO)
deactivate api
ui --> ator : confirmar remoção e retirar da exibição pública
@enduml
```
