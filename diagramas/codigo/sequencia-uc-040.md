# Código PlantUML · SEQ10 UC-040 Editar atração

Fonte: [`docs/diagramas/sequencia-uc-040.puml`](../../docs/diagramas/sequencia-uc-040.puml)

```text
@startuml
title SEQ10 · UC-040 Editar atração (CRUD Atração: Update)
caption Responsável: Alan | Revisor: pendente | Rota PATCH /api/v1/atracoes/{id} · rascunho gerado com IA em 02/12, a revisar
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
control ":API /atracoes/{id}" as api
participant "adm:AdministradorEquipamento" as adm
participant "Atracao" as Atracao
participant "atracao:Atracao" as atracao
participant "equip:EquipamentoCultural" as equip
participant "RegistroAuditoria" as RA

ref over ator, api : SEQ09 · Consultar atrações do equipamento (lista)

ator -> ui : selecionar atração, alterar dados
break administrador cancela a edição
  ui --> ator : manter a atração sem alterações
end
ator -> ui : confirmar
ui -> api : PATCH /atracoes/{id}(token, dados)
activate api
ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm

api -> Atracao : findOneById(id)
activate Atracao
Atracao --> api : atracao
deactivate Atracao

break atracao = null
  api --> ui : 404 "Atração não encontrada"
end

api -> adm : assertCan("update:atracao", atracao)
activate adm
adm --> api
deactivate adm

break atracao.equipamentoId fora dos equipamentos de adm (E1 · RN-066)
  api --> ui : 403 ForbiddenError
end

api -> atracao : toJSON()
atracao --> api : conteudoAnterior

api -> Atracao : update(id, dados)
activate Atracao

break atracao.estado = INATIVO (ST01 · evento recusado)
  Atracao --> api : ConflictError
  api --> ui : 409 "atração removida não pode ser editada"
end

Atracao -> Atracao : validateRequired(dados)

break dados inválidos (E2)
  Atracao --> api : ValidationError(campos)
  api --> ui : 400 campos a corrigir
end

Atracao -> atracao : updateVisibility()
activate atracao
atracao -> atracao : getMissingData()
atracao -> equip : isAtivo()
equip --> atracao : ativo: Boolean
alt dados mínimos completos e ativo
  rnote over atracao : {estado = PUBLICADO}
else senão (A1 · RN-068, RN-072)
  rnote over atracao : {estado = PENDENTE}
end
atracao --> Atracao : estado
deactivate atracao
Atracao --> api : atracao
deactivate Atracao

api -> RA : create(adm.id, EDICAO, "Atracao", id, conteudoAnterior)
activate RA
RA --> api : registro
deactivate RA

api --> ui : 200 atracao + pendências
deactivate api
ui --> ator : mostrar o estado resultante
@enduml
```
