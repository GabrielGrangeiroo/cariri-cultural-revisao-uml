```text
%%{init: {"theme":"neutral","themeVariables":{"fontFamily":"Arial","fontSize":"18px"},"sequence":{"useMaxWidth":true,"wrap":true,"mirrorActors":false,"actorMargin":65,"width":185,"height":65,"messageMargin":38,"noteMargin":12}}}%%
sequenceDiagram
    actor ADM as Admin. do estabelecimento
    participant UI as Tela de ofertas
    participant CTRL as Controle de ofertas
    participant REP as Repositório
    participant AUD as Auditoria

    ADM->>UI: Acessar gerenciamento
    UI->>CTRL: Confirmar sessão pelo UC-038
    CTRL-->>UI: Situação da sessão

    break Sessão não autorizada
        UI-->>ADM: Informar falha de autenticação
    end

    CTRL->>REP: Listar ofertas autorizadas
    REP-->>CTRL: Lista de ofertas
    CTRL-->>UI: Exibir ofertas
    UI-->>ADM: Apresentar lista

    ADM->>UI: Selecionar oferta
    UI->>CTRL: Consultar oferta
    CTRL->>REP: Buscar oferta
    REP-->>CTRL: Oferta e vínculo
    CTRL->>CTRL: Verificar escopo

    break Oferta inexistente ou não autorizada
        CTRL-->>UI: Negar edição
        UI-->>ADM: Informar operação não permitida
    end

    CTRL-->>UI: Enviar dados atuais
    UI-->>ADM: Exibir formulário
    ADM->>UI: Alterar dados

    alt Edição cancelada
        UI-->>ADM: Encerrar sem alterações
    else Edição confirmada
        UI->>CTRL: Salvar novos dados
        CTRL->>CTRL: Preservar estado anterior
        CTRL->>CTRL: Validar alterações e dados mínimos

        break Dados inválidos
            CTRL-->>UI: Informar campos incorretos
            UI-->>ADM: Solicitar correção
        end

        opt Estabelecimento inativo
            CTRL->>CTRL: Definir estado PENDENTE
        end

        CTRL->>AUD: Preparar registro da edição
        AUD-->>CTRL: Registro de auditoria
        CTRL->>REP: Salvar oferta e auditoria
        REP-->>CTRL: Resultado da persistência

        alt Falha ao salvar
            CTRL-->>UI: Manter dados anteriores
            UI-->>ADM: Informar falha e permitir nova tentativa
        else Alteração salva
            CTRL-->>UI: Confirmar edição
            UI-->>ADM: Informar atualização concluída
        end
    end
```
