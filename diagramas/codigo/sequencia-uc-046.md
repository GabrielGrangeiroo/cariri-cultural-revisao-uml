# Código PlantUML · SEQ13 UC-046 Remover oferta

Fonte: [`docs/diagramas/sequencia-uc-046.puml`](../../docs/diagramas/sequencia-uc-046.puml)

```text
@startuml
title SEQ13 · UC-046 Remover oferta (CRUD Oferta: Delete lógico)
caption Responsável: Neto | Revisor: pendente | Rota DELETE /api/v1/ofertas/{id} · rascunho gerado com IA em 02/12, a revisar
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

actor "Administrador de\nestabelecimento gastronômico" as ator
boundary ":Ofertas" as ui
control ":API /ofertas/{id}" as api
participant "adm:AdministradorEstabelecimento" as adm
participant "Oferta" as Oferta
participant "oferta:Oferta" as oferta
participant "RegistroAuditoria" as RA

ref over ator, api : SEQ12 · Consultar ofertas do estabelecimento (lista)

ator -> ui : selecionar oferta e pedir remoção
ui --> ator : pedir confirmação

break administrador cancela (A1)
  ui --> ator : manter a oferta sem alterações
end

ator -> ui : confirmar remoção
ui -> api : DELETE /ofertas/{id}(token)
activate api
ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm

api -> Oferta : expireOverdue(hoje)
api -> Oferta : findOneById(id)
activate Oferta
Oferta --> api : oferta
deactivate Oferta

break oferta = null (E2)
  api --> ui : 404 "Oferta não encontrada"
end

api -> adm : assertCan("delete:oferta", oferta)
activate adm
adm --> api
deactivate adm

break oferta fora do escopo (E1 · RN-066)
  api --> ui : 403 ForbiddenError
end

api -> oferta : toJSON()
oferta --> api : conteudoAnterior

api -> Oferta : inactivateById(id)
activate Oferta

break oferta.estado = INATIVO ou ARQUIVADO (E2 · ST02)
  Oferta --> api : ConflictError
  api --> ui : 409 "não pode ser removida de novo"
end

rnote over oferta : {estado = INATIVO}
Oferta --> api : oferta
deactivate Oferta

api -> RA : create(adm.id, REMOCAO, "Oferta", id, conteudoAnterior)
activate RA
RA --> api : registro
deactivate RA
note right : RN-075: remoção lógica,\nhistórico preservado

api --> ui : 200 oferta (INATIVO)
deactivate api
ui --> ator : confirmar remoção e retirar da exibição pública
@enduml
```
