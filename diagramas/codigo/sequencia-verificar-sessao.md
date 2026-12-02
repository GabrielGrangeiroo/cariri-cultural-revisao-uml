# Código PlantUML · SEQ03-B UC-038 Verificar sessão administrativa (fragmento)

Fonte: [`docs/diagramas/sequencia-verificar-sessao.puml`](../../docs/diagramas/sequencia-verificar-sessao.puml)

```text
@startuml
title SEQ03-B · sd Verificar sessão administrativa (fragmento reutilizado por todo caso administrativo · RN-023)
caption Autor: Neto | Revisor: pendente | Código: controller.injectAnonymousOrAdministrador + requireAdministrador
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

boundary ":App" as ui
control ":API (middleware)" as api
participant "Sessao" as Sessao
participant "AbcAdministrador" as Adm

ui -> api : requisição administrativa(token)
activate api
api -> Sessao : findOneValidByToken(token)
activate Sessao
Sessao --> api : sessao
deactivate Sessao

break token ausente, inexistente ou expirado (E1 · RN-023)
  api --> ui : 401 UnauthorizedError
  ref over ui : SEQ03 · UC-038 Autenticar administrador
end

api -> Adm : findOneById(sessao.administradorId)
activate Adm
Adm --> api : adm
deactivate Adm

break adm.ativo = false (E2 do UC-038)
  api --> ui : 401 UnauthorizedError("conta inativa")
end

note over api
  Saída do fragmento: **adm** (instância de uma das
  três especializações de AbcAdministrador),
  usada pela rota que incluiu este fragmento.
end note
@enduml
```
