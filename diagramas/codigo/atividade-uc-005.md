# Código PlantUML · ACT07 UC-005 Filtrar locais e eventos por categoria e público

Fonte: [`docs/diagramas/atividade-uc-005.puml`](../../docs/diagramas/atividade-uc-005.puml)

```text
@startuml
title ACT07 · UC-005 Filtrar locais e eventos por categoria e público (v2, PlantUML)
caption Autor: Cícero | Revisor: pendente | v1 em Lucidchart (SVG) mantida no histórico
skinparam shadowing false
skinparam defaultFontName Arial
skinparam defaultFontSize 13
skinparam titleFontSize 18
skinparam ArrowColor #334155
skinparam activity {
  BackgroundColor #F8FAFC
  BorderColor #334155
  DiamondBackgroundColor #FFFFFF
  DiamondBorderColor #334155
  StartColor #0F172A
  EndColor #0F172A
}
skinparam swimlane {
  BorderColor #94A3B8
  TitleFontStyle bold
}
skinparam note {
  BackgroundColor #FFFBEB
  BorderColor #B45309
}

|Visitante|
start
repeat
  :Aplicar, alterar ou remover filtros
  de categoria e perfil de público;
  |Sistema Cariri Cultural|
  :Validar os valores dos filtros
  (UC-069 «include»);
  if () then ([valores inválidos])
    :Recusar e orientar a correção
    (UC-069 E1/E2); <<#FEE2E2>>
  else ([valores válidos])
    :Aplicar os filtros sobre o catálogo
    publicado (findAllByCategorias);
    if () then ([falha na filtragem])
      :E1 · Informar que não foi possível
      filtrar e manter o resultado anterior; <<#FEE2E2>>
    elseif () then ([algum filtro sem resultado])
      :A2 · Exibir resultados dos filtros que
      deram certo e indicar os não encontrados; <<#DBEAFE>>
    else ([todos os filtros com resultado])
      :Exibir resultados filtrados
      e os filtros aplicados;
    endif
  endif
  |Visitante|
repeat while () is ([alterar ou remover filtros (A1)])
->[encerrar a filtragem];
stop
@enduml
```
