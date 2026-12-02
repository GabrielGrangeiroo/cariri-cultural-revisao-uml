# Código PlantUML · SEQ01 UC-004 Pesquisar locais e eventos por termo

Fonte: [`docs/diagramas/sequencia-uc-004.puml`](../../docs/diagramas/sequencia-uc-004.puml)

```text
@startuml
title SEQ01 · UC-004 Pesquisar locais e eventos por termo (v2, PlantUML)
caption Autor: Cícero | Revisor: Neto | Rota GET /api/v1/locais?termo= · operações do CLS01 · v1 em SVG (Lucidchart) mantida no histórico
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

loop primeira pesquisa ou refinamento dos resultados (A2)
  ator -> ui : informar termo (e critérios adicionais)
  ui -> api : GET /locais(termo, categorias)
  activate api

  api -> Categoria : validateApproved(nomesCategorias)
  activate Categoria
  Categoria --> api : categorias
  deactivate Categoria
  api -> AbcLocal : validateSearchParams(termo, categorias)
  note right : passos do UC-069 («include»):\ntaxonomia (E1) e formato,\ntamanho e cardinalidade (E2)

  alt parâmetro fora do padrão ou categoria não aprovada (UC-069 E1/E2)
    api --> ui : 400 ValidationError + orientação
    ui --> ator : indicar o parâmetro a corrigir
  else parâmetros válidos
    api -> AbcLocal : findAllByTermo(termo)
    activate AbcLocal
    AbcLocal --> api : resultados: AbcLocal [*]
    deactivate AbcLocal

    alt falha na consulta (E1)
      api --> ui : 500 InternalServerError
      ui --> ator : informar a falha e a próxima ação possível
    else resultados vazio (A1)
      api -> Categoria : findAllApproved()
      activate Categoria
      Categoria --> api : sugestões
      deactivate Categoria
      api --> ui : 200 {total = 0, sugestoes}
      ui --> ator : sugerir correções de termo e categorias próximas
    else resultados não vazio
      api --> ui : 200 resultados (toResumo)
      ui --> ator : exibir resultados encontrados
    end
  end
  deactivate api
end

opt visitante seleciona um resultado
  ator -> ui : selecionar resultado
  ref over ator, api : SEQ08 · UC-006 Consultar perfil do local
end
@enduml
```
