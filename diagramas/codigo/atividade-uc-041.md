# Código PlantUML · ACT15 UC-041 Remover atração

Fonte: [`docs/diagramas/atividade-uc-041.puml`](../../docs/diagramas/atividade-uc-041.puml)

```text
@startuml
title ACT15 · UC-041 Remover atração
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
:Selecionar uma atração e pedir a remoção;
|Sistema Cariri Cultural|
:Solicitar confirmação;
|Administrador de equipamento cultural|
if () then ([cancela])
  :A2 · Manter a atração sem alterações; <<#DBEAFE>>
  stop
else ([confirma])
endif
|Sistema Cariri Cultural|
if () then ([atração de outro equipamento])
  :E1 · Negar a remoção (RN-066); <<#FEE2E2>>
  stop
elseif () then ([inexistente ou já INATIVA])
  :E2 · Informar que a operação
  não pode ser concluída; <<#FEE2E2>>
  stop
else ([removível])
endif
:Guardar o conteúdo anterior (RN-075);
:Marcar a atração como INATIVA e retirá-la
da exibição pública (RN-074);
:Registrar a operação na auditoria (RN-076);
|Administrador de equipamento cultural|
:Visualizar a confirmação;
stop
@enduml
```
