# Cyber Chief Game · Direção visual e controles

[Apresentação](../README.md) · [Documento de design](game-design.md) · [Catálogo de problemas](problemas-e-solucoes.md)

**Design v0.3 · 1º de janeiro de 2027 · Android e iOS**

A referência principal são os RPGs de **Pokémon do Game Boy Advance (GBA)**. Uma pessoa deve conseguir reconhecer a casa de Nancy, encontrar a entrada da SecretWare e perceber que há algo diferente na sala técnica antes de abrir qualquer menu. O desenho do lugar faz parte da investigação.

Este guia sintetiza **12 capturas fornecidas para o projeto**. Nove mostram o jogo em detalhe. Três mostram a relação entre a imagem e o celular, com o aparelho em pé, deitado e no modo de edição dos controles. As referências estão reunidas por função, sem reproduzir as capturas no repositório público.

| Para consultar | Pergunta de design |
| --- | --- |
| [Leitura das referências](#leitura-das-referências) | O que faz esse mundo parecer habitável e fácil de explorar? |
| [Arte do Cyber Chief Game](#arte-do-cyber-chief-game) | Como desenhar a vila, os personagens e a empresa? |
| [Conversa e investigação](#conversa-e-investigação) | Como passar de uma pista visual a uma decisão? |
| [Controles no celular](#controles-no-celular) | Onde ficam os polegares e o que precisa permanecer visível? |
| [Revisão do protótipo](#revisão-do-protótipo) | Como verificar se as escolhas funcionam em uma tela pequena? |

**O que já está definido.** Pixel art 2D original, câmera superior, vila contemporânea, caminhada em quatro direções, objetos examináveis, falas curtas e investigação guiada. A escolha de controles, a orientação inicial, as medidas e a paleta final dependem de protótipos. As imagens estáticas permitem estudar composição e hierarquia. Velocidade, duração das animações e resposta ao toque precisam ser experimentadas no jogo.

## Leitura das referências

### A imagem permite antecipar o próximo passo

A câmera olha de cima, com ruas horizontais e verticais. Vemos os telhados e o chão, mas também as fachadas, as portas e a frente dos móveis. Assim, mesmo um prédio pequeno tem uma entrada reconhecível. O personagem costuma ocupar a região central, com espaço suficiente para enxergar onde o caminho continua.

Os percursos ficam claros pela diferença entre piso e vegetação. A repetição de árvores, cercas e arbustos desenha limites. Uma interrupção na fileira indica passagem. Flores, placas e mudanças de pavimento ajudam a lembrar uma esquina. O piso tem poucos detalhes de alto contraste, enquanto personagens e entradas se destacam.

Dentro das construções, as paredes do fundo ficam visíveis e a parede próxima ao jogador dá lugar à visão do cômodo. Tapetes marcam o centro de uma sala ou a saída. O espaço vazio em torno de mesas e balcões indica de qual lado é possível conversar ou examinar algo. Plantas, relógios, quadros e objetos domésticos sugerem a rotina de quem usa o lugar.

### Personagens que se leem à distância

Os personagens têm cabeça grande em relação ao corpo, contorno escuro, poucos detalhes no rosto e áreas de cor bem separadas. Cabelo, roupa e um acessório ajudam a reconhecer a mesma pessoa de costas ou de perfil. Duas pessoas voltadas uma para a outra já parecem estar conversando antes que a primeira fala apareça.

A profundidade vem da sobreposição. Uma copa pode encobrir parte de quem passa atrás dela. Sombras curtas ligam os objetos ao chão. É possível entender qual elemento está mais perto sem girar a câmera.

### A interface acompanha o tipo de atividade

| Situação observada | O que organiza a leitura |
| --- | --- |
| Explorar | O mapa ocupa quase toda a imagem. O centro permanece livre de painéis permanentes. |
| Conversar | Uma caixa clara, de borda colorida e cantos arredondados, ocupa aproximadamente o quarto inferior da imagem. Uma ou duas linhas e um pequeno marcador indicam quando há mais texto. Os interlocutores continuam visíveis. |
| Pedir ajuda | Uma lista curta de perguntas tem cursor visível. Um quadro separado explica o item selecionado. Uma legenda apresenta os comandos disponíveis. |
| Tomar uma decisão | A tela de confronto separa o elemento em foco, os indicadores, a pergunta e as ações. Barras, valores e rótulos permitem uma leitura rápida. |

Uma aplicação direta dessa última composição é a inspeção de um servidor. A peça em foco ocupa o espaço principal, o indicador mostra o que mudou e a parte inferior recebe a decisão. O projeto continua sendo um RPG de gestão de TI.

## Arte do Cyber Chief Game

### Escala, cor e acabamento

Para um primeiro estudo, experimentar uma área de **15 por 10 módulos** de 16 pixels, equivalente a 240 × 160 pixels de desenho. Essa régua serve para comparar proporções em um quadro horizontal de 3:2. O motor pode ampliar a imagem e desenhar texto e comandos em resolução diferente para preservar a leitura no celular.

- Reservar aproximadamente um módulo de chão para cada pessoa. A cabeça pode avançar sobre o módulo acima. Fazer a colisão acompanhar os pés para que Nancy consiga chegar perto da mesa.
- Começar com caminhos públicos de dois a três módulos livres. Deixar pelo menos uma posição acessível diante de cada objeto interativo. Verificar a passagem com outro personagem por perto.
- Desenhar com grupos de pixels nítidos, áreas de luz e sombra simples e contornos mais fortes nas silhuetas importantes. Testar ampliação sem borrão e sem tremor durante a caminhada.
- A malha fina sobre as capturas, as faixas pretas, o relógio do telefone e a barra do sistema ficam fora da arte do cenário. Um eventual filtro de tela retrô é uma escolha separada.

| Função | Direção de cor para o primeiro estudo |
| --- | --- |
| Caminhos e pisos | Pedra clara, areia e madeira mel. Texturas discretas atrás de quem caminha. |
| Vegetação | Verde suave no chão, copas mais claras em cima e verdes profundos nas bases. |
| Lugares de referência | Uma cor de telhado, marquise ou detalhe de fachada por destino, acompanhada de uma forma distinta. |
| Casa e sala de TI | Tons quentes, plantas e tecidos. Reservar uma cor própria para os objetos pessoais de Nancy. |
| Sala de servidores | Azul acinzentado, metal e vidro. Luzes pequenas mostram a atividade sem dominar a sala. |
| Texto e alertas | Fundo claro e letras escuras nas falas. Símbolo, palavra e contraste acompanham a cor de cada estado. |

### Um mundo que ensina pelo cenário

| Espaço | O que deve ser reconhecido primeiro | Como orientar a exploração |
| --- | --- | --- |
| Vila | Caminho entre a casa, a praça e a empresa | Usar uma árvore, um canteiro ou uma placa em cada mudança importante de direção. Deixar as entradas voltadas para um caminho visível. |
| Casa | Um lugar para descansar | Diferenciar a entrada com um detalhe doméstico. Dentro, deixar acesso à cama, à geladeira e à televisão. Um livro aberto ou uma caneca pode sugerir quem mora ali. |
| SecretWare | A entrada de uma empresa pequena | Criar fachada e sinal próprios. Manter a porta identificável mesmo sem ler o nome. |
| Sala de reuniões | Quem participa da conversa | Distribuir as cadeiras em torno da mesa e deixar à vista o lugar de Nancy, quem fala e a saída. |
| Sala de TI | Duas mesas, a bancada e a janela para a sala técnica | Deixar um trajeto desimpedido da mesa de Nancy à torre. Uma luz visível pelo vidro pode chamar atenção antes de qualquer aviso escrito. |
| Sala de servidores | A torre e o caminho dos cabos | Usar silhuetas diferentes para torre, roteador e nobreak. Preservar espaço para a segunda máquina. Quando a empresa crescer, ocupar esse espaço de maneira visível. |

Para personagens, desenhar primeiro as vistas de frente, costas e perfil. Testar se Nancy, a pessoa que faz estágio e um morador continuam distinguíveis sem nomes acima da cabeça. Usar orientação do corpo e uma pequena pausa antes da fala. A animação de repouso, o piscar de uma luz e o movimento da ventilação devem ajudar a perceber uma mudança de estado.

Na passagem de um ambiente a outro, manter a relação entre a porta e a posição de chegada. Ao voltar de uma inspeção, conservar o personagem junto ao objeto. Assim o jogador reconhece o lugar mesmo depois de sair de uma tela ampliada.

## Conversa e investigação

### Falar sem perder o cenário

Combinar os balões do [roteiro](game-design.md#investigação-guiada) com a caixa inferior das referências. Um balão próximo ao personagem pode conter uma reação curta, como “Ué…”. Quando a fala precisa de mais espaço, abrir uma caixa na base da área de jogo com o nome de quem fala. Exibir uma forma por vez.

Se o personagem estiver junto à borda inferior, ajustar o enquadramento ou mover a caixa para manter a pista visível. Testar frases em português com acentos e nomes compridos. Quebrar por ideia, de preferência em uma ou duas linhas por vez. Um marcador indica continuação. O jogador escolhe quando avançar.

### A ajuda acompanha a dúvida

O comando “Por quê?” já previsto no design pode abrir diretamente uma explicação curta. Quando houver mais de uma dúvida útil, experimentar uma lista com foco visível e uma prévia da resposta. Os títulos abaixo ilustram a linguagem proposta.

| Pergunta | Exemplo de resposta para um alerta de armazenamento |
| --- | --- |
| Onde eu olho? | “Veja quanto espaço ainda está livre no disco.” |
| Como faço isso? | “Chegue perto do servidor e escolha Armazenamento.” |
| O que é o SSD? | “É a peça que guarda programas e dados, mesmo com a máquina desligada.” |

Fechar a ajuda devolve o foco à mesma escolha. Os controles de ajuda e de retorno ficam visualmente separados das soluções.

### Do detalhe à escolha

Na montagem física, ampliar a placa ou o gabinete, destacar a peça selecionada e manter o encaixe livre para o dedo. Na instalação de software, trocar a bancada por ícones com uma legenda curta e uma confirmação. Na investigação, mostrar o objeto, um indicador relevante e a pergunta atual. Usar barra junto com nome e valor quando a quantidade ajudar a decidir.

**Exemplo de aplicação · H12, monitor apagado.** Este estudo de interface usa um caso do [catálogo](problemas-e-solucoes.md#componentes-do-servidor). A ordem dos incidentes continua aberta.

| O que o jogador percebe | Resposta da interface |
| --- | --- |
| O monitor está escuro. A luz da torre continua piscando. | Ao se aproximar, aparece “Examinar monitor”. |
| O jogador examina o equipamento. | A vista ampliada mostra o monitor e a indicação de energia. A torre continua identificável ao fundo. |
| O estagiário pergunta se o servidor caiu. | Nancy comenta “Meu celular ainda abre o site. Vamos olhar a tela primeiro.” |
| É hora de agir. | A primeira ação é “Conferir cabo e ligar monitor”. Se a imagem voltar, encerrar o caso. |
| O teste aponta defeito no monitor. | Só nessa variante, oferecer “Trocar monitor”, mostrar o custo e aguardar confirmação. |
| A imagem volta. | Retornar à sala com o monitor ligado e indicar que o atendimento continuou durante a intervenção. |

Mostrar uma ação provável primeiro. Quando a situação justificar, oferecer uma segunda ou terceira ação. O limite é de três soluções por ocorrência. Se uma ação afetar os clientes, nomear o equipamento e a interrupção antes da confirmação.

## Controles no celular

As capturas completas mostram duas camadas. O quadro de pixel art contém o mundo, as falas, as escolhas e a ajuda. O emulador acrescenta os botões virtuais e o editor. Os elementos de navegação do telefone pertencem ao sistema operacional. Essa distinção orienta o que vale a pena adaptar.

### Retrato e paisagem

| Aspecto | Celular em pé · retrato | Celular deitado · paisagem |
| --- | --- | --- |
| Quadro observado | A imagem horizontal fica acima dos controles e ocupa a largura disponível. | A imagem horizontal fica centralizada, com espaço livre nas laterais. |
| Direcional | Quatro direções abaixo do cenário, à esquerda. | Sob o polegar esquerdo, avançando um pouco sobre a borda do cenário. |
| Botões de ação | A e B em diagonal à direita. A fica mais alto e mais à direita. | A mesma relação em diagonal acompanha o polegar direito. |
| Outros controles | L e R acima dos grupos principais. Controles auxiliares e menu ocupam a área restante. | L e R acima dos polegares. O menu fica próximo ao canto inferior direito. |
| Cuidado para o protótipo | Verificar se o texto continua legível ao reduzir o cenário à largura do aparelho. | Preservar os cantos das caixas de diálogo e o alcance de objetos próximos às bordas. |

Em ambas as capturas, o quadro do jogo mantém uma proporção próxima de **3:2**. Usar isso como referência de composição. Prototipar as duas orientações sem esticar os sprites. Aproveitar as margens disponíveis e respeitar recortes de câmera, barras do sistema e áreas de gestos. Deixar o centro útil livre para a personagem e o objeto que ela observa.

### Mapeamento proposto para testar

| Comando | Exploração | Menus, conversa e inspeção |
| --- | --- | --- |
| Direcional | Caminhar e virar em quatro sentidos. | Mudar o foco entre opções ou peças. |
| A | Conversar ou examinar o alvo destacado ao alcance. | Avançar a fala ou confirmar a escolha destacada. |
| B | Fechar uma interação aberta. | Voltar um nível ou cancelar antes da confirmação. |
| Toque direto | Examinar o objeto próximo, conforme o GDD. | Selecionar, arrastar ou encaixar. Oferecer seleção de origem e destino para quem preferir. |
| Menu | Acessar opções e ajuda. | Retomar a atividade do mesmo ponto. |

Os botões L e R e os símbolos auxiliares aparecem no emulador. Seus usos no projeto permanecem em aberto. Começar os testes com o menor conjunto que permita jogar. Ocultar controles de caminhada durante a montagem se eles cobrirem conectores. Uma ação confirmada pelo toque deve ter o mesmo resultado que a confirmação pelo direcional e A.

### Personalização dos botões

A referência mostra um modo de edição com o fundo escurecido, instrução central, controles em destaque e comandos separados para restaurar e concluir. É possível segurar e arrastar os controles para alterar posição e tamanho.

Para o Cyber Chief Game, experimentar o seguinte fluxo em **Opções → Controles**.

1. Pausar a interação atual e manter uma prévia do cenário ao fundo.
2. Permitir que o jogador segure e arraste o botão ou grupo desejado. Mostrar uma alça de tamanho ao selecionar.
3. Indicar quando um comando encobre outro, sai da área alcançável ou esconde a fala de Nancy. Permitir testar o alcance antes de salvar.
4. Oferecer **Restaurar padrão**, **Cancelar** e **Concluir**. Restaurar afeta somente o desenho dos controles. Cancelar conserva a configuração anterior.
5. Ao concluir, salvar a disposição e retornar ao mesmo ponto da atividade.

**Sugestões adicionais para validação.** Testar transparência ajustável e perfis separados para retrato e paisagem. A preferência por essas funções e o suporte definitivo às duas orientações serão avaliados durante a prototipagem.

## Revisão do protótipo

| Teste | Critério de leitura e jogabilidade |
| --- | --- |
| Percorrer a vila sem setas | Reconhecer a própria casa, a empresa e as respectivas portas por forma, caminho e detalhes locais. |
| Entrar na sala de TI | Encontrar a mesa, a bancada e a sala técnica. Conseguir chegar à porta com o estagiário presente. |
| Conversar junto a uma borda | Ler o texto em português, identificar quem fala e ver a pista ao mesmo tempo. |
| Testar um incidente simples | Perceber o sinal mesmo sem som ou cor, agir uma vez e ver no cenário o que mudou. |
| Abrir e fechar a ajuda | Retomar a mesma escolha sem repetir a conversa nem gastar recursos. |
| Montar uma peça | Ver a origem e o encaixe sem que o polegar ou o direcional escondam a confirmação. |
| Comparar retrato e paisagem | Manter proporções, botões alcançáveis, texto legível e centro visível nas duas propostas. |
| Editar controles | Mover e redimensionar, cancelar, restaurar e salvar sem perder a posição do personagem. |

**Primeiro estudo visual sugerido.** Desenhar a mesma sala de TI tranquila e com o monitor apagado, mantendo a torre visível pela divisória. Se a diferença sugerir onde investigar antes de aparecer uma explicação, a arte já estará ajudando a ensinar.
