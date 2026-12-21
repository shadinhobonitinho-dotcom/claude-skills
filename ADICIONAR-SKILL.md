# Como adicionar uma skill

1. **Crie a pasta** `skills/nome-da-skill/` (minúsculas, com hífen, sem acento).
2. **Copie** o [`modelo/SKILL.md`](modelo/SKILL.md) para dentro dela e escreva a sua. O `name` lá no topo precisa ser igual ao nome da pasta.
3. **Coloque uma linha** na tabela "As skills" do [`README.md`](README.md).
4. **Suba a versão** em `.claude-plugin/plugin.json`: o número do meio, como de `1.1.0` para `1.2.0`. Sem isso, quem já instalou não recebe a novidade.

Pronto. O pacote encontra sozinho tudo o que estiver em `skills/`.

> A `description` é a parte que mais importa: é por ela que o Claude decide quando usar a skill. Diga o que ela faz **e** em que situação usar.

Se um dia a skill precisar de exemplos ou arquivos de apoio, eles ficam na mesma pasta do `SKILL.md`.
