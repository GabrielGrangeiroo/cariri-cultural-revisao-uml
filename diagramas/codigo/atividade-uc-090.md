# Código PlantUML · ACT13 UC-090 Cadastrar evento

Fonte: [`docs/diagramas/atividade-uc-090.puml`](../../docs/diagramas/atividade-uc-090.puml)

```text
@startuml
title ACT13 · UC-090 Cadastrar evento
caption Responsável: Alan | Revisor: pendente | rascunho gerado com IA em 02/12, a revisar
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

|Administrador|
start
:Solicitar o cadastro de um evento
(a partir de um local administrado
ou, na plataforma, sem sede);
|Sistema Cariri Cultural|
:Autenticar administrador (UC-038 «include»);
:Verificar permissão na sede escolhida (RN-066);
if () then ([sem permissão na sede ou adm. local sem sede])
  :E1 · Negar o cadastro; <<#FEE2E2>>
  stop
else ([permitido])
endif
repeat
  |Administrador|
  :Informar nome, cidade, categorias, início, fim,
  descrição, programação e, sem sede, o endereço;
  if () then ([cancela])
    :A2 · Encerrar sem salvar; <<#DBEAFE>>
    stop
  else ([confirma])
  endif
  |Sistema Cariri Cultural|
  :Validar período (E2) e sede (E3);
  backward:E2/E3 · Indicar o campo a corrigir;
repeat while () is ([período inválido ou sede é outro evento]) not ([válidos])
:Registrar o evento;
if () then ([dados mínimos completos e sede publicada ou sem sede])
  :Definir PUBLICADO e incluir
  na agenda da sede (UC-009);
else ([senão])
  :A1 · Definir PENDENTE, fora da agenda,
  e informar o que falta (RN-068, RN-072); <<#DBEAFE>>
endif
:Registrar a operação na auditoria (RN-076);
|Administrador|
:Visualizar o evento e o estado;
stop
@enduml
```
