# Diagramas de sequência

Organizados por contexto CRUD (Create, Read, Update, Delete), como pede a especificação: cada operação tem diagrama próprio. Todos seguem a convenção Boundary–Control–Entity: `:Tela` do app → `:API` (rota Next.js) → classes do CLS01. A verificação de sessão é a interação reutilizada SEQ03-B. Matriz CRUD e achados da revisão: [revisão UML de 02/12](revisao-uml).

## SEQ01 · UC-004 Pesquisar locais e eventos por termo (Busca)

**Responsável:** Cícero · **Revisor:** Neto · Tarefa: [#19](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/19) · [página do diagrama](../modelos/sequencia-uc-004)

Pesquisa por termo com validação dos parâmetros (UC-069), sugestões quando nada é encontrado (A1), falha de consulta (E1) e laço de refinamento (A2).

**Decisão:** A validação é «include» UC-069 executado a cada envio do laço; só locais PUBLICADO entram no resultado (RN-068).

![SEQ01 · UC-004 Pesquisar locais e eventos por termo (Busca)](../docs/diagramas/sequencia-uc-004.png)

- [Código PlantUML](codigo/sequencia-uc-004)

## SEQ02 · UC-005 Filtrar locais e eventos por categoria e público (Busca)

**Responsável:** Cícero · **Revisor:** Neto · Tarefa: [#25](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/25) · [página do diagrama](../modelos/sequencia-uc-005)

Filtragem por categorias aprovadas, com resultado parcial quando algum filtro não retorna nada (A2) e manutenção do resultado anterior em caso de falha (E1).

**Decisão:** Cada categoria é consultada separadamente para informar quais filtros ficaram sem resultado, em vez de falhar a busca toda.

![SEQ02 · UC-005 Filtrar locais e eventos por categoria e público (Busca)](../docs/diagramas/sequencia-uc-005.png)

- [Código PlantUML](codigo/sequencia-uc-005)

## SEQ03 · UC-038 Autenticar administrador (Acesso)

**Responsável:** Neto · **Revisor:** Alan · Tarefa: [#20](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/20) · [página do diagrama](../modelos/sequencia-uc-038)

Login: credenciais inválidas (E1), conta inativa (E2), criação da Sessao e acesso limitado quando a conta não tem vínculo (A1).

**Decisão:** Mesma mensagem para e-mail ou senha errados (não revela qual) e conta sem vínculo entra com permissões limitadas em vez de ser bloqueada (RN-067).

![SEQ03 · UC-038 Autenticar administrador (Acesso)](../docs/diagramas/sequencia-uc-038.png)

- [Código PlantUML](codigo/sequencia-uc-038)

## SEQ03-B · UC-038 Verificar sessão administrativa (fragmento) (Acesso)

**Responsável:** Neto · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/sequencia-verificar-sessao)

Interação reutilizada (ref) por todos os casos administrativos: valida o token, carrega o administrador e recusa sessão expirada ou conta inativa.

**Decisão:** A verificação de sessão foi fatorada em uma interação própria para não repetir as mesmas mensagens em 12 diagramas (UML interaction use).

![SEQ03-B · UC-038 Verificar sessão administrativa (fragmento) (Acesso)](../docs/diagramas/sequencia-verificar-sessao.png)

- [Código PlantUML](codigo/sequencia-verificar-sessao)

## SEQ07 · UC-034 Cadastrar equipamento cultural (Equipamento · Create)

**Responsável:** Gabriel · **Revisor:** Cícero · Tarefa: [#22](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/22) · [página do diagrama](../modelos/sequencia-uc-034)

Cadastro pelo administrador da plataforma: permissão, campos obrigatórios (E2), duplicidade (A2, desvia para UC-035), criação e decisão PUBLICADO/PENDENTE.

**Decisão:** Cadastro duplicado não cria outro registro: desvia para a edição (RN-095).

![SEQ07 · UC-034 Cadastrar equipamento cultural (Equipamento · Create)](../docs/diagramas/sequencia-uc-034.png)

- [Código PlantUML](codigo/sequencia-uc-034)

## SEQ08 · UC-006 Consultar perfil do local (Equipamento · Read)

**Responsável:** Gabriel · **Revisor:** Cícero · Tarefa: [#28](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/28) · [página do diagrama](../modelos/sequencia-uc-006)

Perfil público: só local publicado (E1), alerta de procedência (E2), aberto/fechado por horário regular ou excepcional (A1), atrações publicadas e ofertas vigentes.

**Decisão:** O Read público é o perfil: mostra só conteúdo PUBLICADO e sinaliza dado antigo sem ocultá-lo (RN-081).

![SEQ08 · UC-006 Consultar perfil do local (Equipamento · Read)](../docs/diagramas/sequencia-uc-006.png)

- [Código PlantUML](codigo/sequencia-uc-006)

## SEQ14 · UC-035 Editar equipamento cultural (Equipamento · Update)

**Responsável:** Gabriel · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/sequencia-uc-035)

Edição com conteúdo anterior na auditoria, unicidade de nome, reavaliação da publicação (A1) e preservação de INATIVO.

**Decisão:** Editar não reativa um equipamento inativo: reativar é ação própria (ST03).

![SEQ14 · UC-035 Editar equipamento cultural (Equipamento · Update)](../docs/diagramas/sequencia-uc-035.png)

- [Código PlantUML](codigo/sequencia-uc-035)

## SEQ15 · UC-035 Desativar equipamento cultural (A2) (Equipamento · Delete lógico)

**Responsável:** Gabriel · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/sequencia-desativar-equipamento)

Desativação (evento desativar do ST03) com efeito em cascata: atrações e eventos sediados saem do público.

**Decisão:** Equipamento não é excluído: vira INATIVO e aoMudarEstado() propaga a regra RN-071/RN-072 aos conteúdos vinculados.

![SEQ15 · UC-035 Desativar equipamento cultural (A2) (Equipamento · Delete lógico)](../docs/diagramas/sequencia-desativar-equipamento.png)

- [Código PlantUML](codigo/sequencia-desativar-equipamento)

## SEQ05 · UC-039 Cadastrar atração (Atração · Create)

**Responsável:** Alan · **Revisor:** Gabriel · Tarefa: [#21](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/21) · [página do diagrama](../modelos/sequencia-uc-039)

Cadastro pelo administrador do equipamento: vínculo (E1), dados inválidos (E2), cancelamento (A2), criação e decisão PUBLICADO/PENDENTE (A1) com auditoria.

**Decisão:** Dados mínimos incompletos não bloqueiam o cadastro: a atração nasce PENDENTE e o sistema informa o que falta (DEC-005).

![SEQ05 · UC-039 Cadastrar atração (Atração · Create)](../docs/diagramas/sequencia-uc-039.png)

- [Código PlantUML](codigo/sequencia-uc-039)

## SEQ09 · UC-040/041 Consultar atrações do equipamento (Atração · Read)

**Responsável:** Cícero · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/sequencia-listar-atracoes)

Lista administrativa das atrações (passo comum do UC-040 e do UC-041), com estado e pendências de cada uma.

**Decisão:** O Read administrativo mostra todos os estados com pendências; o público (SEQ08) mostra só PUBLICADO.

![SEQ09 · UC-040/041 Consultar atrações do equipamento (Atração · Read)](../docs/diagramas/sequencia-listar-atracoes.png)

- [Código PlantUML](codigo/sequencia-listar-atracoes)

## SEQ10 · UC-040 Editar atração (Atração · Update)

**Responsável:** Alan · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/sequencia-uc-040)

Edição com vínculo (E1), recusa de atração removida (ST01), validação (E2), reavaliação da publicação (A1) e conteúdo anterior na auditoria.

**Decisão:** Uma atração INATIVA não volta pela edição: a remoção é definitiva no ciclo de vida (ST01).

![SEQ10 · UC-040 Editar atração (Atração · Update)](../docs/diagramas/sequencia-uc-040.png)

- [Código PlantUML](codigo/sequencia-uc-040)

## SEQ11 · UC-041 Remover atração (Atração · Delete lógico)

**Responsável:** Alan · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/sequencia-uc-041)

Remoção confirmada pelo administrador (A2 cancela), vínculo (E1), atração inexistente ou já inativa (E2) e auditoria REMOCAO.

**Decisão:** Delete lógico: estado INATIVO e conteúdo anterior na auditoria, sem apagar o registro (RN-074, RN-075).

![SEQ11 · UC-041 Remover atração (Atração · Delete lógico)](../docs/diagramas/sequencia-uc-041.png)

- [Código PlantUML](codigo/sequencia-uc-041)

## SEQ06 · UC-044 Cadastrar oferta (Oferta · Create)

**Responsável:** Alan · **Revisor:** Gabriel · Tarefa: [#27](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/27) · [página do diagrama](../modelos/sequencia-uc-044)

Cadastro pelo administrador do estabelecimento: vínculo (E1), período de validade inválido (E2), cancelamento (A2) e decisão PUBLICADO/PENDENTE (A1).

**Decisão:** Mesmo padrão do SEQ05: os CRUD de atração e de oferta são simétricos, o que reduz o que precisa ser explicado e testado.

![SEQ06 · UC-044 Cadastrar oferta (Oferta · Create)](../docs/diagramas/sequencia-uc-044.png)

- [Código PlantUML](codigo/sequencia-uc-044)

## SEQ12 · UC-045/046 Consultar ofertas do estabelecimento (Oferta · Read)

**Responsável:** Cícero · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/sequencia-listar-ofertas)

Lista administrativa das ofertas (passo comum do UC-045 e do UC-046), arquivando antes as vencidas (RN-073).

**Decisão:** A expiração roda antes da leitura, então a lista nunca mostra como vigente uma oferta já vencida.

![SEQ12 · UC-045/046 Consultar ofertas do estabelecimento (Oferta · Read)](../docs/diagramas/sequencia-listar-ofertas.png)

- [Código PlantUML](codigo/sequencia-listar-ofertas)

## SEQ04 · UC-045 Editar oferta (Oferta · Update)

**Responsável:** Neto · **Revisor:** Alan · Tarefa: [#26](https://gitlab.com/ufca/cct/curso-engenharia-de-software/es-mds-2026-2/cariri-cultural/-/work_items/26) · [página do diagrama](../modelos/sequencia-uc-045)

Edição com vínculo (E1), recusa de oferta arquivada ou removida (ST02), validação (E2), reavaliação da publicação (A1) e auditoria com conteúdo anterior.

**Decisão:** Oferta vencida não volta a PUBLICADO pela edição: cadastra-se outra (DEC-007).

![SEQ04 · UC-045 Editar oferta (Oferta · Update)](../docs/diagramas/sequencia-uc-045.png)

- [Código PlantUML](codigo/sequencia-uc-045)

## SEQ13 · UC-046 Remover oferta (Oferta · Delete lógico)

**Responsável:** Neto · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/sequencia-uc-046)

Remoção confirmada (A1 cancela), vínculo (E1), oferta inexistente, já inativa ou arquivada (E2) e auditoria REMOCAO.

**Decisão:** Remoção manual (INATIVO) separada da expiração automática (ARQUIVADO): o estado diz quem tirou a oferta do ar (DEC-007).

![SEQ13 · UC-046 Remover oferta (Oferta · Delete lógico)](../docs/diagramas/sequencia-uc-046.png)

- [Código PlantUML](codigo/sequencia-uc-046)

## SEQ16 · UC-043 Cadastrar estabelecimento gastronômico (Estabelecimento · Create)

**Responsável:** Gabriel · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/sequencia-uc-043)

Cadastro pelo administrador da plataforma: permissão (E1), campos e formato de atendimento inválidos, CNPJ duplicado (A2) e decisão PUBLICADO/PENDENTE (A1).

**Decisão:** Estabelecimento e equipamento compartilham AbcLocal: mesma validação, mesma regra de publicação e mesma auditoria.

![SEQ16 · UC-043 Cadastrar estabelecimento gastronômico (Estabelecimento · Create)](../docs/diagramas/sequencia-uc-043.png)

- [Código PlantUML](codigo/sequencia-uc-043)

## SEQ17 · UC-090 Cadastrar evento (Evento · Create)

**Responsável:** Alan · **Revisor:** pendente · Tarefa: sem tarefa própria · [página do diagrama](../modelos/sequencia-uc-090)

Cadastro por qualquer perfil administrativo: permissão na sede (E1), período inválido (E2), sede inexistente ou que é outro evento (E3) e PENDENTE quando a sede não está publicada (A1).

**Decisão:** A permissão depende do perfil (can() polimórfico): a plataforma pode cadastrar sem sede; o administrador local, só nas sedes que administra.

![SEQ17 · UC-090 Cadastrar evento (Evento · Create)](../docs/diagramas/sequencia-uc-090.png)

- [Código PlantUML](codigo/sequencia-uc-090)
