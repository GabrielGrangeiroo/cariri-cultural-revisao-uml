# Diagrama de classes do TP1 (v1, protótipo)

> **Status da issue #10 — protótipo para discussão na call**
>
> - [ ] Realizar a call com toda a equipe e registrar data, participantes e decisões na issue #10.
> - [ ] Decidir os quatro pontos em aberto (Evento, Sessão, Usuário e Imagem, nomes).
> - [x] Gerar o arquivo `.puml` em `docs/03-classes/` e a imagem PNG a partir deste diagrama.
> - [ ] Gabriel revisar notação UML, clareza, adequação e consistência; Cícero e Neto também lerem.

> **Apoio de IA:** este protótipo foi rascunhado com apoio do Claude a partir das especificações e regras de negócio publicadas nesta wiki. Ele só vale como artefato da equipe depois da call e da revisão.

## Objetivo e recorte

O diagrama apresenta as classes do domínio necessárias para os 14 casos de uso do TP1: os locais do catálogo (equipamentos culturais, estabelecimentos gastronômicos e eventos), os conteúdos administrativos ligados a eles (atrações e ofertas), os perfis administrativos e o registro de auditoria. Reservas, avaliações, sinalizações comunitárias, roteiros e pagamentos ficam fora do recorte e não aparecem no diagrama.

Nesta etapa o diagrama mostra só atributos e relacionamentos; os métodos ficam para uma etapa posterior.

Os nomes seguem a sugestão da issue #10: CamelCase e sem acento, para que o código e os diagramas de sequência usem os mesmos nomes. Classes abstratas levam o prefixo `Abc` (`AbcLocal`, `AbcAdministrador`) e enumerações levam o prefixo `Enum` (`EnumEstadoPublicacao`, `EnumTipoAcao`, `EnumFormatoAtendimento`), no lugar dos estereótipos `<<abstract>>` e `<<enumeration>>`.

## Arquivos do diagrama

- Fonte PlantUML: [`docs/03-classes/diagrama-de-classes-v1.puml`](../docs/03-classes/diagrama-de-classes-v1.puml)
- Imagem gerada a partir da fonte: [`docs/03-classes/diagrama-de-classes-v1.png`](../docs/03-classes/diagrama-de-classes-v1.png)

O arquivo `.puml` é a fonte oficial. Ao alterar o diagrama, edite o `.puml`, copie o mesmo conteúdo para o bloco abaixo e gere o PNG de novo, para que os três fiquem iguais.

## Diagrama editável

```plantuml
@startuml
title Cariri Cultural — Diagrama de classes do domínio (v1, protótipo)
skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam packageStyle rectangle
hide empty members
hide circle
skinparam dpi 150
skinparam nodesep 40
skinparam ranksep 50
skinparam linetype ortho
skinparam class {
  BackgroundColor #FFFFFF
  BorderColor #333333
}
skinparam package {
  BorderColor #555555
  FontStyle bold
}

package "Catálogo" #E3F2FD {
  class AbcLocal {
    - id: Long
    - nome: String
    - descricao: String
    - cidade: String
    - endereco: String
    - palavrasChave: String [*]
    - contato: String
    - cnpj: String [0..1]
    - acessibilidade: String
    - adequacaoInfantil: String
    - informacoesSeguranca: String
    - regrasDoLocal: String
    - fonteDados: String
    - dataUltimaVerificacao: Date
    - estado: EnumEstadoPublicacao
  }

  class EquipamentoCultural {
    - tipo: String
    - valorEntrada: Decimal [0..1]
    - servicosDisponiveis: String
  }

  class EstabelecimentoGastronomico {
    - cardapio: String
    - faixaPrecos: String
    - couvertArtistico: Decimal [0..1]
    - formatoAtendimento: EnumFormatoAtendimento
  }

  class Evento {
    - inicio: DateTime
    - fim: DateTime
    - programacaoMusical: String [0..1]
  }

  class Categoria {
    - nome: String
    - aprovada: Boolean
  }

  class HorarioFuncionamento {
    - diaSemana: Integer [0..1]
    - data: Date [0..1]
    - abertura: Time
    - fechamento: Time
    - excepcional: Boolean
  }

  class Imagem {
    - url: String
    - legenda: String
    - dataRegistro: Date
    - fotoReal: Boolean
  }

  class CatalogoRegional
}

package "Conteúdo administrativo" #E8F5E9 {
  class Atracao {
    - id: Long
    - titulo: String
    - descricao: String
    - horariosVisitacao: String
    - localizacao: String
    - valorIngresso: Decimal [0..1]
    - acessibilidade: String
    - adequacaoInfantil: String
    - segurancaEntorno: String
    - contato: String
    - estado: EnumEstadoPublicacao
  }

  class Oferta {
    - id: Long
    - titulo: String
    - descricao: String
    - responsavel: String
    - inicioValidade: Date
    - fimValidade: Date
    - estado: EnumEstadoPublicacao
  }
}

package "Acesso e auditoria" #FFF3E0 {
  class AbcAdministrador {
    - id: Long
    - nome: String
    - email: String
    - senhaHash: String
    - ativo: Boolean
  }

  class AdministradorPlataforma
  class AdministradorEquipamento
  class AdministradorEstabelecimento

  class Sessao {
    - token: String
    - inicio: DateTime
    - expiraEm: DateTime
  }

  class RegistroAuditoria {
    - id: Long
    - dataHora: DateTime
    - tipoAcao: EnumTipoAcao
    - recursoAfetado: String
    - idRecurso: Long
    - conteudoAnterior: String [0..1]
  }
}

class EnumEstadoPublicacao #EEEEEE {
  PENDENTE
  PUBLICADO
  INATIVO
  ARQUIVADO
}

class EnumTipoAcao #EEEEEE {
  CRIACAO
  EDICAO
  REMOCAO
  ASSOCIACAO
}

class EnumFormatoAtendimento #EEEEEE {
  MESA_COM_GARCOM
  SELF_SERVICE
  RODIZIO
  BALCAO
  FILA
  OUTRO
}

AbcLocal <|-- EquipamentoCultural
AbcLocal <|-- EstabelecimentoGastronomico
AbcLocal <|-- Evento

AbcLocal "0..*" --> "1" Categoria : classificado em
AbcLocal "1" *-- "0..*" HorarioFuncionamento : funciona em
AbcLocal "0..1" *-- "0..*" Imagem : exibe
Atracao "0..1" *-- "0..*" Imagem : exibe
AbcLocal "0..1" o-- "0..*" Evento : sedia
Atracao "0..1" -- "0..*" Evento : programação

EquipamentoCultural "1" *-- "0..*" Atracao : oferece
EstabelecimentoGastronomico "1" *-- "0..*" Oferta : divulga

AbcAdministrador <|-- AdministradorPlataforma
AbcAdministrador <|-- AdministradorEquipamento
AbcAdministrador <|-- AdministradorEstabelecimento

AdministradorEquipamento "1" -- "1" EquipamentoCultural : administra >
AdministradorEstabelecimento "1" -- "1" EstabelecimentoGastronomico : administra >
AbcAdministrador "1" -- "0..*" Sessao : inicia >
AbcAdministrador "1" -- "0..*" RegistroAuditoria : responsável por >

CatalogoRegional ..> AbcLocal : consulta
CatalogoRegional ..> Evento : consulta
@enduml
```

## Decisões de modelagem propostas

- **Local abstrato:** `EquipamentoCultural`, `EstabelecimentoGastronomico` e `Evento` compartilham os dados que a busca, os filtros e o perfil do local usam (UC-004, UC-005, UC-006). Por isso esses dados ficam em `AbcLocal`, e cada subclasse guarda só os dados do seu tipo (RN-011, RN-012, RN-068). Como `AbcLocal` não é instanciável, todo local cadastrado precisa ser de uma das três especializações.
- **Evento como especialização de local:** uma festa, um encontro ou outra programação pontual não se enquadra em equipamento cultural nem em estabelecimento gastronômico. `Evento` herda nome, descrição, endereço, estado, horários e imagens de `AbcLocal` e guarda só `inicio`, `fim` e `programacaoMusical`. Um evento pode ser sediado por outro local (associação `sedia`, opcional) ou acontecer por conta própria, como numa praça.
- **Composição para conteúdos administrativos:** uma `Atracao` só existe vinculada a um equipamento, e uma `Oferta` só existe vinculada a um estabelecimento (RN-071). A remoção é lógica: o `estado` passa a `INATIVO` e o histórico fica em `RegistroAuditoria` (RN-074, RN-075).
- **Estado de publicação:** `AbcLocal`, `Atracao` e `Oferta` usam a mesma enumeração `EnumEstadoPublicacao`; `Evento` a herda de `AbcLocal`. Cadastros com dados mínimos pendentes ficam `PENDENTE` (A1 de UC-034, UC-039, UC-043 e UC-044). Ofertas vencidas ficam `INATIVO` ou `ARQUIVADO` (RN-073).
- **Perfis administrativos:** `AbcAdministrador` tem três especializações, uma por ator do diagrama de casos de uso. O vínculo com o local (RN-066, RN-067) é a associação `administra`, de um para um: cada administrador de equipamento ou de estabelecimento responde por um único local, e cada local tem um único administrador. O administrador da plataforma gerencia qualquer local e por isso não tem essa associação.
- **Auditoria:** `RegistroAuditoria` guarda responsável, data e hora, tipo de ação e recurso afetado (RN-076). `conteudoAnterior` guarda o histórico exigido pela RN-075.
- **Horários:** `HorarioFuncionamento` separa horário regular e excepcional (feriados), para atender à RN-021 e ao A1 de UC-006.
- **Proveniência:** `fonteDados` e `dataUltimaVerificacao` ficam em `AbcLocal` e atendem à RN-081 sem trazer o UC-071 de volta como caso de uso.
- **Taxonomia controlada:** `Categoria` é classe, e não texto livre, porque os filtros só aceitam valores aprovados (RN-004 e E1 de UC-005). O público a que o local se adequa (família, crianças etc.) é tratado como categoria, e não como classe própria.
- **Busca:** `CatalogoRegional` representa a consulta de locais e eventos (UC-004, UC-005, UC-009). Ela pode virar a classe de controle nos diagramas de sequência SEQ01.

## Pontos para decidir na call

| \# | Pergunta da issue #10 | Proposta deste protótipo |
|----|-----------------------|--------------------------|
| 1 | Existe a classe `Evento`? | **Sim, como especialização de `AbcLocal`.** UC-004 pesquisa eventos e UC-009 lista a programação com data, horário e programação musical. Atenção: nenhum dos 14 casos de uso cadastra eventos. A equipe precisa decidir se o evento entra como parte da atração ("programação associada", RN-012) ou se a origem dos eventos fica registrada como limitação. |
| 2 | `Sessao` vira classe? | **Sim.** UC-038 inicia uma sessão com escopo de acesso, e o SEQ03 (issue #20) vai precisar de um objeto para representá-la. |
| 3 | `Usuario` e `Imagem` ficam? | **Usuario sai:** o visitante não se autentica (RN-022), então só os administradores têm conta; os dados de login ficam em `AbcAdministrador`. **Imagem fica:** UC-006 exibe fotos e a RN-014 exige pelo menos três para publicar. Falta alguém assumir `Imagem` nas issues de implementação (#29 a #32). |
| 4 | Nomes | CamelCase sem acento, iguais aos do código: `Atracao`, `EquipamentoCultural`, `EstabelecimentoGastronomico`, `RegistroAuditoria`. |

## Rastreabilidade com os casos de uso

| Classe | Casos de uso | Regras de negócio |
|--------|--------------|-------------------|
| `AbcLocal`, `Categoria`, `CatalogoRegional` | UC-004, UC-005, UC-006 | RN-003, RN-004, RN-005, RN-068 |
| `HorarioFuncionamento`, `Imagem` | UC-006 | RN-014, RN-016, RN-021 |
| `EquipamentoCultural` | UC-034, UC-035 | RN-068, RN-095 |
| `EstabelecimentoGastronomico` | UC-043 | RN-011, RN-028, RN-095 |
| `Atracao` | UC-039, UC-040, UC-041 | RN-012, RN-066, RN-071, RN-072, RN-074 |
| `Oferta` | UC-044, UC-045, UC-046 | RN-069, RN-071, RN-072, RN-073 |
| `Evento` | UC-004, UC-009 | RN-084 |
| `AbcAdministrador` e especializações, `Sessao` | UC-038 e todos os casos administrativos | RN-023, RN-066, RN-067 |
| `RegistroAuditoria` | Todos os casos administrativos | RN-075, RN-076 |

## Registro da revisão em equipe

Após a call, registrar na issue #10 a data, os participantes e as decisões tomadas sobre os quatro pontos acima. O diagrama deve então ser revisado por **Gabriel** segundo os critérios de notação UML, clareza, adequação ao problema e consistência com os demais artefatos, com leitura de Cícero e Neto.