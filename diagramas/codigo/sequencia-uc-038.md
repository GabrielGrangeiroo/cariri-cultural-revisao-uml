# Código PlantUML · SEQ03 UC-038 Autenticar administrador

Fonte: [`docs/diagramas/sequencia-uc-038.puml`](../../docs/diagramas/sequencia-uc-038.puml)

```text
@startuml
title SEQ03 · UC-038 Autenticar administrador (v2)
caption Autor: Neto | Revisor: Alan | Rota POST /api/v1/sessoes · operações do CLS01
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

actor "Administrador" as ator
boundary ":Login" as ui
control ":API /sessoes" as api
participant "AbcAdministrador" as Adm
participant "adm:AbcAdministrador" as adm
participant "Sessao" as Sessao

ator -> ui : informar e-mail e senha
ui -> api : POST /sessoes(email, senha)
activate api

break e-mail ou senha não informados
  api --> ui : 400 ValidationError
end

api -> Adm : getAuthenticated(email, senha)
activate Adm
Adm -> Adm : findOneByEmail(email)
Adm -> Adm : comparePassword(senha, senhaHash)
Adm --> api : adm
deactivate Adm

break conta inexistente ou senha não confere (E1)
  api --> ui : 401 "E-mail ou senha não conferem"
  ui --> ator : permitir nova tentativa
end

break adm.ativo = false (E2)
  api --> ui : 403 "Acesso negado: conta inativa"
  ui --> ator : orientar a procurar o adm. da plataforma
end

api -> Sessao : create(adm.id)
activate Sessao
create "sessao:Sessao" as sessao
Sessao -> sessao : «create»
Sessao --> api : sessao
deactivate Sessao

api -> adm : possuiVinculo()
activate adm
adm --> api : vinculado: Boolean
deactivate adm

alt vinculado = false (A1 · RN-067)
  api --> ui : 201 sessao(token, expiraEm) + aviso de acesso limitado
  ui --> ator : abrir painel sem ações de gestão
else vinculado = true
  api --> ui : 201 sessao(token, expiraEm)
  ui --> ator : abrir painel do perfil
end
deactivate api
@enduml
```
