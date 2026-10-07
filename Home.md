> Esta wiki espelha [`docs/`](https://github.com/zapmizer/embed/tree/main/docs) da `main`. Ao fixar uma tag no app, leia `docs/` dessa tag: é a doc que acompanha o código que você instalou.

# Documentação do @zapmizer/embed

1. [Começando](Começando): instalação, módulos e o primeiro iframe.
2. [Backend: o endpoint de sessão](Backend-o-endpoint-de-sessão): o contrato que o servidor do app cumpre, com exemplos em Laravel e em JavaScript puro.
3. [Conversa](Conversa): `createConversation`, altura, tema e `message_sent`.
4. [Caixa de entrada](Caixa-de-entrada): `createInbox` numa página sem SPA, keepalive e retomada.
5. [Caixa em SPA](Caixa-em-SPA-host-persistente): `createInboxHost`, o host persistente que sobrevive à navegação.
6. [Vue](Vue): `EmbedConversation`, `useInboxHost` e `useInboxSlot`.
7. [Logout e multi-aba](Logout-e-multi-aba): `endEmbeds`, `listenToLogout` e a caixa disputada entre abas.
8. [Estados e erros](Estados-e-erros): `EmbedState`, e a tabela de código, ação e texto padrão.
9. [Testes no app](Testes-no-app): como testar a integração sem o Zapmizer no ar.

Exemplos completos ficam em [`examples/`](https://github.com/zapmizer/embed/tree/main/examples).
