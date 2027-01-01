# Cyber Chief Game

**Um jogo educativo de gestão de TI para quem quer aprender a tomar decisões de infraestrutura.**

> A aplicação ficou lenta. A diretoria quer comprar outro servidor. Que informação faria você aprovar ou recusar a compra?

Em *Cyber Chief Game*, você assume o cargo de **CTO (Chief Technology Officer)**, a pessoa responsável pela direção de tecnologia de uma empresa que acaba de nascer. A equipe é pequena, o orçamento é limitado e o primeiro servidor fica na própria empresa. Pela internet, os clientes já dependem da aplicação que ele hospeda.

**Fase de concepção** · Android e iOS · Documentação de design v0.3 · Ainda sem versão jogável.

## Como retomar em um novo chat

Comece pelas [instruções de trabalho](AGENTS.md) e pelo [ponto de continuidade](CONTINUIDADE.md). O primeiro arquivo explica como colaborar com o idealizador. O segundo registra onde a história parou, o que foi decidido e quais escolhas continuam abertas.

Você pode copiar esta mensagem para uma nova conversa com acesso ao GitHub.

> Vamos retomar o Cyber Chief Game. Acesse https://github.com/oliveiraariel/cyber-chief-game e leia AGENTS.md e CONTINUIDADE.md na versão mais recente. Consulte o GDD e os documentos relevantes. Resuma onde paramos, o que está aprovado e o que falta decidir. Aguarde minha orientação antes de avançar a história ou iniciar a programação.

## Documentação do jogo

| Documento | O que você encontra |
| --- | --- |
| [Design e roteiro do jogo](docs/game-design.md) | A vila, o elenco, as onze cenas de abertura e as regras da investigação guiada. |
| [Direção visual e controles](docs/direcao-visual.md) | Síntese de 12 referências visuais, arte da vila, diálogos, ajuda e controles móveis ajustáveis em estudo. |
| [Problemas e soluções](docs/problemas-e-solucoes.md) | 64 situações candidatas, com sinais, falas, intervenções e formas de conferir o resultado. |
| [Propostas para a aplicação](docs/aplicacoes.md) | Dez ideias para o serviço que os moradores e demais clientes vão usar. |

## Por que criar este jogo?

Quem estuda Redes de Computadores, Ciência da Computação, Banco de Dados ou Gestão de TI costuma conhecer em momentos diferentes o funcionamento de uma rede, de uma consulta SQL e de um servidor. Na prática, uma única reclamação pode exigir que se investiguem os três.

O objetivo é dar a estudantes e entusiastas um espaço para experimentar soluções, observar consequências e aprender a justificar uma decisão técnica. Ao final de um desafio, o jogador deve conseguir explicar **o que aconteceu, por que escolheu aquela intervenção, quanto ela custa e como verificou se funcionou**.

## A experiência do jogador

A aventura se passa em uma pequena vila contemporânea. A visão de cima (*top-down*), os caminhos entre casas, as conversas e a exploração em pixel art 2D têm como referência os RPGs de Pokémon do **Game Boy Advance (GBA)**. Os cenários e personagens serão originais.

Você escolhe seu personagem e participa da primeira reunião da **SecretWare**, nome provisório da empresa. Com a ajuda de quem faz estágio em TI, monta o servidor na bancada, conecta a rede e acompanha a instalação. Quando a aplicação entra no ar, você pode explorar o escritório, visitar a vila ou descansar em casa.

Um convite para reunião, um aviso no computador ou uma luz apagada na sala técnica podem chamar sua atenção. Aproxime-se e toque no computador ou no servidor. A tela mostra uma pista. Em um balão, o protagonista comenta o que percebeu, em pensamento ou em conversa com a pessoa que faz estágio. O jogo sugere primeiro a ação mais provável. Conforme as pistas, pode oferecer uma segunda ou até uma terceira solução. O jogador decide, observa o efeito e pode pedir uma explicação curta.

## Uma decisão na prática

A pergunta no início desta página ilustra uma situação possível. Cada linha abaixo representa uma investigação diferente para a mesma queixa.

| O que o jogador descobre | Uma intervenção possível | Como avaliar o resultado |
| --- | --- | --- |
| A lentidão coincide com o envio de arquivos de uma filial. | Mudar o horário da transferência antes de contratar mais banda. | Conferir se a filial voltou a operar normalmente e se os arquivos chegaram no prazo. |
| Só a busca de registros antigos demora. | Examinar a consulta e testar um índice no banco de dados. | Comparar a busca antes e depois e medir o impacto nas gravações. |
| A demanda aumentou de forma permanente e a aplicação usa toda a CPU disponível. | Comparar uma máquina mais potente com a distribuição da carga entre servidores. | Repetir o teste com a demanda prevista e verificar se o banco ainda tem capacidade. |

Esses exemplos ilustram a mecânica proposta. Cada escolha pode consumir tempo, comprometer o orçamento ou introduzir novas dependências. Uma segunda máquina pode aliviar o processamento e, ao mesmo tempo, aumentar a disputa por conexões com o banco de dados.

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

O [catálogo das dez propostas de aplicação](docs/aplicacoes.md) preserva as ideias originais, dos armários inteligentes à comunicação entre realidades paralelas. O serviço poderá ter elementos de ficção científica. A vila e a vida cotidiana têm ambientação contemporânea.

## Desenvolvimento com auxílio de IA

O projeto prevê o uso de inteligência artificial como apoio à pesquisa, à documentação, à avaliação das mecânicas e, futuramente, à implementação e aos testes. O planejamento inicial considera o OpenClaw para organizar esse trabalho.

O registro inicial do projeto é de 30 de dezembro de 2026. A versão 0.3 reúne a direção visual e o roteiro até a exploração livre. A finalidade da aplicação, a escolha do primeiro incidente e a seleção de casos para a primeira versão jogável seguem em aberto.
