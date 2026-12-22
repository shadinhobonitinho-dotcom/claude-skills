# Claude Skills

> Skills em português que fazem o Claude pensar antes de agir.

Uma **skill** é um arquivo de instruções que ensina o Claude a fazer um tipo de trabalho seguindo um método. Ele carrega a skill sozinho quando o assunto aparece, ou quando você chama pelo nome.

As skills deste pacote partem da mesma ideia: separar fato de hipótese, preferir o caminho mais simples e terminar com uma recomendação clara.

## As skills

| Skill | Pergunta que ela responde |
|---|---|
| [`software-architect`](skills/software-architect/SKILL.md) | **Como** construir isso? |
| [`scenario-engine`](skills/scenario-engine/SKILL.md) | **Vale a pena** seguir por aqui? |
| [`code-auditor`](skills/code-auditor/SKILL.md) | O que está **errado** neste código? |
| [`weakness-hunter`](skills/weakness-hunter/SKILL.md) | Como alguém poderia **quebrar** isso? |
| [`context-engineering`](skills/context-engineering/SKILL.md) | **O que o Claude precisa saber** para continuar? |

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

### code-auditor

Audita código em busca de bugs, falhas de segurança, lentidão e problemas de manutenção. Só analisa: não mexe nos arquivos, a menos que você peça.

- Separa o que é confirmado, provável, possível ou só uma melhoria
- Ajusta a profundidade em 3 níveis: revisão pontual, funcionalidade ou projeto inteiro
- Dá prioridade a cada problema e explica o impacto e a correção
- Se não achar nada relevante, diz isso em vez de inventar defeito

```
Use o code-auditor no sistema de login antes de eu publicar.
```

### context-engineering

Cuida do que o Claude lê e lembra em projetos longos: busca o que importa, confere se ainda vale e deixa o trabalho pronto para continuar em outra sessão.

- Separa fato, decisão, hipótese e o que ainda não se sabe
- Lê só o necessário, em vez do projeto inteiro, o que economiza tokens
- Avisa quando um pedido novo contradiz uma decisão antiga
- Fecha sessões longas com um resumo curto de continuidade (handoff)

```
Use o context-engineering para preparar um handoff
e continuar este projeto em outra conversa.
```

### weakness-hunter

Procura como um software pode ser quebrado ou burlado: segurança, regras de negócio e reação a falhas. É para sistemas seus ou que você tem autorização para testar.

- Caça as suposições do código ("isso nunca vai acontecer") e testa se existe proteção de verdade
- Investiga como falhas pequenas podem se combinar em uma grande
- Separa o que é confirmado, provável e hipótese, e lista o que não foi testado
- Tem critério de parada: não inventa vulnerabilidade para encher relatório

```
Use o weakness-hunter no meu app, no ambiente local:
dá para um jogador editar a ficha de outro?
```

### Usando todas juntas

Primeiro o `scenario-engine`, para decidir se o projeto merece seu tempo. Depois o `software-architect`, para decidir como construir. Com o código pronto, o `code-auditor`, para achar o que está errado, e o `weakness-hunter`, para tentar quebrar o que parece certo antes de publicar. O `context-engineering` acompanha o caminho todo, principalmente ao trocar de sessão.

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

## Adicionar uma skill nova

São 4 passos curtos, com um modelo pronto para copiar: [ADICIONAR-SKILL.md](ADICIONAR-SKILL.md).

## Limites

São ferramentas de apoio, não garantia de resultado. Confira as recomendações antes de decisões difíceis de desfazer.

## Licença

[MIT](LICENSE)
