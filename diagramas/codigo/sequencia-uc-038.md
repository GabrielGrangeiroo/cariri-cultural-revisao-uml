~~~text
@startuml
title SEQ03 — Autenticar administrador (UC-038)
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

actor Administrador as admin
participant AbcAdministrador as administrador
participant Sessao as sessao

admin -> administrador : getAuthenticated(email, senha)

alt credenciais inválidas (E1)
  administrador --> admin : autenticacaoNegada()
else credenciais válidas
  administrador -> administrador : verificarContaAtiva()

  alt conta inativa (E2)
    administrador --> admin : acessoNegado(CONTA_INATIVA)
  else conta ativa
    administrador -> administrador : can(ACESSAR_AREA_ADMINISTRATIVA, recurso)

    alt vínculo obrigatório ausente (E3)
      administrador --> admin : acessoNegado(VINCULO_AUSENTE)
    else acesso autorizado
      administrador -> sessao : create(administradorId)
      sessao --> administrador : sessao(token, expiraEm)
      administrador --> admin : autenticacaoConfirmada(sessao, permissoes)
    end
  end
end

note over administrador, sessao
  getAuthenticated, can e Sessao.create constam no diagrama de classes v1.
  verificarContaAtiva e os retornos devem ser confirmados na call e na #10.
end note
@enduml
~~~
