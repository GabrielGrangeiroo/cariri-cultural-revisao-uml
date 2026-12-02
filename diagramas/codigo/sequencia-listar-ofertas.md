# Código PlantUML · SEQ12 UC-045/046 Consultar ofertas do estabelecimento

Fonte: [`docs/diagramas/sequencia-listar-ofertas.puml`](../../docs/diagramas/sequencia-listar-ofertas.puml)

```text
@startuml
title SEQ12 · Consultar ofertas do estabelecimento (CRUD Oferta: Read) · passo "listar ofertas" do UC-045 e do UC-046
caption Responsável: Cícero | Revisor: pendente | Rota GET /api/v1/estabelecimentos/{id}/ofertas · rascunho gerado com IA em 02/12, a revisar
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
control ":API /estabelecimentos/{id}/ofertas" as api
participant "adm:AdministradorEstabelecimento" as adm
participant "AbcLocal" as AbcLocal
participant "est:EstabelecimentoGastronomico" as est
participant "Oferta" as Oferta
participant "o:Oferta" as o

ator -> ui : abrir a gestão de ofertas
ui -> api : GET /estabelecimentos/{id}/ofertas(token)
activate api
ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm

api -> AbcLocal : findOneById(id)
activate AbcLocal
AbcLocal --> api : est
deactivate AbcLocal

break est não é EstabelecimentoGastronomico
  api --> ui : 404 "Estabelecimento não encontrado"
end

api -> adm : assertCan("read:ofertas", est)
activate adm
adm --> api
deactivate adm

break est não é administrado por adm (RN-066)
  api --> ui : 403 ForbiddenError
end

api -> Oferta : expireOverdue(hoje)
activate Oferta
Oferta --> api : quantidadeArquivada: Integer
deactivate Oferta
note right : RN-073: vencidas passam a ARQUIVADO\nantes da listagem (ST02)

api -> Oferta : findAllByEstabelecimentoId(est.id)
activate Oferta
Oferta --> api : ofertas: Oferta [*]
deactivate Oferta

loop para cada o em ofertas com o.estado = PENDENTE
  api -> o : getPendencias()
  activate o
  o --> api : pendencias: String [*]
  deactivate o
end

api --> ui : 200 ofertas (todos os estados) + pendências
deactivate api
ui --> ator : listar ofertas com estado e o que falta para publicar

note over ator, api
  A consulta **pública** das ofertas (só PUBLICADO e vigentes)
  está em SEQ08: perfil do local → findAllOfertasVigentes(hoje).
end note
@enduml
```
