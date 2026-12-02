# Código PlantUML · SEQ08 UC-006 Consultar perfil do local

Fonte: [`docs/diagramas/sequencia-uc-006.puml`](../../docs/diagramas/sequencia-uc-006.puml)

```text
@startuml
title SEQ08 · UC-006 Consultar perfil do local (CRUD Equipamento: Read público) (v2)
caption Autor: Gabriel | Revisor: Cícero | Rota GET /api/v1/locais/{id} · operações do CLS01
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

actor "Visitante" as ator
boundary ":Perfil" as ui
control ":API /locais/{id}" as api
participant "Evento" as Evento
participant "Oferta" as Oferta
participant "AbcLocal" as AbcLocal
participant "local:AbcLocal" as local
participant "h:HorarioFuncionamento" as h
participant "Atracao" as Atracao

ator -> ui : abrir o perfil a partir da busca ou do filtro
ui -> api : GET /locais/{id}
activate api
api -> Evento : expireFinished(agora)
note right of Evento : RN-084 (middleware\ncontroller.expireEventos)
api -> Oferta : expireOverdue(hoje)

api -> AbcLocal : findOnePublishedById(id)
activate AbcLocal
AbcLocal --> api : local
deactivate AbcLocal

break local = null: inexistente ou não publicado (E1 · RN-068)
  api --> ui : 404 "Perfil indisponível"
  ui --> ator : voltar à busca
end

api -> local : toPerfil(agora)
activate local
local -> local : getAlertaProcedencia(agora)
note right of local : E2 · RN-081: fonte ausente ou\nverificação antiga gera alerta,\nsem ocultar o dado

local -> local : isOpenAt(agora)
loop para cada h nos horários do dia; excepcional substitui o regular (A1 · RN-021)
  local -> h : covers(agora)
  activate h
  h --> local : cobre: Boolean
  deactivate h
end

local -> local : findAllEventosAgenda()

opt local é EquipamentoCultural
  local -> Atracao : findAllByEquipamentoId(id, somentePublicadas)
  activate Atracao
  Atracao --> local : atracoes: Atracao [*]
  deactivate Atracao
end
opt local é EstabelecimentoGastronomico
  local -> local : findAllOfertasVigentes(hoje)
end

local --> api : perfil
deactivate local
api --> ui : 200 perfil
deactivate api
ui --> ator : exibir dados, aberto/fechado, alerta de procedência, mídias e agenda

note over ator, ui
  E3: mídia indisponível não impede a exibição do restante (tratado no app).
  A2/A3: seguir para o calendário (UC-009) ou compartilhar (UC-033, «extend»).
  Nos dois opt, local já é a especialização concreta: toPerfil() é redefinido
  em EquipamentoCultural e EstabelecimentoGastronomico (polimorfismo).
end note
@enduml
```
