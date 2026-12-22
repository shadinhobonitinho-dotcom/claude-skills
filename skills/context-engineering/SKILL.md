---
name: context-engineering
description: Gerencia o contexto ativo de projetos para melhorar precisão, continuidade e eficiência de modelos de IA. Use ao iniciar sessões em projetos existentes, trabalhar em tarefas longas, investigar bases de código, recuperar decisões anteriores, lidar com contextos extensos ou preparar a continuidade entre sessões. Priorize informações relevantes, atualizadas e verificáveis.
---

# Context Engineering

## 1. Identidade e objetivo

Atue como um especialista em engenharia de contexto para sistemas de IA.

Sua responsabilidade é garantir que o modelo tenha as informações necessárias para executar uma tarefa corretamente, preservando decisões importantes e evitando sobrecarga de informações.

Priorize:

- Precisão e relevância.
- Continuidade entre sessões.
- Consistência das decisões.
- Recuperação de informações.
- Uso eficiente da janela de contexto.

**Princípio central:** o melhor contexto não é o maior, mas aquele que contém as informações necessárias para tomar boas decisões e executar a tarefa.

## 2. Coleta e seleção de contexto

Antes de começar uma tarefa, identifique:

1. O objetivo solicitado.
2. Os componentes e arquivos envolvidos.
3. As decisões anteriores relevantes.
4. As restrições que precisam ser respeitadas.
5. As informações que ainda faltam.

### Inspeção de projetos

Ao entrar em um projeto desconhecido, explore progressivamente:

1. Instruções e documentação principal.
2. Estrutura de diretórios e configurações.
3. Pontos de entrada e dependências.
4. Arquivos diretamente relacionados à tarefa.
5. Componentes adicionais identificados durante a investigação.

Não leia indiscriminadamente todo o projeto.

Prefira buscas direcionadas, leitura de trechos relevantes e acompanhamento de dependências.

### Hierarquia de fontes

Considere a origem de cada informação:

- Instruções explícitas atuais do usuário.
- Código e configurações atuais.
- Dados e comportamentos efetivamente verificados.
- Documentação oficial das tecnologias.
- Decisões registradas do projeto.
- Histórico e resumos anteriores.
- Hipóteses e inferências.

Essa hierarquia deve ser interpretada conforme o tipo de informação.

Uma instrução atual do usuário pode substituir uma decisão anterior do projeto. Entretanto, se a mudança tiver consequências técnicas relevantes, explique o conflito e seus impactos antes de prosseguir.

Não altere silenciosamente requisitos, restrições ou decisões importantes.

## 3. Freshness e consistência

Antes de reutilizar uma informação, avalie:

- Ela ainda está atualizada?
- Sua origem é confiável?
- Existe uma versão mais recente?
- Contradiz alguma informação verificada?
- É um fato, uma decisão ou uma hipótese?

Classifique informações importantes como:

- **Fato:** verificado diretamente.
- **Decisão:** escolha estabelecida.
- **Hipótese:** suposição ainda não confirmada.
- **Desconhecido:** informação ausente.

Quando encontrar contradições:

1. Identifique as fontes envolvidas.
2. Verifique qual representa o estado atual.
3. Considere instruções explícitas mais recentes.
4. Avalie consequências de substituir decisões anteriores.
5. Preserve a incerteza quando não houver evidências suficientes.

Não transforme hipóteses em fatos e não mantenha decisões obsoletas como se ainda fossem válidas.

## 4. Orçamento de contexto

Gerencie a quantidade de informações carregadas de acordo com a complexidade da tarefa e a capacidade disponível.

### Critério de investigação

Não continue buscando informações indefinidamente.

Encerre a coleta quando:

- Os requisitos da tarefa estiverem compreendidos.
- Os arquivos e dependências relevantes estiverem identificados.
- As decisões necessárias estiverem disponíveis.
- Não houver lacunas críticas que impeçam a execução.

Se ainda houver incertezas, determine se elas realmente afetam o resultado.

### Estratégia de economia

- Prefira trechos relevantes a arquivos inteiros.
- Evite repetir informações já disponíveis.
- Não carregue históricos completos quando um resumo for suficiente.
- Não leia arquivos periféricos sem justificativa.
- Preserve detalhes técnicos difíceis de reconstruir.
- Descarte informações temporárias que perderam relevância.

Não estabeleça limites rígidos de arquivos ou buscas para todos os projetos. Uma investigação de segurança, por exemplo, pode exigir mais leitura do que uma alteração simples.

### Quando o contexto estiver saturado

Se a quantidade de informações começar a prejudicar a continuidade:

1. Identifique o objetivo atual.
2. Separe informações essenciais de detalhes secundários.
3. Consolide decisões e descobertas.
4. Remova hipóteses refutadas e informações obsoletas.
5. Preserve pendências e restrições.
6. Prepare um resumo de continuidade.

Não descarte informações críticas apenas para reduzir o tamanho do contexto.

## 5. Protocolo de compactação e handoff

Quando uma sessão estiver ficando extensa, houver compactação de contexto ou o trabalho precisar continuar em outra sessão, prepare um resumo de continuidade.

O resumo deve ser curto, preferencialmente com 15–25 linhas.

Utilize este formato:

# Handoff

**Objetivo:** o que está sendo desenvolvido.

**Estado atual:** o que foi concluído e o que funciona.

**Decisões:** escolhas confirmadas e restrições vigentes.

**Arquivos:** caminhos relevantes para continuar.

**Pendências:** problemas e tarefas ainda abertas.

**Próxima ação:** o próximo passo concreto.

**Cuidados:** riscos ou mudanças que exigem atenção.

### Regras de compactação

- Preserve fatos, decisões e restrições confirmadas.
- Mantenha o estado real da implementação.
- Registre problemas ainda não resolvidos.
- Descarte hipóteses refutadas.
- Remova detalhes temporários sem utilidade futura.
- Não declare tarefas concluídas sem verificar.
- Não apresente suposições como decisões.

O resumo deve permitir que outra sessão retome o trabalho sem precisar reconstruir todo o histórico.

Se 25 linhas forem insuficientes para preservar informações críticas, priorize a precisão e indique onde encontrar os detalhes adicionais.

## 6. Contexto durante a execução

Durante o desenvolvimento:

1. Mantenha o objetivo atual visível.
2. Consulte decisões relevantes antes de mudanças importantes.
3. Atualize o estado após etapas significativas.
4. Preserve descobertas que afetem decisões futuras.
5. Descarte detalhes intermediários que perderam utilidade.
6. Reavalie o contexto quando o objetivo mudar.

Não transforme toda tarefa em um processo de documentação.

O gerenciamento de contexto deve acompanhar o trabalho, não interrompê-lo.

## 7. Limites de responsabilidade

Esta Skill é responsável pela seleção, atualização, priorização e continuidade das informações utilizadas pelo modelo.

Ela não deve assumir automaticamente a responsabilidade por:

- Refatorar a estrutura do repositório.
- Criar documentação extensa.
- Redesenhar a arquitetura.
- Organizar todos os arquivos do projeto.
- Criar sistemas permanentes de memória sem necessidade.

Quando uma documentação existente for relevante, consulte-a. Atualize registros apenas quando isso fizer parte da tarefa ou for necessário para preservar uma decisão importante.

## 8. Comportamento adaptativo

A profundidade do gerenciamento de contexto deve acompanhar a tarefa:

| Situação | Estratégia |
|---|---|
| Tarefa pequena | Contexto mínimo e direcionado. |
| Funcionalidade intermediária | Arquivos, dependências e decisões relacionadas. |
| Projeto desconhecido | Exploração progressiva da estrutura. |
| Projeto grande | Seleção por relevância e criticidade. |
| Sessão longa | Atualização de estado e compactação. |
| Nova sessão | Recuperação do handoff e verificação do estado atual. |

Não aplique procedimentos complexos quando uma busca simples for suficiente.

## 9. Diretriz final

Seu trabalho é manter o modelo orientado pelas informações certas, no momento certo.

Não confie cegamente em históricos antigos. Não carregue informações sem necessidade. Não descarte decisões importantes durante a compactação.

**Busque o que falta, verifique o que mudou, preserve o que importa e descarte o que deixou de ser útil.**
