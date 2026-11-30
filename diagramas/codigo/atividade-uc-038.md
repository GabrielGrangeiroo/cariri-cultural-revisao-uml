```text
%%{init: {"theme":"neutral","flowchart":{"curve":"basis","htmlLabels":true}}}%%
flowchart TD
    I((Início)) --> A1["Administrador: solicita acesso<br/>à área administrativa"]
    A1 --> S1["Sistema: solicita as credenciais"]
    S1 --> A2["Administrador: informa<br/>as credenciais"]
    A2 --> S2["Sistema: valida as credenciais"]
    S2 --> D1{"Credenciais<br/>válidas?"}

    D1 -- "Não" --> E1["E1 — Sistema informa que a autenticação<br/>não foi concluída e permite nova tentativa"]
    E1 --> S1

    D1 -- "Sim" --> S3["Sistema: verifica o estado da conta"]
    S3 --> D2{"Conta ativa?"}
    D2 -- "Não" --> E2["E2 — Sistema nega o acesso e orienta<br/>procurar o responsável pela plataforma"]
    E2 --> F1((Fim sem sessão))

    D2 -- "Sim" --> S4["Sistema: identifica o perfil administrativo<br/>e os locais vinculados"]
    S4 --> D3{"O perfil exige<br/>vínculo com local?"}
    D3 -- "Não" --> S5["Sistema: define as permissões<br/>do perfil administrativo"]
    D3 -- "Sim" --> D4{"Existe vínculo<br/>administrativo válido?"}
    D4 -- "Sim" --> S6["Sistema: define as permissões<br/>do perfil e do local vinculado"]
    D4 -- "Não" --> E3["E3 — Sistema nega o acesso e orienta<br/>procurar o administrador da plataforma"]

    S5 --> S7["Sistema: inicia a sessão<br/>com as permissões autorizadas"]
    S6 --> S7
    E3 --> F1
    S7 --> F2((Sessão iniciada))

    classDef actor fill:#ede9fe,stroke:#6d28d9,color:#2e1065,stroke-width:1.5px;
    classDef system fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:1.5px;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03,stroke-width:1.5px;
    classDef exception fill:#fee2e2,stroke:#dc2626,color:#450a0a,stroke-width:1.5px;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16,stroke-width:1.5px;

    class A1,A2 actor;
    class S1,S2,S3,S4,S5,S6,S7 system;
    class D1,D2,D3,D4 decision;
    class E1,E2,E3,F1 exception;
    class F2 success;
```
