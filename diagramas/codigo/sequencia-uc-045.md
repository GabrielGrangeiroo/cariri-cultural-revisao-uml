# Código PlantUML · SEQ04 UC-045 Editar oferta

Fonte: [`docs/diagramas/sequencia-uc-045.puml`](../../docs/diagramas/sequencia-uc-045.puml)

```text
@startuml
title SEQ04 · UC-045 Editar oferta (CRUD Oferta: Update) (v2)
caption Autor: Neto | Revisor: Alan | Rota PATCH /api/v1/ofertas/{id} · operações do CLS01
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
boundary ":FormOferta" as ui
control ":API /ofertas/{id}" as api
participant "adm:AdministradorEstabelecimento" as adm
participant "Oferta" as Oferta
participant "oferta:Oferta" as oferta
participant "est:EstabelecimentoGastronomico" as est
participant "RegistroAuditoria" as RA

ator -> ui : alterar dados da oferta e confirmar
ui -> api : PATCH /ofertas/{id}(token, dados)
activate api
ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm

api -> Oferta : expireOverdue(hoje)
note right : RN-073 antes de decidir a transição
api -> Oferta : findOneById(id)
activate Oferta
Oferta --> api : oferta
deactivate Oferta

break oferta = null (E2)
  api --> ui : 404 "Oferta não encontrada"
end

api -> adm : assertCan("update:oferta", oferta)
activate adm
adm -> adm : can("update:oferta", oferta)
adm --> api
deactivate adm

break oferta fora dos estabelecimentos administrados (E1 · RN-066)
  api --> ui : 403 ForbiddenError
end

api -> oferta : toJSON()
oferta --> api : conteudoAnterior

api -> Oferta : update(id, dados)
activate Oferta
Oferta -> oferta : assertEditavel()

break oferta.estado = ARQUIVADO ou INATIVO (ST02 · evento recusado)
  Oferta --> api : ConflictError
  api --> ui : 409 "não volta a ser publicada pela edição"
end

Oferta -> Oferta : validateRequired(dados)

break dados inválidos ou fim antes do início (E2 · RN-069)
  Oferta --> api : ValidationError(campos)
  api --> ui : 400 campos a corrigir
end

Oferta -> oferta : updateVisibility()
activate oferta
oferta -> oferta : getMissingData()
oferta -> est : isAtivo()
est --> oferta : ativo: Boolean

alt fimValidade < hoje (RN-073)
  rnote over oferta : {estado = ARQUIVADO}
else dados mínimos completos e ativo
  rnote over oferta : {estado = PUBLICADO}
else senão (A1 · RN-071, RN-072)
  rnote over oferta : {estado = PENDENTE}
end
oferta --> Oferta : estado
deactivate oferta
Oferta --> api : oferta
deactivate Oferta

api -> RA : create(adm.id, EDICAO, "Oferta", id, conteudoAnterior)
activate RA
RA --> api : registro
deactivate RA

api --> ui : 200 oferta + pendências
deactivate api
ui --> ator : mostrar estado resultante

note over api, RA
  E3 (falha ao salvar): exceção não prevista vira 500 no
  controller.onErrorHandler e os dados anteriores são preservados.
end note
@enduml
```
