# Código PlantUML · ACT10 UC-069 Validar parâmetros de busca

Fonte: [`docs/diagramas/atividade-uc-069.puml`](../../docs/diagramas/atividade-uc-069.puml)

```text
@startuml
title ACT10 · UC-069 Validar parâmetros de busca («include» de UC-004 e UC-005) (v2, PlantUML)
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

|Sistema Cariri Cultural|
start
:Receber os parâmetros do caso base
(UC-004 ou UC-005);
:Verificar a taxonomia das categorias
(Categoria.validateApproved);
if () then ([categoria não aprovada])
  :E1 · Rejeitar a busca e oferecer
  os valores aprovados; <<#FEE2E2>>
  :Devolver a rejeição ao caso base;
  stop
else ([categorias aprovadas])
endif
:Verificar formato, tamanho e cardinalidade
(AbcLocal.validateSearchParams);
if () then ([critério fora do padrão])
  :E2 · Recusar o processamento e
  orientar o formato esperado; <<#FEE2E2>>
  :Devolver a rejeição ao caso base;
  stop
else ([parâmetros válidos])
endif
:Liberar os parâmetros válidos
para a pesquisa no caso base;
stop

note right
  A correção e o reenvio feitos pelo visitante
  pertencem ao caso base (laço de UC-004/UC-005),
  que executa este caso de novo a cada envio.
end note
@enduml
```
