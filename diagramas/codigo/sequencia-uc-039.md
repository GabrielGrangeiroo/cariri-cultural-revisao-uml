# Código PlantUML · SEQ05 UC-039 Cadastrar atração

Fonte: [`docs/diagramas/sequencia-uc-039.puml`](../../docs/diagramas/sequencia-uc-039.puml)

```text
@startuml
title SEQ05 · UC-039 Cadastrar atração (CRUD Atração: Create) (v2)
caption Autor: Alan | Revisor: Gabriel | Rota POST /api/v1/equipamentos/{id}/atracoes · operações do CLS01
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
boundary ":FormAtracao" as ui
control ":API /equipamentos/{id}/atracoes" as api
participant "adm:AdministradorEquipamento" as adm
participant "AbcLocal" as AbcLocal
participant "equip:EquipamentoCultural" as equip
participant "Atracao" as Atracao
participant "RegistroAuditoria" as RA

ator -> ui : preencher os dados da atração
alt administrador cancela antes de confirmar (A2)
  ui --> ator : descartar o formulário
else administrador confirma
  ui -> api : POST /equipamentos/{id}/atracoes(token, dados)
  activate api
  ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm

  api -> AbcLocal : findOneById(id)
  activate AbcLocal
  AbcLocal --> api : equip
  deactivate AbcLocal

  break equip não é EquipamentoCultural
    api --> ui : 404 "Equipamento cultural não encontrado"
  end

  api -> adm : assertCan("create:atracao", equip)
  activate adm
  adm -> adm : findAllEquipamentos()
  adm --> api
  deactivate adm

  break equip não é administrado por adm (E1 · RN-066)
    api --> ui : 403 ForbiddenError
  end

  api -> Atracao : create(equip.id, dados)
  activate Atracao
  Atracao -> Atracao : validateRequired(dados)

  break título/descrição ausentes ou valor negativo (E2)
    Atracao --> api : ValidationError(campos)
    api --> ui : 400 campos a corrigir
  end

  create "atracao:Atracao" as atracao
  Atracao -> atracao : «create»
  Atracao -> atracao : updateVisibility()
  activate atracao
  atracao -> atracao : getMissingData()
  atracao -> equip : isAtivo()
  equip --> atracao : ativo: Boolean
  alt dados mínimos completos e ativo (RN-068, RN-071)
    rnote over atracao : {estado = PUBLICADO}
  else senão (A1 · RN-072)
    rnote over atracao : {estado = PENDENTE}
  end
  atracao --> Atracao : estado
  deactivate atracao
  Atracao --> api : atracao
  deactivate Atracao

  api -> RA : create(adm.id, CRIACAO, "Atracao", atracao.id)
  activate RA
  RA --> api : registro
  deactivate RA

  api --> ui : 201 atracao + pendências
  deactivate api
  ui --> ator : mostrar a atração e o estado de publicação
end
@enduml
```
