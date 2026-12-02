# Código PlantUML · ACT08 UC-006 Consultar perfil do local

Fonte: [`docs/diagramas/atividade-uc-006.puml`](../../docs/diagramas/atividade-uc-006.puml)

```text
@startuml
title ACT08 · UC-006 Consultar perfil do local (v2, PlantUML)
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
:Abrir a página do local pelo
catálogo, pela busca ou pelo filtro;
|Sistema Cariri Cultural|
:Verificar as condições de publicação (RN-068);
if () then ([dados mínimos não atendidos])
  :E1 · Não exibir o perfil
  (perfil indisponível); <<#FEE2E2>>
  stop
else ([local publicado])
endif
:Identificar fonte e data da última verificação
(UC-071 «include» · RN-081);
if () then ([dado desatualizado ou sem fonte])
  :E2 · Sinalizar a limitação
  sem ocultar a informação; <<#FEE2E2>>
else ([procedência verificada])
endif
:Consultar os horários de funcionamento;
if () then ([feriado ou horário especial])
  :A1 · Calcular aberto/fechado pela
  programação excepcional; <<#DBEAFE>>
else ([dia regular])
  :Calcular aberto/fechado
  pelo horário regular;
endif
:Carregar fotos e mídias reais do local;
if () then ([alguma mídia indisponível])
  :E3 · Manter disponíveis as demais
  mídias e o conteúdo textual; <<#FEE2E2>>
else ([todas carregadas])
endif
:Apresentar o perfil consolidado
(atrações, ofertas vigentes e agenda);
|Visitante|
repeat
  :Navegar pelo perfil do local;
  if () then ([compartilhar])
    |Sistema Cariri Cultural|
    :A3 · Executar UC-033
    («extend»: compartilhar perfil); <<#DBEAFE>>
    |Visitante|
  else ([continuar navegando])
  endif
repeat while () is ([permanecer no perfil])
->[sair do perfil];
if () then ([ver agenda/contato])
  |Sistema Cariri Cultural|
  :A2 · Seguir para UC-009
  (calendário de eventos); <<#DBEAFE>>
else ([encerrar])
endif
stop
@enduml
```
