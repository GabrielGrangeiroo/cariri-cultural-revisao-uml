```text
@startuml
title SEQ08 — Consultar perfil do local (UC-006)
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

actor Visitante as visitante
participant CatalogoRegional as catalogo
participant AbcLocal as local
participant HorarioFuncionamento as horario
participant Imagem as imagem

visitante -> catalogo : consultarPerfil(localId, dataHora)
catalogo -> local : localizar(localId)
local --> catalogo : local
catalogo -> local : atendeCondicoesPublicacao()

alt cadastro não publicável (E1 / RN-068)
  local --> catalogo : falso
  catalogo --> visitante : perfilIndisponivel()
else cadastro publicável
  local --> catalogo : verdadeiro
  catalogo -> local : identificarProcedencia()
  local --> catalogo : fonteEDataVerificacao
  catalogo -> local : obterDadosConsolidados()
  local -> horario : calcularStatus(dataHora)
  horario --> local : statusAtual\n[considera horário excepcional (A1)]
  local -> imagem : listarDisponiveis()
  imagem --> local : midiasDisponiveis
  local --> catalogo : perfilConsolidado
  catalogo --> visitante : exibirPerfil(perfilConsolidado)
end

note over catalogo, local
  A identificação da procedência foi mantida como operação interna.
  A equipe deve confirmar se UC-071 continuará como caso de uso independente.
end note

note over catalogo, imagem
  Falha de uma mídia não impede a exibição das demais mídias
  e do conteúdo textual (E3). A2 e A3 começam após o fluxo principal.
end note

note over catalogo, local
  Os nomes das operações são uma proposta porque o diagrama de classes v1
  ainda não declara métodos. A equipe deve confirmá-los e atualizar a #10.
end note
@enduml
```
