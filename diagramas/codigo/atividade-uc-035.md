# Código PlantUML · ACT11 UC-035 Editar equipamento cultural

Fonte: [`docs/diagramas/atividade-uc-035.puml`](../../docs/diagramas/atividade-uc-035.puml)

```text
@startuml
title ACT11 · UC-035 Editar equipamento cultural (inclui A2 desativar/reativar)
caption Responsável: Gabriel | Revisor: pendente | rascunho gerado com IA em 02/12, a revisar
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

|Administrador da plataforma|
start
:Selecionar um equipamento cultural;
|Sistema Cariri Cultural|
:Autenticar administrador (UC-038 «include»);
if () then ([não é administrador da plataforma])
  :E1 · Negar a alteração (RN-023); <<#FEE2E2>>
  stop
else ([autorizado])
endif
:Apresentar os dados atuais e a situação;
|Administrador da plataforma|
if () then ([desativar ou reativar (A2)])
  |Administrador da plataforma|
  if () then ([confirma])
  else ([cancela])
    stop
  endif
  |Sistema Cariri Cultural|
  if () then ([desativar])
    if () then ([já INATIVO])
      :E3 · Informar que não se aplica (ST03); <<#FEE2E2>>
      stop
    else ([ativo ou pendente])
      :Marcar INATIVO;
      :Retirar atrações e eventos sediados
      da exibição pública (RN-071, RN-072); <<#DBEAFE>>
    endif
  else ([reativar])
    if () then ([estado diferente de INATIVO])
      :E3 · Informar que não se aplica (ST03); <<#FEE2E2>>
      stop
    else ([INATIVO])
      :Voltar a PENDENTE para nova
      verificação dos dados mínimos (ST03); <<#DBEAFE>>
    endif
  endif
else ([alterar dados])
  |Administrador da plataforma|
  repeat
    :Alterar as informações e confirmar;
    |Sistema Cariri Cultural|
    :Validar campos obrigatórios e
    unicidade de nome na cidade (RN-095);
    backward:E2 · Indicar os campos a corrigir;
  repeat while () is ([dados inválidos ou duplicados]) not ([válidos])
  :Guardar o conteúdo anterior (RN-075);
  :Salvar a alteração e reavaliar a publicação;
  if () then ([dados mínimos completos])
    :Manter/deixar PUBLICADO;
  else ([incompletos])
    :A1 · Deixar PENDENTE e retirar
    da exibição pública (RN-068); <<#DBEAFE>>
  endif
endif
|Sistema Cariri Cultural|
:Registrar a operação na auditoria (RN-076);
|Administrador da plataforma|
:Visualizar dados e estado resultantes;
stop
@enduml
```
