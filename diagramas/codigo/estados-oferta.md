# Código PlantUML · ST02 Estados da Oferta

Fonte: [`docs/diagramas/estados-oferta.puml`](../../docs/diagramas/estados-oferta.puml)

```text
@startuml
title ST02 · Máquina de estados da Oferta (v2)
caption Autor: Alan | Revisor: Gabriel | Estados de EnumEstadoPublicacao (CLS01) · eventos = operações de Oferta
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 13
skinparam titleFontSize 18
skinparam ArrowColor #334155
skinparam state {
  BackgroundColor #F8FAFC
  BorderColor #334155
  StartColor #0F172A
  EndColor #0F172A
  AttributeFontSize 12
}
skinparam note {
  BackgroundColor #FFFBEB
  BorderColor #B45309
}
hide empty description

state c <<choice>>
state PENDENTE
PENDENTE : entry / ocultar do público e informar pendências
state PUBLICADO
PUBLICADO : entry / exibir no perfil enquanto vigente
state INATIVO
INATIVO : entry / RegistroAuditoria.create(REMOCAO)
INATIVO : update(id, dados) / recusar (ConflictError)
INATIVO : inactivateById(id) / recusar (E2 do UC-046)
state ARQUIVADO
ARQUIVADO : update(id, dados) / recusar (ConflictError)
ARQUIVADO : inactivateById(id) / recusar (E2 do UC-046)

[*] --> c : / create(estabelecimentoId, dados)\n(UC-044)
c --> PUBLICADO : [dados mínimos completos e\nestabelecimento ativo]
c --> PENDENTE : [else] (A1 · RN-069, RN-072)

PENDENTE --> PUBLICADO : update(id, dados) [dados mínimos completos\ne estabelecimento ativo] (UC-045)
PENDENTE --> PUBLICADO : when(estabelecimento ativo)\n[dados mínimos completos] / updateVisibility()
PUBLICADO --> PENDENTE : update(id, dados) [deixa de atender RN-069]
PUBLICADO --> PENDENTE : when(estabelecimento não ativo)\n/ updateVisibility() (RN-071, RN-072)

PUBLICADO --> INATIVO : inactivateById(id) (UC-046)
PENDENTE --> INATIVO : inactivateById(id) (UC-046)

PUBLICADO --> ARQUIVADO : when(fimValidade < hoje)\n/ expireOverdue(hoje) (RN-073)
PENDENTE --> ARQUIVADO : when(fimValidade < hoje)\n/ expireOverdue(hoje) (RN-073)

note bottom of ARQUIVADO
  INATIVO e ARQUIVADO não têm transições de saída:
  os eventos aceitos nesses estados são transições
  internas que recusam a operação. Uma oferta vencida
  não volta pela edição; cadastra-se outra (DEC-007).
end note
@enduml
```
