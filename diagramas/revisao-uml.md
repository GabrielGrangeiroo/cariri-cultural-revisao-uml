# Revisão UML e de consistência (02/12/2026)

Revisão de todos os diagramas contra a notação da UML 2.5.1 e contra o código (`cariri-cultural-app`). Feita com apoio de IA (Claude) e **a conferir pela equipe**: cada diagrama novo ou alterado está com o revisor indicado como pendente onde a revisão ainda não aconteceu.

Convenção adotada em todos os diagramas de sequência: **Boundary–Control–Entity**. A tela do app é o `«boundary»` (`:FormAtracao`, `:Perfil`…), a rota da API é o `«control»` (`:API /atracoes/{id}`) e as classes do CLS01 são as entidades. Linhas de vida sem `:` (ex.: `Oferta`) recebem chamadas `{static}`; com `:` (ex.: `oferta:Oferta`) são instâncias.

## Matriz CRUD dos diagramas de sequência

A especificação pede que, quando um caso de uso selecionado reúne cadastro, consulta, atualização e exclusão, cada operação tenha diagrama próprio. Os três contextos CRUD do recorte agora estão completos:

| Contexto | Create | Read | Update | Delete (lógico) |
| --- | --- | --- | --- | --- |
| Equipamento cultural | [SEQ07](../modelos/sequencia-uc-034) · UC-034 | [SEQ08](../modelos/sequencia-uc-006) · UC-006 (público) | [SEQ14](../modelos/sequencia-uc-035) · UC-035 | [SEQ15](../modelos/sequencia-desativar-equipamento) · UC-035 A2 |
| Atração | [SEQ05](../modelos/sequencia-uc-039) · UC-039 | [SEQ09](../modelos/sequencia-listar-atracoes) · lista do UC-040/041 | [SEQ10](../modelos/sequencia-uc-040) · UC-040 | [SEQ11](../modelos/sequencia-uc-041) · UC-041 |
| Oferta | [SEQ06](../modelos/sequencia-uc-044) · UC-044 | [SEQ12](../modelos/sequencia-listar-ofertas) · lista do UC-045/046 | [SEQ04](../modelos/sequencia-uc-045) · UC-045 | [SEQ13](../modelos/sequencia-uc-046) · UC-046 |

Fora do CRUD: [SEQ01](../modelos/sequencia-uc-004) e [SEQ02](../modelos/sequencia-uc-005) (busca), [SEQ03](../modelos/sequencia-uc-038) (autenticação) e o fragmento [SEQ03-B](../modelos/sequencia-verificar-sessao) (verificar sessão), usado por `ref` em todos os casos administrativos.

**Ponto para a equipe decidir:** a especificação também diz "de um a dois diagramas de sequência por integrante". Com os sete diagramas novos, cada integrante passa a ter de 3 a 4. A leitura proposta é que cada integrante **selecionou um contexto** e o CRUD obriga a separar suas operações; se a equipe preferir seguir a contagem literal, os diagramas novos podem ser apresentados como complemento do contexto selecionado.

## Cobertura dos casos de uso administrativos

Todo caso de uso dos três perfis administrativos tem um diagrama de atividades e um de sequência. O ciclo de vida das classes que esses casos alteram está nas máquinas de estados.

| Perfil | Caso de uso | Atividade | Sequência | Estados |
| --- | --- | --- | --- | --- |
| Todos | UC-038 Autenticar administrador | [ACT03](../modelos/atividade-uc-038) | [SEQ03](../modelos/sequencia-uc-038) · [SEQ03-B](../modelos/sequencia-verificar-sessao) | — |
| Plataforma | UC-034 Cadastrar equipamento cultural | [ACT04](../modelos/atividade-uc-034) | [SEQ07](../modelos/sequencia-uc-034) | [ST03](../modelos/estados-equipamento-cultural) |
| Plataforma | UC-035 Editar equipamento cultural (A2 desativar/reativar) | [ACT11](../modelos/atividade-uc-035) | [SEQ14](../modelos/sequencia-uc-035) · [SEQ15](../modelos/sequencia-desativar-equipamento) | [ST03](../modelos/estados-equipamento-cultural) |
| Plataforma | UC-043 Cadastrar estabelecimento gastronômico | [ACT12](../modelos/atividade-uc-043) | [SEQ16](../modelos/sequencia-uc-043) | ST03 (mesma regra de `AbcLocal`) |
| Plataforma, equipamento e estabelecimento | UC-090 Cadastrar evento | [ACT13](../modelos/atividade-uc-090) | [SEQ17](../modelos/sequencia-uc-090) | [ST04](../modelos/estados-evento) |
| Equipamento cultural | UC-039 Cadastrar atração | [ACT02](../modelos/atividade-uc-039) | [SEQ05](../modelos/sequencia-uc-039) | [ST01](../modelos/estados-atracao) |
| Equipamento cultural | UC-040 Editar atração | [ACT14](../modelos/atividade-uc-040) | [SEQ10](../modelos/sequencia-uc-040) | [ST01](../modelos/estados-atracao) |
| Equipamento cultural | UC-041 Remover atração | [ACT15](../modelos/atividade-uc-041) | [SEQ11](../modelos/sequencia-uc-041) | [ST01](../modelos/estados-atracao) |
| Estabelecimento | UC-044 Cadastrar oferta | [ACT16](../modelos/atividade-uc-044) | [SEQ06](../modelos/sequencia-uc-044) | [ST02](../modelos/estados-oferta) |
| Estabelecimento | UC-045 Editar oferta | [ACT05](../modelos/atividade-uc-045) | [SEQ04](../modelos/sequencia-uc-045) | [ST02](../modelos/estados-oferta) |
| Estabelecimento | UC-046 Remover oferta | [ACT06](../modelos/atividade-uc-046) | [SEQ13](../modelos/sequencia-uc-046) | [ST02](../modelos/estados-oferta) |

O Read das listas administrativas (SEQ09 e SEQ12) é o passo "listar" comum aos casos de editar e remover; aparece nas atividades ACT05, ACT06, ACT14 e ACT15.

## Achados e correções

### Diagramas de sequência

| # | Problema (antes) | Por que é erro | Correção |
| --- | --- | --- | --- |
| S1 | O ator chamava métodos das entidades (`ator -> Atracao : create(...)`) | Ator não executa operações de classes; faltava a camada que recebe a requisição | Boundary (tela) e Control (rota da API) em todos os diagramas, como no código |
| S2 | Respostas sem chamada correspondente (`adm --> ator : cadastro negado` depois de `adm` já ter respondido) | Toda mensagem de resposta responde a uma chamada síncrona | Negativas saem da rota para a tela dentro de `break` |
| S3 | `ref UC-038` fora de qualquer fragmento, depois de a sessão já ter sido devolvida (SEQ05, SEQ06) | O `ref` acontecia em todo cenário, inclusive com sessão válida | `ref` só dentro do `break` de sessão inválida, no fragmento SEQ03-B |
| S4 | Duas respostas para uma chamada e resposta antes do processamento (SEQ04: `oferta --> admin : Oferta` e depois `EnumEstadoPublicacao`) | A ordem das mensagens não corresponde à execução | Uma resposta por chamada, na ordem do código |
| S5 | Fragmentos `alt` com só notas (SEQ03 E2, SEQ04 A1) | Um operando sem mensagens não mostra o que o sistema faz | Mensagens reais (403, estado resultante) |
| S6 | `estado = PUBLICADO` como automensagem | Atribuição não é mensagem | Invariante de estado `{estado = PUBLICADO}` na linha de vida |
| S7 | Criação sem `«create»` (objeto existia antes de ser criado) | A linha de vida deve começar na mensagem de criação | `create` + `«create»` nos SEQ03, SEQ05, SEQ06, SEQ07 |
| S8 | `getEquipamento()` em `AdministradorEquipamento` (SEQ05) | Operação inexistente no CLS01 | `findAllEquipamentos()` dentro de `assertCan` |
| S9 | Auditoria criada por `Atracao`/`Oferta` (SEQ05, SEQ06) e pelo ator (SEQ04) | No código quem registra é a rota (o modelo não conhece o administrador) | `:API -> RegistroAuditoria : create(...)` |
| S10 | SEQ03 consultava `findOneValidByToken` logo depois de criar a sessão, com `alt` de token inválido | Ramo impossível | Removido; verificação de sessão foi para o SEQ03-B |
| S11 | SEQ01/SEQ02 só em SVG, com linha de vida genérica `Sistema` | Sem fonte editável e sem as operações do CLS01 | Redesenhados em PlantUML com as mesmas guardas e fragmentos |

### Máquinas de estados

| # | Problema (antes) | Por que é erro | Correção |
| --- | --- | --- | --- |
| E1 | Transição inicial com evento e guarda (`[*] --> c : create(dados) [período e sede válidos]`) | UML 2.5.1: a transição que sai do pseudoestado inicial só pode ter efeito | `[*] --> c : / create(dados)`; guardas foram para os ramos da escolha |
| E2 | Setas tracejadas vermelhas com `<<transição inválida>>` | Não existe essa notação; uma seta desenhada é uma transição que acontece | Transições internas `evento / recusar (ConflictError)` dentro do estado |
| E3 | `INATIVO --> [*]` e `ARQUIVADO --> [*]` | Transição de conclusão: o objeto sairia de INATIVO na hora | Estados sem saída, sem estado final |
| E4 | Texto livre no compartimento do estado ("fora da exibição pública") | O compartimento guarda `entry/do/exit` e transições internas | `entry / …` |
| E5 | Mudanças de condição e de tempo escritas como texto ("sede deixa de estar publicada") | Evento de mudança se escreve `when(condição)` | `when(sede não publicada)`, `when(fimValidade < hoje)` |
| E6 | Guarda depois do efeito (`/ updateVisibility() [dados mínimos completos]`) | A ordem é `evento [guarda] / efeito` | Ordem corrigida |
| E7 | ST03 sem `PENDENTE → INATIVO` e com eventos sem operação (`desativar`, `reativar`) | O código permite desativar um cadastro pendente; o CLS01 não tinha as operações | Transição incluída; `inactivate()`/`reactivate()` no CLS01 |
| E8 | `Atracao` tem estado e não tinha diagrama | A especificação pede um diagrama por classe aplicável | Novo ST01 |

### Diagramas de atividades

| # | Problema (antes) | Por que é erro | Correção |
| --- | --- | --- | --- |
| A1 | Barras pretas horizontais atravessando o diagrama (UC-005, UC-006) | Barra preta é fork/join | Retiradas |
| A2 | Seta entrando no nó inicial (UC-069) | O nó inicial não tem fluxo de entrada | Fluxo corrigido |
| A3 | Ação com duas entradas sem nó de junção (UC-004, UC-005, UC-006, UC-069) | Duas entradas numa ação são um join implícito: ela esperaria os dois fluxos | Nós de junção (merge) |
| A4 | Ramos sem saída (E1 e "informa critérios adicionais" no UC-004) | O token fica preso; o fluxo nunca termina | Todo ramo volta ao laço ou chega a um nó final |
| A5 | Guardas `sim`/`não` sem colchetes | Guarda se escreve `[condição]` | `[sim]`/`[não]` ou a condição por extenso |
| A6 | Linhas que terminavam na borda da raia | Fluxo precisa ligar dois nós | Redesenho em PlantUML |
| A7 | Atividades sem ID (UC-005, 006, 033, 045, 046, 069) | Diagrama precisa ser identificado | ACT05 a ACT10 |

### Diagrama de casos de uso e de classes

| # | Problema (antes) | Correção |
| --- | --- | --- |
| C1 | No DCU (Miro), as associações dos atores saíam de um tronco comum, então não dava para saber qual ator se associa a qual caso; texto ilegível na imagem | DCU v2 em PlantUML com uma linha por associação e ator abstrato `Administrador` generalizando os três perfis |
| C2 | `«extend»` sem ponto de extensão declarado no caso base | Pontos de extensão `compartilhar` no UC-006 e no UC-009, com a condição no `«extend»` |
| C3 | Página e slides diziam que UC-069 e UC-071 viraram passos internos, mas o DCU e as especificações os usam como `«include»` | Texto alinhado ao DCU: são `«include»` |
| C4 | CLS01: `{xor}` e `{a sede não é um Evento}` em notas soltas | Invariantes OCL presas a `Imagem` e à associação `sedia`, com nomes de papel nas pontas |
| C5 | CLS01 sem as operações que as sequências e o código usam (`inactivate`, `reactivate`, `isAtivo`, `assertCan`…) | Incluídas (lista em [CLS01](../classes/diagrama-de-classes)) |

### Especificações

| # | Problema | Correção |
| --- | --- | --- |
| U1 | UC-041 A1 arquivava atração "encerrada", mas atração não tem período | A1 retirado; pós-condição e E2 ajustados |
| U2 | UC-035 E1 falava em "escopo do administrador", mas o ator é o administrador da plataforma, que gerencia qualquer local | E1 = conta sem perfil de plataforma; E2 duplicidade; A2 desativar/reativar (o código já fazia, sem caso de uso) |
| U3 | Links (66 linhas, em 15 especificações) para `home/business-rules`, `home/user-storys`… apontavam para páginas inexistentes nesta wiki | Apontam para `referencias-ihc/` ou para a wiki de IHC |

## O que ainda depende da equipe

- **Divergência UC-034/UC-043 × código:** a RN-095 usa o mesmo CNPJ quando informado ou, sem CNPJ, a correspondência de nome, endereço e categoria. No UC-034, o código verifica somente nome e cidade (`validateUniqueNome`); no UC-043, verifica somente o CNPJ (`validateUniqueCnpj`). Decidir se o código implementará a RN-095 completa ou se a regra será formalmente simplificada antes do merge.

- Revisão humana dos diagramas novos (SEQ03-B, SEQ09 a SEQ17, ACT11 a ACT16, ST01) e da v2 dos que mudaram, com registro na ata.
- Confirmar a leitura sobre "1 a 2 sequências por integrante" (seção acima).
- Atualizar o DCU no Miro, se a equipe quiser manter o Miro como fonte; a v2 em PlantUML já está em `docs/diagramas/casos-de-uso.puml`.

[Voltar ao sumário](../home)
