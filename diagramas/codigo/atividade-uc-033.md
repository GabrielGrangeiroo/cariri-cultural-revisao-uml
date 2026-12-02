# Código PlantUML · ACT09 UC-033 Compartilhar perfil de local ou evento

Fonte: [`docs/diagramas/atividade-uc-033.puml`](../../docs/diagramas/atividade-uc-033.puml)

```text
@startuml
title ACT09 · UC-033 Compartilhar perfil de local ou evento
caption Autor: Cícero (ajuste de ator e A1: Alan) | Revisor: Neto
skinparam shadowing false
skinparam dpi 150
skinparam defaultFontName Arial
skinparam ActivityBackgroundColor #FFFFFF
skinparam ActivityBorderColor #3A414A
skinparam ActivityDiamondBackgroundColor #FFFFFF
skinparam ActivityDiamondBorderColor #3A414A
skinparam ArrowColor #3A414A
skinparam SwimlaneBorderColor #3A414A
skinparam SwimlaneTitleFontStyle bold

|#FFD6F5|VISITANTE|
start
:ACIONA "COMPARTILHAR" NA
PÁGINA DO PERFIL;

|#FCF0FB|SISTEMA|
:DISPONIBILIZA O LINK PÚBLICO
DO PERFIL (SEM EXIGIR LOGIN);

if (DISPOSITIVO OFERECE
COMPARTILHAMENTO
POR APLICATIVO?) then ([sim])
  |VISITANTE|
  :COMPARTILHA O LINK EM
  APLICATIVO COMPATÍVEL;
else ([não])
  |SISTEMA|
  :ALTERNATIVO 01 (A1)
  EXIBE A OPÇÃO DE
  COPIAR O LINK; <<#CFE2FF>>
  |VISITANTE|
  :COPIA O LINK;
  |SISTEMA|
  :CONFIRMA A CÓPIA
  DO LINK; <<#CFE2FF>>
endif

|VISITANTE|
:DESTINATÁRIO ACESSA,
POSTERIORMENTE, O
LINK COMPARTILHADO;

|SISTEMA|
:VERIFICA A DISPONIBILIDADE
DO PERFIL COMPARTILHADO;

if (PERFIL AINDA
PUBLICADO?) then ([sim])
  :EXIBE O PERFIL PÚBLICO
  (SEM AUTENTICAÇÃO);
else ([não])
  :EXCEÇÃO 01 (E1)
  INFORMA QUE O CONTEÚDO
  NÃO ESTÁ MAIS DISPONÍVEL,
  SEM EXPOR DETALHES INTERNOS; <<#FFD6D6>>
endif
stop
@enduml
```
