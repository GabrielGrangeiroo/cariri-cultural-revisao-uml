# Código PlantUML · SEQ06 UC-044 Cadastrar oferta

Fonte: [`docs/diagramas/sequencia-uc-044.puml`](../../docs/diagramas/sequencia-uc-044.puml)

```text
@startuml
title SEQ06 · UC-044 Cadastrar oferta (CRUD Oferta: Create) (v2)
caption Autor: Alan | Revisor: Gabriel | Rota POST /api/v1/estabelecimentos/{id}/ofertas · operações do CLS01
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
control ":API /estabelecimentos/{id}/ofertas" as api
participant "adm:AdministradorEstabelecimento" as adm
participant "AbcLocal" as AbcLocal
participant "est:EstabelecimentoGastronomico" as est
participant "Oferta" as Oferta
participant "RegistroAuditoria" as RA

ator -> ui : preencher título, descrição, responsável e validade
alt administrador cancela antes de confirmar (A2)
  ui --> ator : descartar o formulário
else administrador confirma
  ui -> api : POST /estabelecimentos/{id}/ofertas(token, dados)
  activate api
  ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm

  api -> AbcLocal : findOneById(id)
  activate AbcLocal
  AbcLocal --> api : est
  deactivate AbcLocal

  break est não é EstabelecimentoGastronomico
    api --> ui : 404 "Estabelecimento não encontrado"
  end

  api -> adm : assertCan("create:oferta", est)
  activate adm
  adm -> adm : findAllEstabelecimentos()
  adm --> api
  deactivate adm

  break est não é administrado por adm (E1 · RN-066)
    api --> ui : 403 ForbiddenError
  end

  api -> Oferta : create(est.id, dados)
  activate Oferta
  Oferta -> Oferta : validateRequired(dados)

  break fimValidade anterior a inicioValidade ou campos inválidos (E2 · RN-069)
    Oferta --> api : ValidationError(campos)
    api --> ui : 400 campos a corrigir
  end

  create "oferta:Oferta" as oferta
  Oferta -> oferta : «create»
  Oferta -> oferta : updateVisibility()
  activate oferta
  oferta -> oferta : getMissingData()
  oferta -> est : isAtivo()
  est --> oferta : ativo: Boolean
  alt dados mínimos completos e ativo (RN-069, RN-071)
    rnote over oferta : {estado = PUBLICADO}
  else senão (A1 · RN-072)
    rnote over oferta : {estado = PENDENTE}
  end
  oferta --> Oferta : estado
  deactivate oferta
  Oferta --> api : oferta
  deactivate Oferta

  api -> RA : create(adm.id, CRIACAO, "Oferta", oferta.id)
  activate RA
  RA --> api : registro
  deactivate RA

  api --> ui : 201 oferta + pendências
  deactivate api
  ui --> ator : mostrar a oferta e o estado de publicação
end
@enduml
```
