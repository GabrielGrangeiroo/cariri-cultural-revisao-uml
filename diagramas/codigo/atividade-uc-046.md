```text
%%{init: {"theme":"neutral","flowchart":{"curve":"basis","htmlLabels":true}}}%%
flowchart TD
    I((Início)) --> A1["Administrador: solicita o<br/>gerenciamento de ofertas"]
    A1 --> S1["Sistema: executa UC-038<br/>para autenticar o administrador"]
    S1 --> D1{"Autenticação<br/>concluída?"}
    D1 -- "Não" --> F0((Fim sem alteração))

    D1 -- "Sim" --> S2["Sistema: lista as ofertas<br/>do escopo autorizado"]
    S2 --> A2["Administrador: seleciona uma oferta ativa<br/>e solicita sua remoção"]
    A2 --> S3["Sistema: verifica a existência,<br/>o estado e o escopo da oferta"]
    S3 --> D2{"Oferta existe<br/>e está ativa?"}
    D2 -- "Não" --> E2["E2 — Sistema informa que a operação<br/>não pode ser concluída"]
    E2 --> F0

    D2 -- "Sim" --> D3{"Oferta pertence<br/>ao escopo?"}
    D3 -- "Não" --> E1["E1 — Sistema nega a remoção"]
    E1 --> F0

    D3 -- "Sim" --> S4["Sistema: solicita a confirmação<br/>da remoção"]
    S4 --> D4{"Administrador<br/>confirma?"}
    D4 -- "Não" --> ALT1["A1 — Sistema mantém a oferta<br/>sem alterações"]
    ALT1 --> F0

    D4 -- "Sim" --> S5["Sistema: tenta marcar a oferta como inativa,<br/>retirá-la da exibição pública e registrar a auditoria"]
    S5 --> D5{"Inativação e auditoria<br/>registradas?"}
    D5 -- "Não" --> E3["E3 — Sistema restaura o estado anterior,<br/>informa a falha e permite nova tentativa"]
    E3 --> D6{"Tentar<br/>novamente?"}
    D6 -- "Sim" --> S5
    D6 -- "Não" --> F0

    D5 -- "Sim" --> S6["Sistema: preserva o conteúdo anterior<br/>e a autoria da operação"]
    S6 --> F1((Oferta inativada))

    RN73["RN-073 — A expiração automática é um<br/>comportamento independente deste fluxo"]
    RN73 -. "não inicia UC-046" .-> I

    classDef actor fill:#ede9fe,stroke:#6d28d9,color:#2e1065,stroke-width:1.5px;
    classDef system fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:1.5px;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03,stroke-width:1.5px;
    classDef exception fill:#fee2e2,stroke:#dc2626,color:#450a0a,stroke-width:1.5px;
    classDef alternative fill:#fef9c3,stroke:#ca8a04,color:#422006,stroke-width:1.5px;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16,stroke-width:1.5px;
    classDef note fill:#f3f4f6,stroke:#6b7280,color:#111827,stroke-dasharray:5 5;

    class A1,A2 actor;
    class S1,S2,S3,S4,S5,S6 system;
    class D1,D2,D3,D4,D5,D6 decision;
    class E1,E2,E3,F0 exception;
    class ALT1 alternative;
    class F1 success;
    class RN73 note;
```
