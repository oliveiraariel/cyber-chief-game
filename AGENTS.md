# Como trabalhar no Cyber Chief Game

Este guia vale para todo o repositório. Ele orienta novos chats, o OpenClaw e outros assistentes. O [documento de continuidade](CONTINUIDADE.md) registra o estado mais recente do trabalho.

## Ao retomar

1. Leia este guia e [CONTINUIDADE.md](CONTINUIDADE.md) na revisão em que vai trabalhar. Confira a última alteração publicada e eventuais mudanças locais para evitar sobrescrever trabalho em andamento.
2. Na primeira sessão, conheça a [proposta](README.md) e o [documento de design do jogo](docs/game-design.md). Para retomar a narrativa, releia o fim da [abertura](docs/game-design.md#abertura) e a [exploração livre](docs/game-design.md#exploração-livre).
3. Consulte o documento específico da tarefa. A [direção visual](docs/direcao-visual.md) orienta arte e interação. O [catálogo de problemas](docs/problemas-e-solucoes.md) contém situações candidatas. As [propostas de aplicação](docs/aplicacoes.md) preservam alternativas de serviço.
4. Se o pedido for apenas retomar, resuma em poucas linhas a fase, o ponto exato da história, as decisões abertas e o próximo assunto possível. Aguarde a escolha do idealizador. Se ele já indicou a tarefa, siga com ela sem pedir nova autorização para o que já foi autorizado.

Se houver divergência, confira os documentos específicos e o histórico do Git. Uma decisão nova e explícita do idealizador pode mudar a anterior. Registre essa mudança nos arquivos afetados. Pergunte apenas quando a ambiguidade afetar o resultado e o contexto não permitir resolvê-la.

## Como colaborar

- Escreva em português do Brasil. Trabalhe em pequenos trechos e apresente primeiro a experiência de quem joga. Explique a técnica em palavras comuns, usando exemplos do próprio jogo.
- O idealizador conduz a história e decide as escolhas criativas. Ao encontrar **`(...)`** na construção do roteiro, pare a narrativa naquele ponto. Responda às perguntas que acompanham a pausa e aguarde a continuação. Não preencha a lacuna por conta própria.
- Diferencie **decisão aprovada**, **proposta em avaliação** e **questão em aberto**. Ao sugerir opções, explique as consequências e mantenha as alternativas relevantes até a escolha. Exemplos de falas, preços e incidentes não determinam sozinhos o roteiro.
- Construa primeiro o jogo em texto. A implementação começa quando o idealizador a autorizar. Uma solicitação de documentação não escolhe motor, linguagem ou plataforma de desenvolvimento. A tecnologia da empresa fictícia é um assunto separado.
- Respeite o formato pedido. Para discutir uma ideia, use a conversa. Para registrar decisões no projeto, prefira os documentos Markdown existentes. Evite duplicar o mesmo conteúdo em arquivos paralelos.

## Ao escrever uma cena ou ocorrência

Para uma cena, identifique o lugar, quem está presente, o que se vê, o que o jogador faz, as falas e o estado em que o controle volta para ele. Preserve o ponto de parada. Use personagens, mapas e arte originais.

Para uma ocorrência, comece por um sinal no mundo. Mostre uma pista ao examinar o objeto, depois um balão de percepção da protagonista, sozinha ou em conversa. Apresente a ação mais provável e deixe a escolha com o jogador. Limite a ocorrência a **uma, duas ou no máximo três soluções pertinentes**. Se a primeira resolver, encerre. Se falhar, mostre o que mudou antes de sugerir a próxima.

Dê espaço para explorar e descansar. Deixe o aprofundamento técnico disponível sob demanda. Antes de uma compra ou interrupção, comunique custo, efeito no atendimento e alternativas viáveis. Ao final, mostre como conferir o resultado e se a melhora foi temporária.

## Como manter a continuidade

1. Atualize o documento do assunto a cada mudança relevante. Preserve os identificadores dos casos e os trechos aprovados que não foram afetados.
2. No mesmo conjunto de alterações, revise [CONTINUIDADE.md](CONTINUIDADE.md). Atualize o resumo inicial, o ponto de parada, as pendências e a última sessão. Registre a data, o que mudou, por quê e o que falta. Mantenha o histórico curto. O Git guarda os detalhes.
3. Atualize este guia quando mudar a forma de trabalhar. Ajuste o [README](README.md) se mudarem a visão geral, a navegação ou a versão do design. Uma revisão de organização não exige nova versão do jogo.
4. Ao encerrar uma sessão relevante, confira se outro chat conseguiria continuar sem a conversa anterior. Se uma proposta ainda aguarda decisão, marque-a como tal. Uma sessão só de consulta pode terminar sem alterações.
5. Revise o conjunto de mudanças, os links e a coerência entre documentos. Mantenha dados pessoais, conversas privadas, credenciais e capturas de referência privadas fora do repositório público.
6. Quando a publicação estiver autorizada, agrupe as alterações relacionadas em um commit descritivo, publique sem sobrescrever mudanças alheias e confira o resultado no GitHub. Informe os arquivos, o commit e o que continua em aberto. Se algo ficar apenas na conversa ou localmente, deixe isso claro.
