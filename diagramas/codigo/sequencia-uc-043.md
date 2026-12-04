# Código PlantUML · SEQ16 UC-043 Cadastrar estabelecimento gastronômico

Fonte: [`docs/diagramas/sequencia-uc-043.puml`](../../docs/diagramas/sequencia-uc-043.puml)

```text
@startuml
title SEQ16 · UC-043 Cadastrar estabelecimento gastronômico (CRUD Estabelecimento: Create)
caption Responsável: Gabriel | Revisor: pendente | Rota POST /api/v1/estabelecimentos · rascunho gerado com IA em 02/12, a revisar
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
boundary ":FormEstabelecimento" as ui
control ":API /estabelecimentos" as api
participant "adm:AdministradorPlataforma" as adm
participant "EstabelecimentoGastronomico" as EG
participant "RegistroAuditoria" as RA

ator -> ui : informar nome, cidade, endereço, categorias, CNPJ,\ncardápio, preços, horários, formato e contato; confirmar
ui -> api : POST /estabelecimentos(token, dados)
activate api
ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm

api -> adm : assertCan("create:estabelecimento", null)
activate adm
adm --> api
deactivate adm

break adm não é AdministradorPlataforma (E1 · RN-023)
  api --> ui : 403 ForbiddenError
end

api -> EG : create(dados)
activate EG
EG -> EG : validateRequired(dados)
break nome, cidade, categoria ausentes ou formato de atendimento inválido
  EG --> api : ValidationError(campos)
  api --> ui : 400 campos a corrigir
end

opt dados.cnpj informado
  EG -> EG : validateUniqueCnpj(cnpj)
  break CNPJ já cadastrado (A2 · RN-095)
    EG --> api : ConflictError
    api --> ui : 409 cadastro existente
    ui --> ator : abrir o cadastro existente para conferência
  end
end
note right of EG
  Divergência pendente: sem CNPJ, a RN-095 exige verificar
  nome + endereço + categoria; o código atual não faz essa etapa.
end note

create "est:EstabelecimentoGastronomico" as est
EG -> est : «create»
EG -> est : updateVisibility()
activate est
est -> est : getMissingData()
alt getMissingData() vazio (RN-068)
  rnote over est : {estado = PUBLICADO}
else senão (A1)
  rnote over est : {estado = PENDENTE}
end
est --> EG : estado
deactivate est
EG --> api : est
deactivate EG

api -> RA : create(adm.id, CRIACAO, "EstabelecimentoGastronomico", est.id)
activate RA
RA --> api : registro
deactivate RA

api --> ui : 201 est + pendências
deactivate api
ui --> ator : mostrar estado e campos necessários para publicar

note over ator, api
  A3 (sinalização comunitária, RN-038) depende do UC-080,
  que está fora da implementação (Won't have).
end note
@enduml
```
