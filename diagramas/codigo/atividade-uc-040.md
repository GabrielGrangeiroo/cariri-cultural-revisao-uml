# Código PlantUML · ACT14 UC-040 Editar atração

Fonte: [`docs/diagramas/atividade-uc-040.puml`](../../docs/diagramas/atividade-uc-040.puml)

```text
@startuml
title ACT14 · UC-040 Editar atração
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

|Administrador de equipamento cultural|
start
:Solicitar o gerenciamento de atrações;
|Sistema Cariri Cultural|
:Autenticar administrador (UC-038 «include»);
:Listar as atrações do equipamento administrado;
|Administrador de equipamento cultural|
:Selecionar uma atração;
|Sistema Cariri Cultural|
if () then ([atração de outro equipamento])
  :E1 · Negar a edição (RN-066); <<#FEE2E2>>
  stop
elseif () then ([atração INATIVA])
  :Recusar: atração removida não
  volta pela edição (ST01); <<#FEE2E2>>
  stop
else ([editável])
endif
:Apresentar os dados atuais;
repeat
  |Administrador de equipamento cultural|
  :Alterar os dados;
  if () then ([cancela])
    :A2 · Encerrar sem alterar a atração; <<#DBEAFE>>
    stop
  else ([confirma])
  endif
  |Sistema Cariri Cultural|
  :Validar os dados;
  backward:E2 · Indicar os campos a corrigir;
repeat while () is ([dados inválidos]) not ([válidos])
:Guardar o conteúdo anterior (RN-075);
:Salvar a alteração;
if () then ([dados mínimos completos e equipamento ativo])
  :Manter/deixar PUBLICADO;
else ([senão])
  :A1 · Deixar PENDENTE, retirar da exibição
  e informar o motivo (RN-068, RN-072); <<#DBEAFE>>
endif
:Registrar a operação na auditoria (RN-076);
|Administrador de equipamento cultural|
:Visualizar a atração e o estado;
stop
@enduml
```
