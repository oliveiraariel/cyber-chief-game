# Cyber Chief Game · Documento de design do jogo

[Apresentação](../README.md) · [Direção visual e controles](direcao-visual.md) · [Problemas e soluções](problemas-e-solucoes.md) · [Dez propostas de aplicação](aplicacoes.md)

**Versão 0.3 · 1º de janeiro de 2027 · Concepção e pré-produção**

Uma luz se apaga na sala ao lado. Pela divisória de vidro, Nancy enxerga a torre que montou com as próprias mãos. O que aconteceu? Basta caminhar até o equipamento e tocar nele para começar a descobrir.

O documento orienta a escrita, o desenho das telas e a futura implementação. O roteiro consolidado termina quando o jogador ganha liberdade para explorar. A situação acima e os exemplos de incidentes demonstram a mecânica que poderá ser usada depois. A escolha da primeira ocorrência permanece aberta.

| Para consultar | Conteúdo |
| --- | --- |
| [Proposta](#proposta) | Público, propósito e ritmo |
| [Mundo e personagens](#mundo-e-personagens) | Vila, residência, empresa, elenco e interações |
| [Primeira infraestrutura](#primeira-infraestrutura) | Decisão empresarial, equipamentos e programas |
| [Abertura](#abertura) | Onze cenas, do nome do personagem à celebração |
| [Exploração livre](#exploração-livre) | Estado do mundo depois da abertura |
| [Investigação guiada](#investigação-guiada) | Sinal, toque, balão, escolha e resultado |
| [Evolução da empresa](#evolução-da-empresa) | Investimentos, custos e consequências |
| [Decisões em aberto](#decisões-em-aberto) | O que falta definir antes da implementação |

## Proposta

Em *Cyber Chief Game*, o jogador assume a direção de tecnologia de uma pequena empresa que depende de uma aplicação acessível pela internet. A equipe acaba de se formar. Há dinheiro para começar, pouco espaço para errar nas compras e uma sala técnica quase vazia. O primeiro servidor cabe sobre uma bancada.

O jogador ocupa o cargo de **CTO (Chief Technology Officer)**. Participa de reuniões, monta equipamentos, cuida do serviço, interpreta avisos, protege os dados e decide onde investir. Conforme aumenta o número de clientes, o que funcionava na inauguração pode começar a falhar. A sala técnica muda junto com as decisões de quem joga.

O público inclui estudantes de Redes de Computadores, Banco de Dados, Ciência da Computação, Gestão de TI e áreas afins, profissionais iniciantes e pessoas curiosas sobre tecnologia. Uma reclamação simples como “a busca está demorando” pode aproximar assuntos estudados em disciplinas diferentes. A experiência deve ajudar o jogador a explicar, com palavras próprias, o que percebeu, por que escolheu uma intervenção, quanto ela custou e como sabe que funcionou.

### Ritmo e aprendizado

- Dar tempo para caminhar, conversar e experimentar. A empresa também passa por períodos em que tudo funciona.
- Priorizar redes, disponibilidade e crescimento da capacidade. Incluir cuidados com segurança e dados desde a primeira instalação.
- Apresentar uma ideia por vez. Usar objetos, efeitos visuais, pequenas falas e mudanças perceptíveis no mundo.
- Guiar o raciocínio em cada incidente. Deixar definições, detalhes de configuração e explicações adicionais para quem pedir.
- Fazer a escolha importar. Economizar com um ajuste, gastar para prevenir uma parada ou aceitar uma indisponibilidade curta podem ser decisões razoáveis em condições diferentes.
- Evitar tarefas repetitivas de gestão de pessoal. O jogador controla um personagem. Os demais têm funções narrativas e participam das atividades.

Ao longo do projeto poderão surgir hardware, sistemas operacionais, redes, aplicações web, bancos de dados, proteção e recuperação de informações, segurança, monitoramento, capacidade, balanceamento, virtualização, contêineres, nuvem e planejamento financeiro. Cada tecnologia entra quando houver motivo concreto para apresentá-la.

## Mundo e personagens

### Direção visual e controles

RPG educativo de exploração e gestão para **Android e iOS**, em terceira pessoa com visão superior (*top-down*) e pixel art 2D. Os **jogos de Pokémon do Game Boy Advance (GBA)** são a principal referência para a escala dos personagens, o desenho das ruas, as transições entre interiores e exteriores e o ritmo das conversas. Personagens, mapas, objetos, interfaces e animações terão desenhos originais.

A vila é pequena, acolhedora e **contemporânea**. Casas com jardins, caminhos, árvores e uma praça ajudam a reconhecer a vizinhança. Mesmo que o serviço oferecido pela empresa envolva ficção científica, a cidade mantém a aparência de uma vila do presente.

A câmera permite ver o chão, a frente dos móveis, as portas e os personagens. A caminhada tem quatro direções. Ao montar uma máquina ou consultar uma tela, a vista muda para um detalhe do objeto. Ao fechar, o personagem continua junto ao objeto, na mesma sala. Balões curtos deixam visíveis o rosto de quem fala e o que motivou a conversa. Som e cor reforçam avisos que também possuem ícone e texto.

O [guia de direção visual](direcao-visual.md) reúne a leitura das doze capturas de referência e aplica seus princípios à vila, à casa, à empresa e à investigação guiada. Caminhos, portas e tapetes ajudam a encontrar as passagens. A luz da torre, visível pelo vidro, pode dar a primeira pista de um problema. Para conversas mais longas, experimentar uma caixa inferior com uma ou duas linhas por vez, preservando os balões para reações curtas.

Os [estudos de controles no celular](direcao-visual.md#controles-no-celular) comparam o quadro acima dos comandos em retrato com os controles nas laterais em paisagem. O editor observado permite mudar tamanho e posição. A proposta para o jogo combina toque direto e comandos virtuais. A orientação inicial, a presença de botões auxiliares e as opções de personalização serão decididas após testes.

| Ação | Interação prevista no celular |
| --- | --- |
| Explorar | Mover o personagem por toque ou direcional virtual. A escolha final de controle está aberta. |
| Examinar ou conversar | Aproximar-se e tocar no objeto ou no personagem. Um pequeno sinal indica quando está ao alcance. |
| Montar e conectar | Arrastar uma peça até o encaixe ou selecionar a peça e depois o destino. |
| Ler e escolher | Avançar a fala por toque e selecionar uma ação curta. Confirmar compras e interrupções antes da execução. |
| Pedir ajuda | Tocar em “Por quê?” para ver uma explicação breve. Fechar devolve o jogador à escolha. |

### Elenco

| Papel | Participação |
| --- | --- |
| Protagonista | Personagem feminino ou masculino, de nome escolhido pelo jogador. Decide como usar os recursos da empresa e participa do trabalho prático. |
| Pessoa que faz estágio em TI | Acompanha a montagem, faz perguntas, percebe sinais e comenta resultados. Também conversa sobre o cotidiano e pode estar ocupada em sua mesa. |
| Sócios e gestores | Apresentam a empresa, as demandas do negócio e propostas de investimento. Podem sugerir uma compra que o jogador avaliará à luz dos dados. |
| Moradores | Dão vida à vila por meio da circulação e de diálogos. As relações com o serviço dependem da aplicação escolhida. |

**Nancy** e **Srta. Nancy** servem de referência para o roteiro. “Estagiário” e “Direção” identificam quem fala nos exemplos. A versão jogável usará o nome escolhido e a forma de tratamento apropriada. Quantidade, gênero, nomes e personalidades dos integrantes da direção e de quem faz estágio permanecem em aberto. Todas as falas deste documento são propostas de roteiro.

### A vila e a casa

O trajeto entre a casa e a SecretWare ajuda a separar a vida pessoal da rotina do escritório. Algumas casas de moradores, árvores, calçadas, jardins, placas, bancos e postes acompanham o caminho. Praça e estabelecimentos comerciais são possibilidades para o mapa. A casa do protagonista é acessível, com objetos que respondem ao toque da mesma forma que os do trabalho.

| Parte da casa | Interações possíveis |
| --- | --- |
| Quarto | Descansar na cama. Olhar no espelho e consultar o guarda-roupa. |
| Sala | Sentar no sofá, ligar a televisão, examinar fotografias e livros. |
| Cozinha | Abrir a geladeira, usar a cafeteira e examinar o fogão. |
| Espaço pessoal | Usar o computador pessoal, atender ao telefone e olhar as horas. |
| Interior e jardim | Observar a rua pela janela, examinar uma planta e consultar a caixa de correio. |

A planta poderá incluir banheiro e pequena área externa. Descansar faz parte da experiência. Relógio, passagem dos dias, trabalho remoto e eventuais efeitos de sono ou alimentação ainda precisam de definição. Uma interação cotidiana pode existir simplesmente porque é divertido descobrir o que o personagem dirá.

### A SecretWare

**SecretWare** é o nome provisório da empresa. Seu principal produto é uma aplicação pública. A escolha entre as [dez propostas](aplicacoes.md) determinará quem depende dela e o que uma interrupção representa na vida dessas pessoas. A abertura permite inserir uma breve demonstração quando essa escolha for feita.

| Ambiente | O que o jogador encontra | O que pode fazer |
| --- | --- | --- |
| Sala de reuniões | Mesa, cadeiras, logotipo, quadro branco, computador, tela de apresentação, decoração e janelas | Conversar com a direção, receber demandas e consultar propostas. Voltar quando a sala estiver vazia. |
| Sala de TI | Duas estações de trabalho, bancada central, armário de peças e ferramentas | Ler avisos, acompanhar o serviço, conversar e montar ou trocar componentes. |
| Sala de TI · convivência | Frigobar, café, televisão, telefone, relógio, estante, quadro branco e janela | Servir café se ainda houver, ver notícias, consultar conceitos e observar a estrutura instalada. |
| Sala de servidores | Torre, equipamento da operadora, roteador empresarial, nobreak, cabos, termômetro e ar-condicionado | Examinar indicadores, conferir conexões, inspecionar equipamentos e acompanhar a temperatura. |

Uma porta com acesso controlado liga as duas salas de TI. Uma divisória de vidro permite ver as luzes dos equipamentos a partir das mesas. Na sala técnica, a iluminação é mais fria e ouvem-se as ventoinhas. O espaço livre será ocupado por equipamentos que a empresa vier a adquirir. A bancada de montagem permanece na sala de trabalho.

## Primeira infraestrutura

A aplicação já foi desenvolvida e está pronta para ser instalada. A equipe avalia que uma única máquina atende à procura esperada no início e cabe no orçamento. A empresa dispõe de espaço e assume a administração dos equipamentos. Aceita, nessa etapa, que uma falha grave na máquina poderá interromper o serviço inteiro. A expansão será decidida com dados de uso, custos e consequências de uma parada.

Três expressões podem aparecer em diálogo ou numa ficha opcional.

| Expressão | Ideia a transmitir |
| --- | --- |
| On-premises ou on-prem | Os equipamentos estão nas dependências da empresa. Clientes podem usar o serviço pela internet. |
| Hospedagem própria | A empresa mantém e administra o ambiente em que sua aplicação funciona. |
| Arquitetura monolítica | As principais funções da aplicação são publicadas juntas. Essa forma de organizar o programa independe do número de máquinas. |

### Caminho de uma solicitação

```mermaid
flowchart TD
    C["Cliente na internet"] --> M["Modem ou ONT da operadora"]
    M --> R["Roteador empresarial com firewall"]
    R --> T["Estações da equipe"]
    subgraph Servidor["Servidor único da SecretWare"]
        F["Firewall do servidor"] --> N["Nginx e HTTPS"]
        N --> I["Arquivos da interface"]
        N --> A["Aplicação em Java"]
        A --> B["PostgreSQL"]
    end
    R --> F
```

O equipamento da operadora entrega a conexão. A SecretWare usa um roteador empresarial próprio com firewall. Outro firewall controla as conexões da máquina. O nobreak alimenta o servidor e os equipamentos essenciais de rede durante interrupções curtas.

No exemplo web, o Nginx entrega os arquivos da interface ao navegador e encaminha os pedidos de dados à aplicação. O backend executa as regras do serviço e consulta o PostgreSQL localmente. O endereço público direciona clientes ao serviço web. O banco fica restrito ao acesso interno necessário.

Ubuntu Server, Java, PostgreSQL e Nginx são referências para o ambiente fictício. O Spring Boot pode acompanhar o pacote do backend e fica fora da sequência de instalação mostrada ao jogador. A escolha da tecnologia de implementação do próprio jogo continua aberta.

## Abertura

### Capítulo 1 · O primeiro servidor

#### Cena 01 · Quem vai entrar na reunião?

**Tela de criação.** No primeiro início, o jogador escolhe uma apresentação feminina ou masculina, vê o personagem em pixel art, seleciona a aparência entre as opções disponíveis e informa seu nome. Uma tela reúne o desenho e o nome para confirmação. É possível voltar e corrigir a escolha.

Ao confirmar, a tela faz a transição para a sala de reuniões. Para esta leitura, a protagonista se chama Nancy.

#### Cena 02 · A primeira reunião

**Sala de reuniões.** A equipe recém-formada está à mesa. O logotipo da SecretWare aparece na parede. Há cadeiras vazias e alguns móveis ainda sem objetos pessoais. Nancy acompanha a apresentação junto dos sócios e gestores.

> **Direção** — Depois de tanto planejamento, chegou a hora de abrir as portas da SecretWare.
>
> **Direção** — Somos poucos por enquanto. Mas já tem gente esperando para usar o que construímos.

Aqui entra a apresentação curta da aplicação, assim que sua finalidade for escolhida. Mostrar uma pessoa usando o serviço ajudará a explicar por que ela depende dele.

> **Direção** — A aplicação está pronta. Nancy, o que falta para as pessoas conseguirem entrar?
>
> **Nancy** — Montar o servidor e colocar a aplicação no ar. Para os primeiros clientes, uma máquina aqui na empresa dá conta.
>
> **Direção** — Com o que já compramos?
>
> **Nancy** — Sim. Vamos acompanhar como ela se comporta à medida que mais gente chegar.
>
> **Direção** — E quem vai cuidar da segurança?
>
> **Nancy** — Nossa equipe. Vamos controlar os acessos à rede e proteger a comunicação com os clientes.
>
> **Direção** — Combinado. Vamos começar com o que temos. Quando precisarmos investir, quero entender o motivo.

Os participantes se levantam. A reunião estabelece a proposta inicial e entrega a Nancy a responsabilidade de colocá-la em prática. O jogador segue para o setor de TI.

#### Cena 03 · Duas mesas e uma bancada

**Sala de TI.** As caixas estão junto à bancada central. Pela divisória vê-se a sala técnica quase vazia. Na outra mesa, o estagiário percebe a chegada de Nancy e se vira.

> **Estagiário** — E então? Como foi a reunião?
>
> **Nancy** — Vamos colocar a aplicação no ar. Nosso servidor vai ficar aqui mesmo, do outro lado do vidro.
>
> **Estagiário** — E onde vão ficar os dados dos clientes?
>
> **Nancy** — Nessa mesma máquina. Por enquanto temos espaço e capacidade para os dois.
>
> **Estagiário** — E se aparecer muito mais gente do que a gente espera?
>
> **Nancy** — Vamos acompanhar. Quando algo começar a demorar, a gente descobre o motivo antes de comprar mais peças.
>
> **Nancy** — Vamos abrir essas caixas?

A dupla se aproxima da bancada. O toque do jogador abre a montagem. As fichas sobre hospedagem própria, on-premises e arquitetura monolítica ficam disponíveis se fizerem sentido nessa conversa.

#### Cena 04 · Da placa-mãe à torre

**Bancada central.** A câmera dá lugar à vista ampliada das peças. Tocar em uma delas mostra uma frase sobre sua função. Um encaixe correto gera animação e som breve. Um encaixe incompatível devolve a peça à área de seleção e indica o que observar. É possível tentar de novo sem perder o trabalho.

| Etapa | O jogador vê e manipula | Resposta da interface |
| --- | --- | --- |
| 1. Placa-mãe | Processador e seu soquete, módulos de RAM e seus slots, SSD M.2 compatível, cooler sobre o processador | Destacar o encaixe escolhido e confirmar cada peça instalada. |
| 2. Gabinete | Placa-mãe montada, gabinete em torre, fonte, alimentação da placa e do processador, ventoinhas e painel frontal | Mostrar as ligações essenciais e fechar o gabinete quando a montagem estiver completa. |
| 3. Periféricos | Monitor na saída de vídeo, teclado e mouse nas portas USB, cabo de rede na interface Ethernet e cabo de energia na fonte | Confirmar os conectores. Os destinos da rede e da energia serão ligados na sala técnica. |

Exemplos de fichas curtas para a bancada.

- **Processador** — Executa as instruções dos programas.
- **Memória RAM** — Mantém à mão os dados que os programas estão usando agora.
- **SSD** — Guarda os programas e os dados mesmo quando a máquina está desligada.
- **Cooler** — Ajuda a retirar o calor do processador.

Ao concluir, a vista superior retorna. O gabinete montado ocupa o lugar das caixas na bancada.

#### Cena 05 · Do outro lado do vidro

**Sala de TI e sala técnica.** A dupla confere o equipamento.

> **Estagiário** — Acho que terminamos!
>
> **Nancy** — A montagem está pronta. Agora vamos levar o servidor para o lugar dele e ligar os cabos.

Uma animação curta representa o transporte com os cabos soltos. Ao atravessar a porta, o som muda. O jogador vê os pontos de energia, a climatização e o espaço que ainda sobra.

> **Estagiário** — Cabe bastante coisa aqui.
>
> **Nancy** — Vamos ver quanto tempo esse espaço vai durar.

Ao posicionar a torre, o jogador libera a interação com os equipamentos de rede.

#### Cena 06 · O caminho até a internet

**Sala técnica.** O jogador toca no equipamento para ampliar a vista. À esquerda está o modem ou a ONT da operadora. Ao lado, o roteador empresarial com firewall, a torre, o nobreak e os pontos que levam às mesas.

> **Estagiário** — Por que temos dois aparelhos entre o servidor e a internet?
>
> **Nancy** — Um traz a conexão da operadora. Com o nosso roteador, a gente decide quais conexões podem chegar aos equipamentos daqui.

O jogador seleciona um cabo, sua origem e o destino. As portas acendem quando a ligação é aceita. Os nomes técnicos podem aparecer ao tocar em cada conector.

| Origem | Destino |
| --- | --- |
| Modem ou ONT | Entrada de internet do roteador (WAN) |
| Portas da rede local (LAN) | Servidor e pontos das duas estações de trabalho |
| Alimentação do servidor, roteador e modem ou ONT | Saídas protegidas do nobreak dimensionado para a carga |

A montagem termina com a rede física pronta. A comunicação externa será verificada depois da configuração.

#### Cena 07 · O primeiro sinal de vida

**Sala técnica.** A vista superior retorna. O jogador se aproxima da torre e toca no botão de alimentação.

> **Nancy** — Tudo conectado? Vamos ver se montamos direito.

Acendem-se os indicadores, as ventoinhas giram e o monitor mostra, um de cada vez, processador, memória, armazenamento e interface de rede reconhecidos. A verificação inicial termina. O disco ainda está vazio.

> **Estagiário** — Ligou!
>
> **Nancy** — Pronto! O equipamento passou na verificação.
>
> **Estagiário** — Já dá para abrir a aplicação?
>
> **Nancy** — Falta instalar o sistema e preparar o que ela precisa para funcionar.

#### Cena 08 · Preparando o servidor

**Monitor do servidor.** A montagem interativa dá lugar a uma animação. Os ícones surgem em sequência, cada um com uma legenda curta e uma confirmação visual. Tocar em um ícone permite consultar sua função. A animação segue sem exigir comandos, preenchimento de formulários ou conhecimento prévio.

| Ícone | Legenda breve |
| --- | --- |
| Sistema operacional · Ubuntu Server | Gerencia os recursos da máquina. |
| Java | Executa o código da aplicação. |
| PostgreSQL | Organiza e guarda os dados. |
| Aplicação SecretWare | Executa as funções do serviço. |
| Nginx | Entrega a interface e encaminha os pedidos à aplicação. |

A criação das tabelas, o usuário da aplicação e a ligação com o banco acontecem por trás da animação. O servidor passa à configuração final.

#### Cena 09 · Preparando o acesso

**Mesma tela.** Três confirmações completam a sequência.

| Ícone | O jogador lê | O que a simulação representa |
| --- | --- | --- |
| Rede | Conexão preparada | Endereços, comunicação entre os serviços e publicação do endereço da aplicação. |
| Escudo | Acessos configurados | Regras do roteador empresarial e do firewall do servidor. |
| Cadeado | HTTPS ativado | Certificado configurado no Nginx para proteger a comunicação com quem acessa o serviço. |

A tela reúne os ícones concluídos e se fecha. Inicialização automática, registros, atualização, cópias de segurança e acompanhamento básico podem ser representados em segundo plano. Os detalhes desses sistemas serão definidos quando seus efeitos entrarem em jogo.

#### Cena 10 · O teste de fora

**Sala técnica e sala de TI.** Os indicadores permanecem acesos. A câmera volta a mostrar a dupla diante da torre.

> **Nancy** — O servidor está pronto. Os serviços estão funcionando.
>
> **Estagiário** — Então já estamos no ar?
>
> **Nancy** — Vamos descobrir.

Os dois voltam à sala de TI. Ao tocar no computador de trabalho, o jogador vê a aplicação abrir e os indicadores de servidor, aplicação, banco, serviço web, internet e conexão segura em funcionamento. O teste confirma que a operação de exemplo consegue ler as informações esperadas.

> **Nancy** — Daqui abriu. Consegue tentar pelo celular, usando a rede de fora?
>
> **Estagiário** — Abriu aqui também!
>
> **Nancy** — Ótimo. Quem estiver do outro lado da cidade já consegue chegar até nós.

A verificação externa completa a etapa. O celular é uma proposta de encenação para tornar visível a diferença entre funcionar dentro e fora da empresa.

#### Cena 11 · A SecretWare está no ar

**Sala de TI.** Uma animação curta celebra a inauguração. Um efeito sonoro original acompanha a mensagem.

> **SECRETWARE**
>
> **Operação iniciada!**
>
> Sua primeira infraestrutura está funcionando.

> **Estagiário** — Conseguimos! Nosso primeiro servidor!
>
> **Nancy** — E a aplicação já está disponível para os clientes.

Nancy olha pela divisória. A luz que antes estava apagada pisca na torre.

> **Nancy** — Nada mal para o nosso primeiro dia.

O estagiário volta à sua mesa. A câmera acompanha Nancy e o controle retorna ao jogador.

## Exploração livre

A reunião acabou, a aplicação está acessível pela internet, o equipamento foi instalado e o painel mostra funcionamento normal. O mundo conserva as peças e conexões que o jogador montou. A bancada agora está livre. Nenhum incidente está ativo.

O jogador pode visitar a sala de reuniões vazia, conversar, ligar a TV, caminhar pela vila ou ir para casa descansar. Na sala técnica pode ver o estado da conexão, a bateria do nobreak, a temperatura e as peças instaladas. No computador, a consulta inicial destaca o estado da aplicação. Quem quiser detalhes pode ver CPU, memória, disco, rede, usuários e tempo de resposta.

Alguns exemplos de respostas ao toque dão personalidade ao ambiente.

> **Cafeteira vazia · Nancy** — Ué… eu ainda nem tinha pegado a primeira xícara.
>
> **Frigobar · Nancy** — Quem guardou uma garrafa vazia?
>
> **Bancada · Nancy** — Foi aqui que montamos nosso primeiro servidor.

A estante pode reunir explicações já descobertas. O quadro branco pode mostrar a estrutura atual. O estagiário comenta o que viveram juntos. A casa oferece o mesmo tipo de descoberta, sem exigir uma recompensa ou missão para cada objeto.

**Aqui termina o roteiro definido.** O jogador tem tempo para aproveitar a conquista. Nenhum dos exemplos das seções seguintes determina o próximo acontecimento.

## Investigação guiada

**O jogo conduz a observação. A decisão é do jogador.** Um aviso pode levar a uma conversa de poucas linhas e a uma ação simples. A lista de causas possíveis fica na documentação de design. O jogador só vê o que faz sentido para o caso que encontrou.

### Como começa uma ocorrência

| Origem | O que chama a atenção | Como a investigação começa |
| --- | --- | --- |
| Reunião | A direção chama a equipe para discutir uma reclamação, um risco ou um investimento. | Nancy ouve a proposta. Ao sair, um sinal indica onde conferir o que está acontecendo. |
| Computador de trabalho | Um envelope, uma exclamação ou uma breve animação aparece sobre a mesa. | O jogador se aproxima e toca no computador para abrir o aviso. |
| Sala de servidores | Uma luz apagada, um ruído diferente, um alarme ou o termômetro chama a atenção. | O jogador se aproxima e toca no servidor ou no equipamento indicado. A vista de detalhe evidencia a pista. |
| Estagiário | A pessoa percebe um comportamento estranho ou recebe uma reclamação. | Uma fala curta aponta o objeto que vale a pena examinar. |

Um risco pode ser percebido **antes** da falha, como a perda de autonomia do nobreak. Um incidente já ocorrido apresenta um efeito observável, como a interrupção do acesso. Se o servidor estiver desligado, a pista pode vir do ambiente, de um teste na estação de trabalho ou, quando disponível, de monitoramento externo independente.

A indicação distingue demanda, normalidade, atenção, problema e situação crítica com símbolo e texto. Segurança é uma marca adicional que pode acompanhar diferentes gravidades. As cores propostas são azul, verde, amarelo, laranja, vermelho e roxo, respectivamente. Os nomes e os símbolos também devem funcionar sem cor ou som.

### Sequência de interação

| Momento | O que acontece |
| --- | --- |
| 1. Perceber | Um sinal no cenário ou uma conversa aponta para um objeto alcançável. Dar espaço para o jogador caminhar até ele. |
| 2. Examinar | Ao toque, mostrar um fato em uma frase ou imagem. Exemplo — “O site abre, mas a busca não termina.” |
| 3. Interpretar | Nancy pensa em voz alta em um balão ou troca uma fala com o estagiário. Ela comenta a pista e liga o que viu à ação que faz sentido tentar. |
| 4. Escolher | Apresentar primeiro a solução mais provável. Uma segunda e, em poucos casos, uma terceira podem ser pertinentes. Explicar o efeito com palavras comuns. |
| 5. Agir | A escolha do jogador dispara uma animação, uma ação no computador, uma troca na bancada ou uma solicitação de manutenção. Mostrar o custo e qualquer parada antes de confirmar. |
| 6. Conferir | Repetir a operação afetada e mostrar o resultado. Se o serviço voltou só por enquanto, deixar isso claro. Se a tentativa falhar, uma nova pista orienta o próximo passo. |
| 7. Retomar | Encerrar quando o resultado for confirmado. Voltar ao mesmo ambiente e liberar a exploração. Um risco restante pode ficar registrado para acompanhamento. |

### Quantas opções aparecem?

- **Uma** basta quando o sinal é inequívoco. Se o plugue está fora do encaixe, oferecer “Reconectar cabo”. A luz acende, o acesso volta e a ocorrência termina.
- **Duas** quando há uma tentativa simples e uma alternativa útil. Se somente o programa da mesa parou, oferecer “Reabrir programa”. Se a estação inteira continuar sem responder, considerar “Reiniciar computador”.
- **Três no máximo** quando há uma terceira resposta realmente diferente. A primeira sugestão tem destaque. Outras só aparecem se já houver evidência para compará-las ou se o resultado da tentativa anterior as justificar. A tela não mostra espaços vazios nem alternativas de preenchimento.

O limite vale para as soluções oferecidas na mesma ocorrência. Voltar, confirmar, pedir uma dica ou conferir o resultado são controles de navegação. O jogo não percorre todas as alternativas automaticamente. Ao resolver, para. Uma ação cara pode ser a primeira recomendação se houver prova de falha física. Um caso simples pode terminar em poucos segundos.

Quando duas alternativas já são válidas, o jogador pode compará-las antes de agir. Se o investimento estiver fora do orçamento, exibir o motivo e oferecer uma medida viável, uma intervenção segura ou a possibilidade de levar a questão à direção. Uma tentativa que já falhou não deve reiniciar um ciclo de cliques sem informação nova.

A ajuda é opcional e cabe ao lado da interação. “Por quê?” primeiro esclarece a pista, depois explica o componente e, se solicitado, compara as alternativas já disponíveis. Ao fechar, a fala e a escolha ainda estão no mesmo ponto. A ação principal dispensa comandos, siglas e gráficos detalhados.

### Três exemplos de como se joga

#### Tela congelada · A01

O estagiário continua usando a aplicação normalmente. A janela de Nancy congelou. Ao tocar no computador, o jogador vê “O painel parou de responder”.

> **Estagiário** — Aqui ainda consigo abrir o site.
>
> **Nancy** — Então vou começar pelo programa da minha mesa.

**Reabrir o painel** é a primeira sugestão. Se funcionar, o painel atualiza e Nancy comenta “Pronto. A aplicação continuou funcionando o tempo todo”. Se o computador inteiro travar, o jogo mostra esse novo sinal antes de oferecer **Reiniciar meu computador**. Uma intervenção no servidor só cabe na variante em que ele próprio parou e a equipe avaliou o impacto. O jogo sempre nomeia a máquina afetada.

#### Memória insuficiente · H05

No horário de maior movimento, Nancy toca no servidor. A tela mostra “Quase toda a memória está em uso”. O programa continua atendendo, mas as telas demoram para abrir.

> **Nancy** — Tem um relatório rodando junto com os pedidos dos clientes. Será que ele pode esperar?

1. **Adiar o relatório.** Sem compra. Se a aplicação voltar ao ritmo normal, reagendar a tarefa e encerrar.
2. **Instalar mais memória.** Se a lentidão continuar com a carga normal e houver encaixe compatível, apresentar o custo e a pequena parada. A montagem volta à bancada.
3. **Trocar a máquina.** Se a memória já atingiu o limite suportado, comparar o custo da substituição com o que a empresa pode pagar. Pular compras incompatíveis.

A confirmação repete o teste com a mesma quantidade de usuários. Se a memória crescer mesmo com a demanda estável, o jogo pode selecionar o caso A04, em que a causa está no programa. Em outra fase, a disputa persistente entre o banco e a aplicação pode justificar acrescentar um servidor (G02).

#### Reunião sobre o firewall · R09, S03 ou S07

> **Direção** — Alguns clientes não conseguem entrar. Precisamos comprar um firewall melhor?
>
> **Nancy** — Vou conferir onde os pedidos estão parando.

Uma ocorrência seleciona uma das situações abaixo. O jogador recebe a pista correspondente ao tocar no computador.

| O que o computador mostra | Balão da protagonista | Primeira decisão razoável |
| --- | --- | --- |
| A internet ficou cheia durante o envio de arquivos. | “Começou na hora da transferência. Podemos fazê-la mais tarde.” | Reagendar o envio. |
| Ainda há banda, mas o firewall chegou ao limite com acessos legítimos. | “A conexão dá conta. É o equipamento que não acompanha.” | Rever a carga e avaliar o equipamento. |
| A operadora confirma uma enxurrada de tráfego malicioso antes da entrada da empresa. | “O excesso já chega pelo link. Vamos pedir ajuda à operadora.” | Acionar a proteção do provedor. |

As três linhas são variações para o roteiro. Cada partida mostra apenas a situação observada. Uma suspeita de ataque exige confirmação. O jogo representa contenção e recuperação com ações defensivas curtas.

### Como saber se a mecânica ficou clara

- O jogador consegue identificar o objeto de interesse pela cena e compreender a pista sem pedir ajuda?
- Há um balão que explica a percepção de Nancy antes da primeira escolha?
- Cada sugestão tem relação com o que acabou de acontecer e há no máximo três soluções distintas?
- O toque certo em uma ocorrência simples devolve o jogador à sala sem exigir etapas extras?
- A tela deixa claro qual máquina será afetada, quanto será gasto e se alguém perderá acesso?
- Ao escolher uma medida temporária, o jogador entende o que voltou a funcionar e o que ainda pode acontecer?

O [catálogo de problemas e soluções](problemas-e-solucoes.md) contém as falas, condições e verificações de cada situação. É uma reserva de ideias. A seleção, a simplificação e a ordem de introdução dos casos ficam abertas para a primeira versão jogável.

## Evolução da empresa

### Por que os problemas acontecem

| Origem | Exemplo e consequência |
| --- | --- |
| Desgaste | A bateria perde autonomia. Um teste pode revelar a situação antes da queda de energia. |
| Crescimento | Mais clientes, dados e operações aumentam o uso do processador, da memória, do disco e da rede. |
| Decisão anterior | Uma segunda torre divide o trabalho, consome mais energia, aquece a sala e ocupa uma porta de rede. |
| Acontecimento externo | A operadora perde o sinal, a vila fica sem energia ou um fornecedor deixa de responder. A preparação da equipe muda o impacto. |

A dificuldade pode começar por objetos visíveis, passar por avisos simples, chegar a sintomas com causas distintas e, mais adiante, a decisões de expansão e dependências entre serviços. Evitar emergências em sequência e repetições sem aprendizado. Depois de uma intervenção, dar tempo para observar o efeito. Manter a casa e a vila como espaços de descanso.

### Do ajuste ao investimento

Os caminhos abaixo descrevem possibilidades de evolução ao longo da campanha. Cada ocorrência usa apenas o trecho relevante desse conjunto.

| Situação comprovada | Mudança possível | O que melhora e o que passa a exigir atenção |
| --- | --- | --- |
| Um programa deixou de responder | Reabrir o programa ou, se necessário, reiniciar a máquina afetada | Recupera a operação. Recorrência pede outra pista. |
| Uma peça falhou | Trocar o componente identificado | Recupera a capacidade que existia. Conferir a compatibilidade e o funcionamento. |
| A carga normal superou a capacidade | Mais RAM, disco maior ou mais rápido, CPU compatível | Escala vertical. Rever energia, refrigeração e limites da placa. |
| A plataforma chegou ao limite | Substituir a máquina | Permite crescer. Exige migração, teste dos dados e planejamento de parada. |
| Aplicação e banco disputam recursos | Instalar um segundo servidor e transferir o PostgreSQL para ele | Cada serviço passa a ter recursos próprios. Ambos continuam necessários e passam a depender da rede entre eles. |
| Uma instância não atende ao movimento | Colocar mais instâncias da aplicação atrás de um balanceador | Escala horizontal. Conferir a distribuição, o estado das instâncias e a capacidade do banco. |
| Uma falha ou manutenção derruba o serviço | Criar caminhos alternativos, instâncias de reserva e banco de contingência | Testar a troca, a recuperação e os pontos ainda compartilhados. Manter backups independentes. |
| Falta espaço, energia ou capacidade de operação | Comparar expansão local, datacenter externo, VPS, nuvem, serviços gerenciados e modelo híbrido | Contrapor compra inicial e manutenção própria a custos recorrentes, dependências e capacidade contratada. |

A evolução deve aparecer na arte. A primeira torre ganha peças, a segunda ocupa o espaço antes vazio e um rack pode organizar a expansão. Novos cabos, nobreak e climatização acompanham a estrutura. Recursos externos aparecem no painel e no quadro da equipe. Virtualização, Docker, Compose, automação, orquestração, Kubernetes e escalonamento automático são possibilidades para desafios posteriores.

### Orçamento e verificação

Antes de um investimento, mostrar em linguagem simples o saldo, o gasto imediato, a eventual despesa mensal, a duração e a interrupção prevista. Considerar compatibilidade, prazo, capacidade, risco de recorrência, impacto nos clientes e manutenção futura. O jogador pode avaliar uma compra proposta pela direção e justificar uma solução de menor custo.

**Exemplo de economia em teste.** Às 14h, a aplicação fica lenta. O painel mostra que a cópia diária usa o disco durante o pico. Nancy dispõe de 2.000 créditos fictícios. Pode mudar o horário do backup sem nova compra. Se o disco continuar sendo o gargalo, um SSD mais rápido poderia custar 650 créditos. Um servidor de 3.500 créditos excede o orçamento e não entra como compra disponível. No próximo ciclo, conferir a velocidade no horário de pico e o sucesso do backup no novo horário. Os valores servem para testar a decisão e ainda podem mudar.

Uma ação pode ser imediata, temporária, corretiva, preventiva ou estrutural. O retorno do serviço encerra uma emergência. Uma falha recorrente pode pedir correção posterior. A interface informa essa diferença com uma fala curta e um resultado observável.

## Decisões em aberto

| Tema | Já estabelecido | A decidir |
| --- | --- | --- |
| Identidade e serviço | Cyber Chief Game e SecretWare são nomes de trabalho. Existe uma aplicação pública. | Nomes finais, finalidade do serviço, seus usuários e impacto concreto das interrupções. |
| Vila e ambientes | Vila contemporânea, casa explorável, reunião, TI e sala técnica separada. | Nome da vila, mapa, cômodos, trajetos, identidade visual da empresa e objetos definitivos. |
| Personagens | Nome e personagem selecionáveis, protagonista na direção de TI, apoio de estágio e direção. | Personalização, nomes, gêneros, personalidades, cargos, quantidade de sócios e texto final dos diálogos. |
| Tecnologia fictícia | Uma torre local, rede empresarial própria e instalação visual. | Modelos, especificações, compatibilidade, capacidade inicial, indicadores e fornecedores. |
| Experiência | Exploração tranquila, investigação guiada e até três soluções pertinentes. | Seleção e simplificação dos casos, primeira ocorrência, frequência, dicas finais e balanceamento. |
| Tempo e recursos | Casa para descanso e decisões com orçamento. | Relógio, efeitos de descanso, economia, valores, despesas e duração das intervenções. |
| Produção | Android e iOS, pixel art 2D com referência no GBA e apoio de IA previsto com OpenClaw. | Motor, implementação, orientações suportadas, configuração dos controles, arte final e identidade sonora. |

### Histórico

| Versão | Data | Escopo |
| --- | --- | --- |
| 0.1 | 01/01/2027 | Concepção, equipe, infraestrutura e onze cenas até a exploração livre. |
| 0.2 | 01/01/2027 | Vila e casa, acontecimentos, evolução, custos e catálogo. A revisão aprovada inclui inspeção por toque, balões de percepção e soluções progressivas. |
| 0.3 | 01/01/2027 | Referência visual atualizada para Game Boy Advance (GBA). Novo guia de arte, interação, orientações de tela e edição dos controles. |
