```text
%%{init: {"theme":"neutral","flowchart":{"curve":"basis","htmlLabels":true}}}%%
flowchart TD
    I((Início)) --> A1["Administrador: solicita o<br/>gerenciamento de ofertas"]
    A1 --> S1["Sistema: executa UC-038<br/>para autenticar o administrador"]
    S1 --> D1{"Autenticação<br/>concluída?"}
    D1 -- "Não" --> F0((Fim sem alteração))

    D1 -- "Sim" --> S2["Sistema: lista as ofertas<br/>do escopo autorizado"]
    S2 --> A2["Administrador: seleciona uma oferta"]
    A2 --> S3["Sistema: verifica o vínculo da oferta<br/>com o estabelecimento administrado"]
    S3 --> D2{"Oferta pertence<br/>ao escopo?"}
    D2 -- "Não" --> E1["E1 — Sistema nega a edição"]
    E1 --> F0

    D2 -- "Sim" --> S4["Sistema: apresenta os dados atuais"]
    S4 --> A3["Administrador: altera os dados"]
    A3 --> D3{"Confirmar<br/>a edição?"}
    D3 -- "Não" --> ALT2["A2 — Sistema encerra o fluxo<br/>sem alterar a oferta"]
    ALT2 --> F0

    D3 -- "Sim" --> S5["Sistema: valida os dados informados<br/>e os dados mínimos da oferta"]
    S5 --> D4{"Dados válidos<br/>e completos?"}
    D4 -- "Não" --> E2["E2 — Sistema identifica os campos<br/>que precisam de correção"]
    E2 --> A3

    D4 -- "Sim" --> D5{"Estabelecimento<br/>vinculado está ativo?"}
    D5 -- "Sim" --> S6["Sistema: prepara a oferta<br/>com visibilidade permitida"]
    D5 -- "Não" --> ALT1["A1 — Sistema mantém a oferta no estado PENDENTE<br/>e informa a dependência de vínculo válido"]
    S6 --> S7["Sistema: tenta salvar a alteração"]
    ALT1 --> S7

    S7 --> D6{"Salvamento<br/>concluído?"}
    D6 -- "Não" --> E3["E3 — Sistema mantém os dados anteriores,<br/>informa a falha e permite nova tentativa"]
    E3 --> D7{"Tentar<br/>novamente?"}
    D7 -- "Sim" --> S7
    D7 -- "Não" --> F0

    D6 -- "Sim" --> S8["Sistema: preserva o conteúdo anterior<br/>e registra a auditoria"]
    S8 --> F1((Oferta atualizada))

    classDef actor fill:#ede9fe,stroke:#6d28d9,color:#2e1065,stroke-width:1.5px;
    classDef system fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:1.5px;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#451a03,stroke-width:1.5px;
    classDef exception fill:#fee2e2,stroke:#dc2626,color:#450a0a,stroke-width:1.5px;
    classDef alternative fill:#fef9c3,stroke:#ca8a04,color:#422006,stroke-width:1.5px;
    classDef success fill:#dcfce7,stroke:#16a34a,color:#052e16,stroke-width:1.5px;

    class A1,A2,A3 actor;
    class S1,S2,S3,S4,S5,S6,S7,S8 system;
    class D1,D2,D3,D4,D5,D6,D7 decision;
    class E1,E2,E3 exception;
    class ALT1,ALT2 alternative;
    class F0 exception;
    class F1 success;
```
