~~~text
@startuml
title SEQ04 — Editar oferta (UC-045)
caption Autor: Neto | Revisor: Alan | Operações alinhadas ao diagrama de classes v1

skinparam shadowing false
skinparam sequence {
  ParticipantBackgroundColor #F8FAFC
  ParticipantBorderColor #334155
  LifeLineBorderColor #64748B
  ArrowColor #334155
  GroupBorderColor #64748B
  GroupBackgroundColor #F8FAFC
}

actor "Administrador do estabelecimento" as admin
participant Sessao as sessao
participant AdministradorEstabelecimento as administrador
participant Oferta as oferta
participant RegistroAuditoria as auditoria

admin -> sessao : findOneValidByToken(token)

alt sessão inválida ou expirada
  sessao --> admin : sessaoInvalida()
else sessão autorizada
  sessao --> admin : sessao(administradorId)
  admin -> administrador : can(EDITAR_OFERTA, ofertaId)

  alt oferta fora do escopo (E1 / RN-066)
    administrador --> admin : operacaoNegada()
  else oferta autorizada
    administrador --> admin : operacaoAutorizada()
    admin -> oferta : findOneById(ofertaId)
    oferta --> admin : ofertaAtual
    admin -> oferta : update(ofertaId, dados)

    alt dados inválidos ou incompletos (E2)
      oferta --> admin : dadosInvalidos(campos)
    else dados válidos
      oferta -> oferta : updateVisibility()

      alt estabelecimento inativo (A1 / RN-071)
        oferta --> admin : ofertaAtualizada(PENDENTE)
      else estabelecimento ativo
        oferta --> admin : ofertaAtualizada(estado)
      end

      alt falha ao salvar (E3)
        oferta --> admin : atualizacaoFalhou()
      else alteração salva
        oferta -> auditoria : create(administradorId, EDICAO,\n"Oferta", ofertaId, conteudoAnterior)
        auditoria --> oferta : registroConfirmado()
        oferta --> admin : atualizacaoConfirmada(ofertaId, estado)
      end
    end
  end
end

note over administrador, auditoria
  Sessao.findOneValidByToken, can, Oferta.findOneById, Oferta.update,
  Oferta.updateVisibility e RegistroAuditoria.create constam no
  diagrama de classes v1 e na matriz de operações de SEQ04.
end note
@enduml
~~~
