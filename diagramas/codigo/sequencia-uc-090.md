# Código PlantUML · SEQ17 UC-090 Cadastrar evento

Fonte: [`docs/diagramas/sequencia-uc-090.puml`](../../docs/diagramas/sequencia-uc-090.puml)

```text
@startuml
title SEQ17 · UC-090 Cadastrar evento (CRUD Evento: Create)
caption Responsável: Alan | Revisor: pendente | Rota POST /api/v1/eventos · rascunho gerado com IA em 02/12, a revisar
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

actor "Administrador\n(plataforma, equipamento\nou estabelecimento)" as ator
boundary ":FormEvento" as ui
control ":API /eventos" as api
participant "adm:AbcAdministrador" as adm
participant "AbcLocal" as AbcLocal
participant "Evento" as Evento
participant "RegistroAuditoria" as RA

ator -> ui : informar nome, cidade, categorias, início, fim\ne sede (ou endereço, sem sede)
alt administrador cancela antes de confirmar (A2)
  ui --> ator : descartar o formulário
else administrador confirma
  ui -> api : POST /eventos(token, dados)
  activate api
  ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm
  api -> Evento : expireFinished(agora)

  opt dados.localSedeId informado
    api -> AbcLocal : findOneById(localSedeId)
    activate AbcLocal
    AbcLocal --> api : sede
    deactivate AbcLocal
    break sede = null
      api --> ui : 404 "Local sede não encontrado"
    end
  end

  api -> adm : assertCan("create:evento", sede)
  activate adm
  adm -> adm : can("create:evento", sede)
  adm --> api
  deactivate adm
  note right of adm : polimorfismo: a plataforma pode\nsem sede; o adm. local só nas\nsedes que administra

  break sem permissão na sede, ou adm. local sem sede (E1 · RN-066)
    api --> ui : 403 ForbiddenError
  end

  api -> Evento : create(dados)
  activate Evento
  Evento -> Evento : validateRequired(dados)
  Evento -> Evento : validatePeriodo(inicio, fim, agora)
  break início/fim ausentes, fim ≤ início ou fim no passado (E2)
    Evento --> api : ValidationError(campos)
    api --> ui : 400 campos a corrigir
  end
  opt dados.localSedeId informado
    Evento -> Evento : validateSede(localSedeId)
    break sede inexistente ou sede é outro Evento (E3 · invariante do CLS01)
      Evento --> api : ValidationError("localSedeId")
      api --> ui : 400 escolher outra sede
    end
  end

  create "evento:Evento" as evento
  Evento -> evento : «create»
  Evento -> evento : updateVisibility()
  activate evento
  evento -> evento : getMissingData()
  activate evento
  evento -> evento : getSede()
  note right : getMissingData() inclui\n"sede publicada" quando a sede\nnão está PUBLICADO (RN-071)
  deactivate evento
  alt getMissingData() vazio

    rnote over evento : {estado = PUBLICADO}
  else senão (A1 · RN-068, RN-072)
    rnote over evento : {estado = PENDENTE}
  end
  evento --> Evento : estado
  deactivate evento
  Evento --> api : evento
  deactivate Evento

  api -> RA : create(adm.id, CRIACAO, "Evento", evento.id)
  activate RA
  RA --> api : registro
  deactivate RA

  api --> ui : 201 evento + pendências
  deactivate api
  ui --> ator : mostrar o evento e se ele entrou na agenda (UC-009)
end
@enduml
```
