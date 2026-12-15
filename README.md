# Configuração de novos repositórios da Genialogic

## Ativar o Code Review do Codex Connector

1. Abra as [configurações de Revisão de código do Codex](https://chatgpt.com/settings/code-review).
2. Selecione **GitHub** e procure por `Genialogic/<nome-do-repositório>`.
3. Abra o repositório e, em **Configurações compartilhadas do repositório**, localize a seção **Revisar código**.
4. Ligue **Revisão automática**, selecione **Todos os PRs** em **Revisar** e escolha **A cada push** em **Gatilho**.
5. Confirme que as três opções ficaram salvas. Repita a configuração para cada novo repositório.

Para validar, abra um PR pronto para revisão e aguarde o campo **Code Review** do resumo do Codex mostrar **PR opened**. Envie outro commit ao mesmo PR e confira se o resumo mostra **New commits** com o novo SHA. Os dois reviews devem rodar sem `@codex review`.

A seção **Revisar vulnerabilidades de segurança** controla o Security Review separadamente.
