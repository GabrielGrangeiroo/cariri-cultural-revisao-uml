# Código PlantUML · ST04 Estados do Evento

Fonte: [`docs/diagramas/estados-evento.puml`](../../docs/diagramas/estados-evento.puml)

```text
@startuml
title ST04 · Máquina de estados do Evento (v2)
caption Autor: Alan | Revisor: pendente | Estados de EnumEstadoPublicacao (CLS01) · eventos = operações de Evento/AbcLocal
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
PENDENTE : entry / fora da agenda pública; informar pendências
state PUBLICADO
PUBLICADO : entry / exibir na agenda da sede (UC-009) e na busca
state INATIVO
INATIVO : entry / evento cancelado; histórico preservado (RN-075)
INATIVO : publish() / recusar (ConflictError: reativar antes)
state ARQUIVADO
ARQUIVADO : entry / retirar da agenda (RN-084)
ARQUIVADO : publish() / recusar (ConflictError)

[*] --> c : / create(dados) (UC-090)
c --> PUBLICADO : [dados mínimos completos e\nsede publicada ou sem sede]
c --> PENDENTE : [else] (A1 do UC-090)

PENDENTE --> PUBLICADO : publish() [dados mínimos completos\ne sede publicada]
PENDENTE --> PUBLICADO : when(sede publicada)\n[dados mínimos completos] / updateVisibility()
PUBLICADO --> PENDENTE : when(sede não publicada)\n/ updateVisibility() (RN-071, RN-072)

PUBLICADO --> INATIVO : inactivate() (cancelar)
PENDENTE --> INATIVO : inactivate() (cancelar)
INATIVO --> PENDENTE : reactivate()

PUBLICADO --> ARQUIVADO : when(fim < agora)\n/ expireFinished(agora) (RN-084)
PENDENTE --> ARQUIVADO : when(fim < agora)\n/ expireFinished(agora) (RN-084)

note bottom of ARQUIVADO
  O evento de mudança when(fim < agora) é avaliado
  antes de cada leitura do catálogo (middleware
  controller.expireEventos): nenhum evento encerrado
  chega ao visitante.
end note
@enduml
```
