```text
@startuml
title SEQ07 — Cadastrar equipamento cultural (UC-034)
caption Autor: Gabriel | Revisor: Cícero | Operações propostas, pendentes de confirmação na #10 e na call

skinparam shadowing false
skinparam sequence {
  ParticipantBackgroundColor #F8FAFC
  ParticipantBorderColor #334155
  LifeLineBorderColor #64748B
  ArrowColor #334155
  GroupBorderColor #64748B
  GroupBackgroundColor #F8FAFC
}

actor "Administrador da plataforma" as admin
participant Sessao as sessao
participant CatalogoRegional as catalogo
participant EquipamentoCultural as equipamento
participant RegistroAuditoria as auditoria

admin -> sessao : confirmarAutorizacao()

alt sessão inválida ou expirada (E1)
  sessao --> admin : autorizacaoNegada()
else sessão autorizada
  sessao --> admin : autorizacaoConfirmada(administradorId)
  admin -> catalogo : cadastrarEquipamento(dados, administradorId)
  catalogo -> catalogo : validarDadosMinimos(dados)
  catalogo -> catalogo : identificarPendencias(dados)
  catalogo -> catalogo : verificarDuplicidade(dados)

  alt cadastro duplicado (A2 / RN-095)
    catalogo --> admin : cadastroExistente(equipamentoId)\n[prosseguir no UC-035]
  else novo equipamento
    create equipamento
    catalogo -> equipamento : criar(dados)

    alt dados mínimos completos (RN-068)
      catalogo -> equipamento : definirEstado(PUBLICADO)
    else dados mínimos pendentes (A1 / RN-068)
      catalogo -> equipamento : definirEstado(PENDENTE)
    end

    catalogo -> auditoria : registrarCriacao(administradorId, equipamentoId)
    auditoria --> catalogo : registroConfirmado()
    catalogo --> admin : cadastroConfirmado(equipamentoId, estado, pendencias)
  end
end

note over catalogo, auditoria
  Os nomes das operações são uma proposta porque o diagrama de classes v1
  ainda não declara métodos. A equipe deve confirmá-los e atualizar a #10
  para manter a rastreabilidade entre sequência, classes e código.
end note
@enduml
```
