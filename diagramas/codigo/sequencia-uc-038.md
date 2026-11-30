```text
%%{init: {"theme":"neutral","themeVariables":{"fontFamily":"Arial","fontSize":"18px"},"sequence":{"useMaxWidth":true,"wrap":false,"mirrorActors":false,"actorMargin":75,"width":190,"height":65,"messageMargin":42,"noteMargin":12}}}%%
sequenceDiagram
    actor ADM as Administrador
    participant UI as Tela de login
    participant AUT as Serviço de autenticação
    participant REP as Repositório de administradores
    participant SES as Sessao

    ADM->>UI: Solicitar acesso administrativo
    UI-->>ADM: Solicitar credenciais
    ADM->>UI: Informar e-mail e senha
    UI->>AUT: Autenticar credenciais
    AUT->>REP: Consultar conta por e-mail
    REP-->>AUT: Conta, perfil e vínculos
    AUT->>AUT: Validar senha

    alt Credenciais inválidas
        AUT-->>UI: Autenticação recusada
        UI-->>ADM: Informar erro e permitir nova tentativa
    else Credenciais válidas
        AUT->>AUT: Verificar estado da conta

        alt Conta inativa
            AUT-->>UI: Acesso negado
            UI-->>ADM: Orientar contato com a plataforma
        else Conta ativa
            AUT->>AUT: Verificar vínculo quando exigido

            alt Administrador de local sem vínculo
                AUT-->>UI: Negar acesso por ausência de vínculo
                UI-->>ADM: Orientar contato com a plataforma
            else Plataforma ou vínculo válido
                AUT->>AUT: Definir permissões autorizadas
                AUT->>SES: Criar sessão autorizada
                SES-->>AUT: Sessão criada
                AUT-->>UI: Autenticação concluída
                UI-->>ADM: Liberar área administrativa
            end
        end
    end
```
