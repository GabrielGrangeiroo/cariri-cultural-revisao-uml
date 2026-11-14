# Visão geral do Cariri Cultural

> **Status da issue #2 — verificação pendente**
>
> - [ ] Cícero revisar o texto e confirmar a adequação ao TP1.
> - [ ] Equipe confirmar o recorte final caso a issue #1 altere alguma decisão de escopo.

## Problema

Informações sobre equipamentos culturais, atrações, eventos e estabelecimentos gastronômicos do Cariri ficam dispersas em diferentes canais, nem sempre estão atualizadas e podem ser difíceis de encontrar. Isso dificulta o planejamento de visitas e reduz a visibilidade de iniciativas culturais e gastronômicas da região.

## Propósito e principais funcionalidades

O **Cariri Cultural** é um sistema de apoio ao turismo e à descoberta da cultura regional. Ele reúne informações públicas para que visitantes possam:

- pesquisar locais e eventos por termo;
- filtrar resultados por categoria e público;
- consultar o perfil de um local;
- consultar o calendário e a programação de eventos.

O sistema também oferece funções administrativas para cadastrar e manter equipamentos culturais, atrações, estabelecimentos gastronômicos e ofertas. As ações administrativas exigem autenticação e devem respeitar as regras de publicação, vínculo e auditoria definidas para o projeto.

## Escopo do TP1

O TP1 cobre os 14 casos de uso priorizados pela equipe: UC-004, UC-005, UC-006, UC-009, UC-034, UC-035, UC-038, UC-039, UC-040, UC-041, UC-043, UC-044, UC-045 e UC-046.

Ficam fora deste recorte:

- solicitação, cancelamento ou resposta a reservas;
- pagamento de anúncios ou ofertas;
- funcionalidades auxiliares da wiki de IHC que não fazem parte dos 14 casos priorizados, propostas neste rascunho como regras ou passos internos quando necessário; essa decisão ainda precisa ser confirmada pela equipe;
- integrações operacionais com sistemas próprios de restaurantes, equipamentos culturais ou serviços de pagamento.

A exclusão de reservas decorre da decisão da equipe de manter o Cariri Cultural como um aplicativo de turismo e informação. Implementar reservas exigiria integração com sistemas externos dos estabelecimentos, o que não é objetivo deste trabalho.

## Atores e papéis

| Ator | Papel no sistema |
| --- | --- |
| **Visitante** | Pesquisa, filtra e consulta informações públicas sobre locais, equipamentos e eventos. |
| **Administrador da plataforma** | Cadastra e edita equipamentos culturais, cadastra estabelecimentos gastronômicos e pode autenticar-se para executar ações administrativas. |
| **Administrador de equipamento cultural** | Autentica-se para cadastrar, editar e remover atrações vinculadas ao equipamento que administra. |
| **Administrador de estabelecimento gastronômico** | Autentica-se para cadastrar, editar e remover ofertas vinculadas ao estabelecimento que administra. |

Os nomes dos atores são os mesmos adotados no diagrama de casos de uso e nas especificações descritivas do TP1.

## Referências

Esta visão geral consolida o recorte definido pela equipe para o TP1 e adapta material da wiki do trabalho de IHC da equipe 6 (ES-IHC-ER-2026-01). As regras de negócio reaproveitadas permanecem identificadas na seção de referências da wiki.
