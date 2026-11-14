# Diagrama de casos de uso do TP1

> **Status da issue #3 — call e revisão pendentes**
>
> - [ ] Realizar a call com toda a equipe.
> - [ ] Confirmar em equipe a retirada de UC-069, UC-070 e UC-071.
> - [ ] Registrar data, participantes e decisões da call na issue #3.
> - [ ] Cícero revisar notação UML, clareza, adequação e consistência.

> **Origem:** adaptação do diagrama da wiki de IHC (equipe 6, ES-IHC-ER-2026-01) para o recorte do TP1 de Modelagem e Design de Software.

## Objetivo e recorte

O diagrama apresenta os quatro atores e os 14 casos de uso priorizados para o TP1. Neste rascunho, funcionalidades auxiliares da wiki de IHC que não pertencem a esse conjunto foram retiradas do diagrama; quando necessárias, suas responsabilidades são tratadas como regras ou passos internos dos casos principais. Essa proposta ainda precisa ser confirmada na call da equipe.

Os casos de reserva UC-081, UC-082 e UC-083 também foram excluídos. A equipe decidiu manter o Cariri Cultural como um sistema de turismo e informação, sem integração com os sistemas de reserva dos estabelecimentos.

## Diagrama editável

```plantuml
@startuml
title Cariri Cultural — Diagrama de casos de uso do TP1
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false

actor "Visitante" as Visitante
actor "Administrador da plataforma" as AdminPlataforma
actor "Administrador de equipamento cultural" as AdminEquipamento
actor "Administrador de estabelecimento gastronômico" as AdminEstabelecimento

rectangle "Sistema Cariri Cultural" {
  package "Consulta pública" {
    usecase "UC-004\nPesquisar locais e eventos\npor termo" as UC004
    usecase "UC-005\nFiltrar locais e eventos\npor categoria e público" as UC005
    usecase "UC-006\nConsultar perfil do local" as UC006
    usecase "UC-009\nConsultar calendário e\nprogramação de eventos" as UC009
  }

  package "Administração de equipamentos culturais" {
    usecase "UC-034\nCadastrar equipamento cultural" as UC034
    usecase "UC-035\nEditar equipamento cultural" as UC035
    usecase "UC-039\nCadastrar atração" as UC039
    usecase "UC-040\nEditar atração" as UC040
    usecase "UC-041\nRemover atração" as UC041
  }

  package "Administração de estabelecimentos" {
    usecase "UC-043\nCadastrar estabelecimento\ngastronômico" as UC043
    usecase "UC-044\nCadastrar oferta" as UC044
    usecase "UC-045\nEditar oferta" as UC045
    usecase "UC-046\nRemover oferta" as UC046
  }

  usecase "UC-038\nAutenticar administrador" as UC038
}

Visitante -- UC004
Visitante -- UC005
Visitante -- UC006
Visitante -- UC009

AdminPlataforma -- UC034
AdminPlataforma -- UC035
AdminPlataforma -- UC043
AdminPlataforma -- UC038

AdminEquipamento -- UC039
AdminEquipamento -- UC040
AdminEquipamento -- UC041
AdminEquipamento -- UC038

AdminEstabelecimento -- UC044
AdminEstabelecimento -- UC045
AdminEstabelecimento -- UC046
AdminEstabelecimento -- UC038

UC034 ..> UC038 : <<include>>
UC035 ..> UC038 : <<include>>
UC039 ..> UC038 : <<include>>
UC040 ..> UC038 : <<include>>
UC041 ..> UC038 : <<include>>
UC043 ..> UC038 : <<include>>
UC044 ..> UC038 : <<include>>
UC045 ..> UC038 : <<include>>
UC046 ..> UC038 : <<include>>
@enduml
```

## Decisões de modelagem

- **Autenticação administrativa:** UC-038 é incluído por todos os casos administrativos do recorte. Os três perfis administrativos participam do mesmo fluxo de autenticação.
- **Consultas públicas:** UC-004, UC-005, UC-006 e UC-009 são iniciados pelo Visitante e não exigem autenticação.
- **Casos auxiliares:** UC-069, UC-070 e UC-071 não aparecem como casos independentes porque estão fora dos 14 priorizados. Validação de busca e procedência dos dados são tratadas como regras ou passos internos dos casos principais.
- **Reservas:** UC-081, UC-082 e UC-083 foram removidos por estarem fora do escopo do TP1.

## Registro da revisão em equipe

Após a call, registrar na issue #3 a data, os participantes e as decisões confirmadas pela equipe. O diagrama deve então ser revisado por **Cícero** segundo os critérios de notação UML, clareza, adequação ao problema e consistência com os demais artefatos.
