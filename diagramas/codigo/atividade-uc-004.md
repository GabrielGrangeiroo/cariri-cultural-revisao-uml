# Código PlantUML · ACT01 UC-004 Pesquisar locais e eventos por termo

Fonte: [`docs/diagramas/atividade-uc-004.puml`](../../docs/diagramas/atividade-uc-004.puml)

```text
@startuml
title ACT01 · UC-004 Pesquisar locais e eventos por termo (v2, PlantUML)
caption Autor: Cícero | Revisor: Neto | v1 em Lucidchart (SVG) mantida no histórico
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
  :Informar termo de busca
  (ou critérios adicionais);
  |Sistema Cariri Cultural|
  :Validar parâmetros de busca
  (UC-069 «include»);
  if () then ([parâmetros inválidos])
    :Recusar e orientar a correção
    (UC-069 E1/E2); <<#FEE2E2>>
  else ([parâmetros válidos])
    :Pesquisar por nome, palavras-chave,
    categoria e cidade (findAllByTermo);
    if () then ([falha na consulta])
      :E1 · Informar a falha e a
      próxima ação possível; <<#FEE2E2>>
    elseif () then ([nenhum resultado])
      :A1 · Sugerir correções de termo
      e categorias próximas; <<#DBEAFE>>
    else ([há resultados])
      :Exibir resultados encontrados;
    endif
  endif
  |Visitante|
repeat while () is ([refinar ou corrigir a pesquisa (A2)])
->[selecionar resultado];
:Selecionar um resultado;
|Sistema Cariri Cultural|
:Abrir o perfil do local (UC-006);
stop
@enduml
```
