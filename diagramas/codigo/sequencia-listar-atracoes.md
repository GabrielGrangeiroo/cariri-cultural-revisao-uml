# Código PlantUML · SEQ09 UC-040/041 Consultar atrações do equipamento

Fonte: [`docs/diagramas/sequencia-listar-atracoes.puml`](../../docs/diagramas/sequencia-listar-atracoes.puml)

```text
@startuml
title SEQ09 · Consultar atrações do equipamento (CRUD Atração: Read) · passo "listar atrações" do UC-040 e do UC-041
caption Responsável: Cícero | Revisor: pendente | Rota GET /api/v1/equipamentos/{id}/atracoes · rascunho gerado com IA em 02/12, a revisar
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
boundary ":Atracoes" as ui
control ":API /equipamentos/{id}/atracoes" as api
participant "adm:AdministradorEquipamento" as adm
participant "AbcLocal" as AbcLocal
participant "equip:EquipamentoCultural" as equip
participant "Atracao" as Atracao
participant "a:Atracao" as a

ator -> ui : abrir a gestão de atrações
ui -> api : GET /equipamentos/{id}/atracoes(token)
activate api
ref over ui, api : SEQ03-B · Verificar sessão administrativa → adm

api -> AbcLocal : findOneById(id)
activate AbcLocal
AbcLocal --> api : equip
deactivate AbcLocal

break equip não é EquipamentoCultural
  api --> ui : 404 "Equipamento cultural não encontrado"
end

api -> adm : assertCan("read:atracoes", equip)
activate adm
adm --> api
deactivate adm

break equip não é administrado por adm (RN-066)
  api --> ui : 403 ForbiddenError
end

api -> equip : findAllAtracoes()
activate equip
equip -> Atracao : findAllByEquipamentoId(equip.id)
activate Atracao
Atracao --> equip : atracoes: Atracao [*]
deactivate Atracao
equip --> api : atracoes
deactivate equip

loop para cada a em atracoes
  api -> a : getPendencias()
  activate a
  a --> api : pendencias: String [*]
  deactivate a
end

api --> ui : 200 atrações (todos os estados) + pendências
deactivate api
ui --> ator : listar atrações com estado e o que falta para publicar

note over ator, api
  A consulta **pública** das atrações (só PUBLICADO) está em
  SEQ08: perfil do equipamento → findAllByEquipamentoId(id, somentePublicadas).
end note
@enduml
```
