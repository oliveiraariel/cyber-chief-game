# Cyber Chief Game

**Um jogo educativo de gestão de TI para quem quer aprender a tomar decisões de infraestrutura.**

> A aplicação ficou lenta. A diretoria quer comprar outro servidor. Que informação faria você aprovar ou recusar a compra?

Em *Cyber Chief Game*, você assume o cargo de **CTO (Chief Technology Officer)**, a pessoa responsável pela direção de tecnologia de uma empresa que acaba de nascer. A equipe é pequena, o orçamento é limitado e o primeiro servidor fica na própria empresa. Pela internet, os clientes já dependem da aplicação que ele hospeda.

**Fase de concepção** · Registro inicial de 30 de dezembro de 2026. O jogo ainda não possui versão jogável.

## Por que criar este jogo?

Quem estuda Redes de Computadores, Ciência da Computação, Banco de Dados ou Gestão de TI costuma conhecer em momentos diferentes o funcionamento de uma rede, de uma consulta SQL e de um servidor. Na prática, uma única reclamação pode exigir que se investiguem os três.

O objetivo é dar a estudantes e entusiastas um espaço para experimentar soluções, observar consequências e aprender a justificar uma decisão técnica. Ao final de um desafio, o jogador deve conseguir explicar **o que aconteceu, por que escolheu aquela intervenção, quanto ela custa e como verificou se funcionou**.

## A experiência do jogador

A proposta é um RPG de gestão com visão de cima (*top-down*), inspirado na exploração dos RPGs clássicos de portátil. O jogador cria seu personagem, escolhe seu nome e sua aparência e participa da primeira reunião entre os sócios e gestores da empresa, provisoriamente chamada **SecretWare**.

A empresa começa com uma aplicação acessível pela internet. O servidor web, a aplicação e o banco de dados dividem os recursos de uma única máquina local. Conforme o negócio cresce, o jogador decide quando otimizar o que já existe, ampliar a estrutura ou contratar serviços de nuvem.

Reuniões, comunicados e conversas com personagens apresentam novas demandas, falhas e sinais de riscos que ainda podem ser evitados. O ritmo dá tempo para investigar e comparar alternativas. Quem quiser ajuda poderá pedir dicas graduais, da primeira pista à comparação das vantagens e limitações de cada solução.

## Uma decisão na prática

Considere a reclamação de lentidão da abertura. A mesma queixa pode levar a decisões bem diferentes.

| O que o jogador descobre | Uma intervenção possível | Como avaliar o resultado |
| --- | --- | --- |
| A lentidão coincide com o envio de arquivos de uma filial. | Mudar o horário da transferência antes de contratar mais banda. | Conferir se a filial voltou a operar normalmente e se os arquivos chegaram no prazo. |
| Só a busca de registros antigos demora. | Examinar a consulta e testar um índice no banco de dados. | Comparar a busca antes e depois e medir o impacto nas gravações. |
| A demanda aumentou de forma permanente e a aplicação usa toda a CPU disponível. | Comparar uma máquina mais potente com a distribuição da carga entre servidores. | Repetir o teste com a demanda prevista e verificar se o banco ainda tem capacidade. |

Esses exemplos ilustram a mecânica proposta. Cada escolha compromete parte do orçamento, ocupa tempo e pode introduzir novas dependências. Uma segunda máquina pode aliviar o processamento e, ao mesmo tempo, aumentar a disputa por conexões com o banco de dados.

## O que o jogador poderá aprender

- **Redes e servidores.** Distinguir problemas de conectividade, processamento, memória e armazenamento.
- **Aplicações e dados.** Investigar consultas lentas, concorrência, cache, filas e dependências externas.
- **Escalabilidade e disponibilidade.** Dimensionar recursos, distribuir carga e testar como o serviço se comporta quando um componente falha.
- **Operação e segurança cibernética.** Interpretar métricas, proteger acessos, identificar riscos, mitigar incidentes e verificar a recuperação dos dados.
- **Publicação e evolução da infraestrutura.** Avaliar quando usar contêineres, automação e serviços de nuvem.
- **Gestão de recursos.** Comparar o investimento inicial, as despesas recorrentes, o esforço técnico e o prejuízo de uma interrupção.

A prioridade inicial é explorar redes, escalabilidade e disponibilidade, com segurança e proteção dos dados desde o começo. A complexidade cresce à medida que surgem motivos concretos para aprender novos conceitos.

## Qual serviço a empresa oferece?

A finalidade da aplicação é uma das principais decisões criativas em aberto. Ela determinará quem depende do serviço, por que ele precisa estar disponível e como o jogador perceberá as consequências de uma falha.

O [catálogo das dez propostas de aplicação](docs/aplicacoes.md) preserva as ideias originais, dos armários inteligentes à comunicação entre realidades paralelas. A ficção científica e o cyberpunk são referências possíveis. A ambientação e a história permanecem abertas.

## Desenvolvimento com auxílio de IA

O projeto prevê o uso de inteligência artificial como apoio à pesquisa, à documentação, à avaliação das mecânicas e, futuramente, à implementação e aos testes. O planejamento inicial considera o OpenClaw para organizar esse trabalho.

Este repositório registra a visão inicial do projeto. A primeira etapa consiste em escolher a finalidade da aplicação e definir quais situações de TI melhor demonstram o valor das decisões do jogador.
