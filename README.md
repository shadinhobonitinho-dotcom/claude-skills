# Claude Skills

> Skills em português que fazem o Claude pensar antes de agir.

Uma **skill** é um arquivo de instruções que ensina o Claude a fazer um tipo de trabalho seguindo um método. Ele carrega a skill sozinho quando o assunto aparece, ou quando você chama pelo nome.

As skills deste pacote partem da mesma ideia: separar fato de hipótese, preferir o caminho mais simples e terminar com uma recomendação clara.

## As skills

| Skill | Pergunta que ela responde |
|---|---|
| [`software-architect`](skills/software-architect/SKILL.md) | **Como** construir isso? |
| [`scenario-engine`](skills/scenario-engine/SKILL.md) | **Vale a pena** seguir por aqui? |

### software-architect

Projeta, analisa e revisa a arquitetura de um software: quais partes ele tem, o que cada uma faz e como conversam entre si.

- Ajusta a profundidade ao tamanho do projeto, em 3 níveis (simples, intermediário e complexo)
- Investiga o que já existe antes de propor mudanças
- Compara alternativas e justifica a escolha, com a principal limitação dela
- Só adiciona tecnologia quando existe um problema concreto para ela resolver

```
Use o software-architect para planejar um app de fichas de RPG
com login e sincronização entre jogadores.
```

### scenario-engine

Analisa decisões por cenários: o que pode acontecer, o que mais ameaça o objetivo e qual é a melhor próxima jogada. Termina sempre com uma posição: **manter**, **aprimorar**, **reposicionar** ou **interromper**.

- Tem 4 modos: rápida, completa, profunda e reavaliação
- Tenta derrubar a própria conclusão antes de recomendar
- Diz o que faria a recomendação mudar

```
Use o scenario-engine em modo rápido: vale continuar meu projeto X
ou começar outro?
```

### Usando as duas juntas

Primeiro o `scenario-engine`, para decidir se o projeto merece seu tempo. Depois o `software-architect`, para decidir como construir.

## Instalação

### Claude Code: o pacote inteiro

Digite dentro do Claude Code, uma linha de cada vez:

```
/plugin marketplace add shadinhobonitinho-dotcom/claude-skills
/plugin install shadinho-skills@shadinho
```

### Claude Code: só uma skill

Copie a pasta da skill, de dentro de `skills/`, para:

```
~/.claude/skills/
```

No Windows, `~` é a sua pasta de usuário (ex.: `C:\Users\SeuNome\.claude\skills\software-architect\SKILL.md`).

### Claude no site e no app

Baixe o `SKILL.md` da skill que você quer e envie pela área de Skills, nas configurações do Claude.

## Limites

São ferramentas de apoio, não garantia de resultado. Confira as recomendações antes de decisões difíceis de desfazer.

## Licença

[MIT](LICENSE)
