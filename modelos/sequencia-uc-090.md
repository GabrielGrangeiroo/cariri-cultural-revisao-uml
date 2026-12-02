# SEQ17 · Sequência · UC-090 Cadastrar evento

**Responsável:** Alan · **Revisor:** pendente · **Tarefa no Kanban:** sem tarefa própria

> **Novo na revisão de 02/12** (rascunho gerado com IA a partir do código e das especificações, a revisar pelo responsável e pelo revisor).

**Caso de uso:** [UC-090](../casos-de-uso/UC-090)

**O que mostra:** Cadastro por qualquer perfil administrativo: permissão na sede (E1), período inválido (E2), sede inexistente ou que é outro evento (E3) e PENDENTE quando a sede não está publicada (A1).

**Decisão de modelagem:** A permissão depende do perfil (can() polimórfico): a plataforma pode cadastrar sem sede; o administrador local, só nas sedes que administra.

![SEQ17 · UC-090 Cadastrar evento](../docs/diagramas/sequencia-uc-090.png)

- [Abrir a imagem](../docs/diagramas/sequencia-uc-090.png)
- [Arquivo editável PlantUML](../docs/diagramas/sequencia-uc-090.puml)
- [Código na wiki](../diagramas/codigo/sequencia-uc-090)
- [Revisão UML de 02/12](../diagramas/revisao-uml)

[Voltar ao sumário](../home)
