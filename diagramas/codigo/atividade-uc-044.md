# Código PlantUML · ACT16 UC-044 Cadastrar oferta

Fonte: [`docs/diagramas/atividade-uc-044.puml`](../../docs/diagramas/atividade-uc-044.puml)

```text
@startuml
title ACT16 · UC-044 Cadastrar oferta
caption Responsável: Neto | Revisor: pendente | rascunho gerado com IA em 02/12, a revisar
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

|Administrador de estabelecimento gastronômico|
start
:Solicitar o cadastro de uma oferta;
|Sistema Cariri Cultural|
:Autenticar administrador (UC-038 «include»);
:Verificar se administra o estabelecimento (RN-066);
if () then ([não administra])
  :E1 · Negar o cadastro; <<#FEE2E2>>
  stop
else ([administra])
endif
:Solicitar os dados da oferta;
repeat
  |Administrador de estabelecimento gastronômico|
  :Informar título, descrição, responsável
  e período de validade (RN-069);
  if () then ([cancela])
    :A2 · Encerrar sem salvar a oferta; <<#DBEAFE>>
    stop
  else ([confirma])
  endif
  |Sistema Cariri Cultural|
  :Validar os campos e o período;
  backward:E2 · Indicar o campo a corrigir;
repeat while () is ([fim anterior ao início ou campo inválido]) not ([válidos])
:Salvar a oferta;
if () then ([dados mínimos completos e estabelecimento ativo])
  :Definir PUBLICADO;
else ([senão])
  :A1 · Definir PENDENTE, fora da exibição,
  e informar o que falta (RN-069, RN-072); <<#DBEAFE>>
endif
:Registrar a operação na auditoria (RN-076);
|Administrador de estabelecimento gastronômico|
:Visualizar a oferta e o estado;
stop
@enduml
```
