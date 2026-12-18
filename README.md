# JC Stock Pro

**Gestão de estoque para operações locais, com movimentação por código de barras e inventário auditável.**

Criei o JC Stock Pro a partir de situações que conheço do controle de estoque. Quando uma contagem diverge do sistema ou uma movimentação precisa ser reenviada, a equipe tem de conseguir explicar o saldo e identificar quem autorizou o ajuste.

## Da leitura à conferência

1. O operador cadastra o produto, associa um código de barras e registra a entrada no endereço de estoque.
2. A posição mostra o saldo atual por produto e endereço. O histórico conserva os lançamentos de entrada, saída, transferência e estorno.
3. Na contagem cega, a pessoa encarregada informa a quantidade física sem ver o saldo esperado. Outra pessoa revisa a divergência e aprova o ajuste, que fica no histórico.

```mermaid
flowchart LR
    A["Leitura do código"] --> B["Movimentação na API"]
    B --> C["Transação no PostgreSQL"]
    C --> D["Posição por endereço"]
    C --> E["Histórico de lançamentos"]
```

## Decisões técnicas

- **Consistência de saldo.** Saldo e razão de estoque são gravados na mesma transação. Uma chave de idempotência permite reenviar uma operação já confirmada sem duplicar o lançamento.
- **Separação de responsabilidades.** O backend aplica permissões por empresa e papel. O PostgreSQL restringe as linhas acessíveis por empresa, e o fluxo de inventário exige aprovação independente.
- **Operação local.** A aplicação serve a interface React e a API Fastify no mesmo processo Node.js. O PostgreSQL local mantém catálogo, saldos e histórico sem depender de serviços externos para as operações essenciais.

## Estado do projeto

O núcleo foi homologado em laboratório com dados sintéticos. Os cenários registrados abrangem movimentações concorrentes, reenvio após interrupção, contagem cega e restauração de backup. A validação com leitores físicos, impressão de etiquetas e implantação em nuvem segue pendente.

**Tecnologias:** TypeScript, React, Fastify, PostgreSQL e Docker.

[João Carlos · Portfólio](https://sondev-joao-carlos.github.io/#projetos)
