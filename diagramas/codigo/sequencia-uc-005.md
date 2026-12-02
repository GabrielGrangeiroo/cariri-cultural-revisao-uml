# Código PlantUML · SEQ02 UC-005 Filtrar locais e eventos por categoria e público

Fonte: [`docs/diagramas/sequencia-uc-005.puml`](../../docs/diagramas/sequencia-uc-005.puml)

```text
@startuml
title SEQ02 · UC-005 Filtrar locais e eventos por categoria e público (v2, PlantUML)
caption Autor: Cícero | Revisor: Neto | Rota GET /api/v1/locais?categorias= · operações do CLS01 · v1 em SVG (Lucidchart) mantida no histórico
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
boundary ":Explorar" as ui
control ":API /locais" as api
participant "Categoria" as Categoria
participant "AbcLocal" as AbcLocal

loop primeira filtragem ou alteração/remoção de filtros (A1)
  ator -> ui : aplicar, alterar ou remover filtros de categoria e público
  ui -> api : GET /locais(categorias)
  activate api

  api -> Categoria : validateApproved(nomesCategorias)
  activate Categoria
  Categoria --> api : categorias
  deactivate Categoria
  api -> AbcLocal : validateSearchParams("", categorias)
  note right : passos do UC-069 («include»)

  alt categoria não aprovada ou mais de 5 filtros (UC-069 E1/E2)
    api --> ui : 400 ValidationError + valores aprovados
    ui --> ator : orientar a correção do filtro
  else parâmetros válidos
    api -> AbcLocal : findAllPublished()
    activate AbcLocal
    AbcLocal --> api : catalogo: AbcLocal [*]
    deactivate AbcLocal

    loop para cada c em categorias
      api -> AbcLocal : findAllByCategorias([c])
      activate AbcLocal
      AbcLocal --> api : locais de c
      deactivate AbcLocal
    end

    alt falha interna de filtragem (E1)
      api --> ui : 500 InternalServerError
      ui --> ator : informar e manter os resultados anteriores
    else algum filtro sem resultado (A2)
      api --> ui : 200 resultados + filtros_sem_resultado
      ui --> ator : exibir resultados dos filtros que deram certo e os não encontrados
    else todos os filtros com resultado
      api --> ui : 200 resultados + filtros aplicados
      ui --> ator : exibir resultados filtrados e filtros aplicados
    end
  end
  deactivate api
end
@enduml
```
