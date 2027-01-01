# Continuidade do Cyber Chief Game

## Instruções para o novo chat

Quando o pedido for ler este arquivo ou retomar o projeto, comece por aqui. Use a versão mais recente da branch `main` do repositório [oliveiraariel/cyber-chief-game](https://github.com/oliveiraariel/cyber-chief-game), salvo se o idealizador indicar outra revisão.

1. Leia este arquivo até o fim. Identifique onde a história parou, a fase do projeto e as decisões aprovadas, provisórias e pendentes.
2. Leia as [instruções de trabalho](AGENTS.md), a [visão geral](README.md) e toda a documentação em `docs/`, incluindo [design e roteiro](docs/game-design.md), [direção visual](docs/direcao-visual.md), [problemas e soluções](docs/problemas-e-solucoes.md) e [propostas de aplicação](docs/aplicacoes.md). Quando um link apontar de volta para um arquivo já lido nesta revisão, siga adiante.
3. Confira se entendeu a metodologia, as decisões e o ponto de continuidade. Se faltar acesso a algum documento ou houver uma inconsistência que impeça a retomada, informe brevemente o impedimento em vez de confirmar uma leitura incompleta.
4. Se o pedido for apenas de retomada, **dispense o resumo**. Após concluir a leitura, responda somente com a frase abaixo e aguarde instruções. Mantenha a história, o código e os arquivos como estão.

> Leitura concluída. Contexto assimilado. Pronto para prosseguir.

Se o idealizador já tiver incluído uma tarefa ou pedido um resumo, atenda a esse pedido após a leitura.

## Retomada rápida

**Atualizado em 01/01/2027 · Design v0.3 · Concepção e pré-produção**

**Onde paramos na história.** A [cena 11](docs/game-design.md#abertura) acabou. Nancy e o estagiário comemoraram a inauguração da SecretWare. O estagiário voltou à mesa. Nancy está na sala de TI, de onde pode ver pela divisória de vidro a luz do primeiro servidor. A aplicação funciona pela internet. O jogador recuperou o controle e pode [explorar livremente](docs/game-design.md#exploração-livre). **Nenhum incidente está ativo. O primeiro ainda não foi escolhido.**

**Onde paramos no projeto.** A abertura e as regras da investigação estão documentadas. A última revisão de design consolidou a referência visual do Game Boy Advance e os estudos de controles móveis. A retomada em um novo chat agora começa por este arquivo. Ainda não há jogo executável. A etapa atual consiste em construir a experiência em texto antes de programar.

**Ao voltar.** Se o idealizador quiser continuar a história, parta da exploração livre e aguarde o trecho que ele quiser construir. Se quiser discutir o projeto, há três caminhos possíveis abaixo. Nenhum deles foi escolhido como próxima tarefa obrigatória.

| Caminho | Primeira questão útil | Onde consultar |
| --- | --- | --- |
| Definir a aplicação | Quem depende dela e o que acontece com essa pessoa quando o serviço cai? | [Dez propostas](docs/aplicacoes.md) |
| Continuar a narrativa | O que o jogador poderá descobrir por vontade própria depois da celebração? | [Exploração livre](docs/game-design.md#exploração-livre) |
| Selecionar problemas | Qual situação simples ensina o jogador a observar, agir e conferir o resultado? | [Catálogo](docs/problemas-e-solucoes.md) e [investigação guiada](docs/game-design.md#investigação-guiada) |

## Por que este jogo existe

A ideia nasceu do desejo de aproximar assuntos que estudantes de TI costumam aprender em momentos diferentes. Uma reclamação de lentidão pode envolver rede, programa, banco de dados ou uma peça do servidor. O jogador aprende a distinguir essas causas, inclusive quando é possível resolver o problema sem gastar dinheiro.

A experiência precisa ser agradável para quem ainda está conhecendo tecnologia. O jogador vive a rotina de quem dirige o setor de TI de uma empresa pequena. Pode atender uma demanda, ir buscar café e descobrir que a garrafa está vazia, conversar e ir para casa. A curiosidade e as consequências das escolhas sustentam o aprendizado.

## Decisões que orientam a próxima sessão

| Tema | O que manter | Por que importa |
| --- | --- | --- |
| Personagem | O jogador escolhe nome e personagem feminino ou masculino. Nancy ou Srta. Nancy é a referência de roteiro. O protagonista exerce a função de CTO e também trabalha na bancada. | O jogador toma decisões e vê o resultado das próprias intervenções. |
| Elenco | Uma pessoa faz estágio em TI e participa das descobertas. Sócios e gestores trazem demandas. Outros personagens podem existir como NPCs. | A equipe favorece diálogos naturais sem exigir um simulador de gestão de funcionários. |
| Mundo | Vila contemporânea, casa explorável com descanso e objetos, sala de reuniões, sala de TI e sala de servidores separada e visível pelo vidro. | A empresa começa pequena. A expansão poderá ser percebida caminhando pelo ambiente. |
| Arte e plataformas | Android e iOS, pixel art 2D original, visão superior, caminhada em quatro direções. Referência principal nos RPGs de Pokémon do Game Boy Advance (GBA). | A leitura dos caminhos, personagens e objetos precisa funcionar em uma tela pequena. A ficção científica pode aparecer no serviço oferecido pela empresa. |
| Abertura | Escolha do personagem, reunião, conversa com o estagiário, montagem física interativa, instalação visual, teste de fora, celebração e exploração. | A primeira conquista é colocar a aplicação no ar. O jogador tem tempo para aproveitar esse resultado. |
| Operação | Uma aplicação pública, hospedagem própria, servidor local e aplicação monolítica. A empresa usa equipamento de rede próprio com firewall, além do aparelho da operadora. | A equipe começa com orçamento limitado e capacidade adequada à demanda inicial. Uma parada na única torre afeta todo o serviço. |
| Aprendizado | Priorizar rede, disponibilidade e escalabilidade. Introduzir segurança e proteção dos dados desde o início. Explicações curtas e dicas opcionais. | Cada conceito aparece quando ajuda a compreender o que está acontecendo. |
| Decisões | Comparar necessidade, compatibilidade, investimento, custo recorrente, tempo, risco e impacto nos clientes. Verificar o resultado. | Reabrir um programa, substituir uma peça, ampliar a máquina e instalar outro servidor resolvem problemas diferentes. |

### Limites importantes

- **A empresa e o jogo são projetos técnicos distintos.** Ubuntu Server, Java, PostgreSQL e Nginx descrevem o servidor fictício. O Spring Boot pode acompanhar o backend e ficar fora da instalação visível. A linguagem e o motor do jogo continuam em aberto.
- **A montagem física é interativa.** O jogador encaixa peças e liga equipamentos. A instalação dos programas e a configuração de rede, firewall e HTTPS usam ícones, progresso e associações curtas. On-premises, hospedagem própria e arquitetura monolítica são termos opcionais para a abertura. Os conceitos mais avançados entram quando houver necessidade.
- **As ocorrências são guiadas.** Uma reunião, aviso no computador, fala do estagiário ou sinal na sala técnica motiva a aproximação. Ao toque, surge a pista e depois o balão da personagem. Mostrar uma solução provável, outra se pertinente e uma terceira somente quando fizer sentido. Parar ao resolver. Distinguir alívio temporário de correção definitiva.
- **A evolução depende da causa.** Uma segunda máquina pode separar aplicação e banco. Isso ainda deixa cada serviço dependente de sua máquina. Replicação, balanceamento, contêineres e nuvem são caminhos possíveis. A empresa não precisa adquirir todas as tecnologias em sequência.

## Ideias preservadas e escolhas pendentes

| Assunto | O que continua aberto |
| --- | --- |
| Aplicação e identidade | Cyber Chief Game e SecretWare são nomes provisórios. As dez opções continuam disponíveis. SecretBox chamou a atenção no início e segue como candidata. Faltam a finalidade, o nome do serviço e suas consequências para os clientes. |
| História e elenco | Próximo trecho após a exploração, diálogos finais, nome e aparência de quem faz estágio, personalização, quantidade, gênero e papéis dos sócios e gestores. |
| Ambientes e controles | Nome e mapa da vila, planta da casa e da empresa, arte, som, orientação final, controles e personalização. O [guia visual](docs/direcao-visual.md) descreve 12 capturas. Retrato, paisagem e ajuste de posição e tamanho são referências de teste. Transparência e perfis separados são sugestões. |
| Desafios | O [catálogo v0.2](docs/problemas-e-solucoes.md) preserva 64 situações em sete grupos. Selecionar, simplificar ou combinar antes de definir a primeira versão. As demonstrações do GDD são exemplos. |
| Simulação | Hardware e capacidade iniciais, demanda, valores, tempo, frequência de acontecimentos, custos, efeitos do descanso e indicadores. Os números ilustrativos não fixam o balanceamento. |
| Produção | Planeja-se usar IA e OpenClaw como apoio. Continuam abertos motor, linguagem, organização da implementação e testes. O início do código depende da orientação do idealizador. |

## Como passar do texto ao jogo

O trabalho atual é colaborativo e gradual. O idealizador conduz a criação. Quando ele usar **`(...)`**, preservar a pausa na história. É possível esclarecer uma questão técnica nesse ponto sem inventar os próximos acontecimentos.

Para novas cenas, registrar o que o jogador percebe, o que pode fazer, o que os personagens dizem e como o mundo fica depois. Para uma mecânica, descrever a escolha, as consequências e o que mostrará que funcionou. Conservar os motivos das decisões relevantes. O [GDD](docs/game-design.md) reúne a definição completa e os exemplos de roteiro.

Como proposta para a futura implementação, depois de autorizada, escolher com o idealizador um trecho pequeno e jogável do material aprovado. Usar o roteiro para conferir a sequência, o [guia visual](docs/direcao-visual.md#revisão-do-protótipo) para avaliar a leitura no celular e o catálogo para testar as consequências das escolhas. A ordem de produção ainda será definida.

## Registro de continuidade

| Marco | Resultado |
| --- | --- |
| [Apresentação inicial](https://github.com/oliveiraariel/cyber-chief-game/commit/09f03cdda0ae0c4578413948ff64ad58ecacee5a) e [propostas de aplicação](https://github.com/oliveiraariel/cyber-chief-game/commit/15a5d6e5a481845a22e5feff7583f6f330223159) | Registrados o objetivo educativo e dez possibilidades de serviço para manter a decisão criativa em aberto. |
| [Design v0.1 e v0.2](https://github.com/oliveiraariel/cyber-chief-game/commit/1f2b874ee07cccf30e9c7a30dacbcd2e8546ac68) | Roteiro com onze cenas, vila, residência, investigação guiada e 64 ocorrências candidatas. |
| [Design v0.3](https://github.com/oliveiraariel/cyber-chief-game/commit/0bcd40beec48ec3ce8da83820b3090051bcd7561) | Direção visual baseada nas doze referências, com estudos de controles para celular. |
| 01/01/2027 · Continuidade | Criados este documento e o guia de trabalho para retomar com outro chat ou assistente. O roteiro e as decisões de design continuam na v0.3. |
| 01/01/2027 · Retomada em novo chat | Este arquivo passou a orientar a leitura da documentação completa. A confirmação padrão é breve e sem resumo. |

**Na próxima atualização**, mantenha as instruções de retomada no início do arquivo, reescreva a seção “Retomada rápida” com o estado real, mova escolhas resolvidas para as decisões, ajuste as pendências e registre no histórico a mudança e seu motivo. Os documentos específicos guardam os detalhes. O Git preserva as revisões anteriores.
