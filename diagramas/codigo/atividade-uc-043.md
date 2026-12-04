# Código PlantUML · ACT12 UC-043 Cadastrar estabelecimento gastronômico

Fonte: [`docs/diagramas/atividade-uc-043.puml`](../../docs/diagramas/atividade-uc-043.puml)

```text
@startuml
title ACT12 · UC-043 Cadastrar estabelecimento gastronômico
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
:Iniciar o cadastro de um
estabelecimento gastronômico;
|Sistema Cariri Cultural|
:Autenticar administrador (UC-038 «include»);
if () then ([sessão não confirmada ou sem perfil de plataforma])
  :E1 · Negar o cadastro e não criar registro; <<#FEE2E2>>
  stop
else ([autorizado])
endif
repeat
  |Administrador da plataforma|
  :Informar nome, cidade, endereço e categorias;
  :Informar CNPJ (se houver), cardápio, faixa de preços,
  couvert, horários, formato de atendimento,
  regras do local e contato (RN-011);
  |Sistema Cariri Cultural|
  :Validar campos obrigatórios e
  formato de atendimento;
  backward:Indicar os campos a corrigir;
repeat while () is ([dados inválidos]) not ([válidos])
if () then ([duplicidade conforme RN-095])
  :A2 · Informar a duplicidade e abrir o
  cadastro existente, sem criar outro (RN-095); <<#DBEAFE>>
  stop
else ([cadastro único])
endif
:Registrar o estabelecimento;
if () then ([dados mínimos completos (RN-068)])
  :Definir PUBLICADO;
else ([incompletos])
  :A1 · Definir PENDENTE e informar
  os campos necessários; <<#DBEAFE>>
endif
:Registrar a operação na auditoria (RN-076);
|Administrador da plataforma|
:Visualizar o estabelecimento e o estado;
stop
@enduml
```
