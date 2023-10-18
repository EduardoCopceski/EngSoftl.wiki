# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ 
# ESCOLA POLITÉCNICA


Gerenciador de Agendamento


## Equipe (engenheiro e desenvolvedores):		
   Prof. Radamés Pereira
   Estudante: Eduardo Copceski

	
### Chapecó, 18 de outubro de 2023.
1. Introdução
1.1 Resumo do Projeto
Um Sistema de Aplicativo de Pedido de Comida é uma ferramenta essencial em ambientes onde a conveniência de encomendar refeições de restaurantes é fundamental. Este sistema computacional permite que clientes façam pedidos de comida de maneira eficiente, simplificando o processo de escolha de pratos, personalização de pedidos e acompanhamento da entrega. Através de uma interface intuitiva, os usuários podem navegar pelo menu, personalizar seus pedidos, efetuar pagamentos e receber atualizações em tempo real sobre o status do pedido. Além disso, a capacidade de integração com sistemas de rastreamento de entregas oferece uma experiência ainda mais conveniente. Em resumo, um Sistema de Aplicativo de Pedido de Comida simplifica a experiência de pedido de comida e melhora a conveniência tanto para clientes quanto para restaurantes.

1.2 Plataforma de Desenvolvimento (Equipamento dos Desenvolvedores e Ferramentas de Software)
O desenvolvimento do Sistema de Aplicativo de Pedido de Comida utilizará as seguintes tecnologias e ferramentas:

Linguagem de Programação: Node.js e TypeScript serão as linguagens principais para o desenvolvimento, proporcionando um código mais robusto e de fácil manutenção.
Framework de Front-End: Vue.js será empregado para criar a interface do sistema, aproveitando sua capacidade de construir interfaces de usuário interativas.
Framework de Back-End: Express.js será utilizado como o framework do lado do servidor para facilitar o desenvolvimento das API's e lógica de negócios.
Banco de Dados: O PostgreSQL será o sistema de gerenciamento de banco de dados escolhido para armazenar e gerenciar os dados do sistema.
Ferramentas de Desenvolvimento: Para a gestão do código-fonte e colaboração entre a equipe, serão usadas ferramentas de controle de versão, como Git e GitHub.

1.3 Plataforma de Operação (Equipamento do Cliente/Usuário do Sistema)
Os usuários do Sistema de Aplicativo de Pedido de Comida poderão acessá-lo a partir de diversos dispositivos, incluindo smartphones, tablets e computadores. A plataforma de operação abrange:

Dispositivos de Acesso: O sistema estará acessível através de aplicativos móveis em smartphones, bem como em navegadores web em computadores e tablets, permitindo que os usuários escolham a plataforma de sua preferência.
Sistemas Operacionais: O sistema será compatível com os principais sistemas operacionais móveis, como Android e iOS, além de oferecer suporte para navegadores web em sistemas operacionais desktop.
Navegadores Web: A versão baseada em navegador do sistema será otimizada para funcionar perfeitamente nos principais navegadores, como Google Chrome, Mozilla Firefox, Safari e Microsoft Edge.
Conexão à Internet: A operação do sistema dependerá de uma conexão à internet para acessar o menu dos restaurantes, efetuar pedidos e rastrear entregas.

1.5 Perspectiva do Produto
1.5.1 Modos de Operação (Meios de Acesso ao Sistema/Arquitetura do Sistema)
O Sistema de Aplicativo de Pedido de Comida terá diversos modos de operação, proporcionando flexibilidade de acesso e uso. Estes modos incluem:

Aplicativo Móvel: Os clientes poderão baixar e usar um aplicativo móvel dedicado para realizar pedidos de comida, personalizar suas escolhas e acompanhar as entregas em tempo real.
Navegador Web: A versão baseada em navegador permitirá que os clientes acessem o sistema diretamente de seus navegadores da web em dispositivos móveis e computadores, sem a necessidade de instalar um aplicativo.
Pedido Personalizado: Os usuários terão a opção de personalizar seus pedidos, escolhendo pratos, ingredientes e opções de entrega de acordo com suas preferências.
Acompanhamento em Tempo Real: O sistema oferecerá a capacidade de rastrear entregas em tempo real, permitindo que os clientes saibam exatamente quando suas refeições serão entregues.

1.6 Funções do Produto (Funções Básicas)
O Sistema de Aplicativo de Pedido de Comida desempenhará as seguintes funções principais:

R1.1 - Navegar pelo Menu: Os clientes podem visualizar o menu dos restaurantes, explorar pratos disponíveis e obter informações detalhadas sobre cada item.

R1.2 - Personalizar Pedidos: Os clientes têm a capacidade de personalizar seus pedidos, escolhendo ingredientes, modificando pratos e definindo preferências de entrega.

R1.3 - Efetuar Pagamentos: Os clientes podem efetuar pagamentos de forma segura através do sistema, usando diferentes métodos de pagamento, como cartões de crédito e carteiras digitais.

R1.4 - Rastrear Entregas: O sistema permite que os clientes rastreiem suas entregas em tempo real, fornecendo atualizações sobre o status da entrega e a localização do entregador.

R1.5 - Histórico de Pedidos: Os clientes podem acessar um histórico de pedidos anteriores para facilitar a reordenação de pratos favoritos.

R1.6 - Avaliações e Comentários: Os clientes podem avaliar os restaurantes e pratos, bem como deixar comentários e feedback para melhorar a qualidade do serviço.

1.7 Características dos Usuários (Identificação da Formação dos Usuários para Suas Especialidades no Uso do Sistema)
As características dos usuários esperados para o Sistema de Aplicativo de Pedido de Comida variarão, incluindo:

Perfil do Usuário: Os usuários podem ser clientes comuns que desejam fazer pedidos de comida de restaurantes locais.

Frequência de Uso: A frequência de uso pode variar de pedidos esporádicos a pedidos diários, dependendo das necessidades dos usuários.

Experiência em Tecnologia: Os usuários podem ter diferentes níveis de experiência em tecnologia, desde iniciantes que usam aplicativos de pedidos de comida pela primeira vez até especialistas em aplicativos móveis.

Preferências de Comida: As preferências de comida dos usuários variarão, incluindo restrições alimentares, preferências culturais e dietas específicas.

Localização: Os usuários estarão localizados em diferentes áreas geográficas, e o sistema deverá atender às suas necessidades de entrega com base em suas localizações.
2.2.1 Diagramas de Casos de Uso (Modelo UML de Casos de Uso)
Diagrama de Casos de Uso do Sistema de Aplicativo de Pedido de Comida
Aqui está o diagrama de casos de uso para o Sistema de Aplicativo de Pedido de Comida, representado no Modelo UML:

Diagrama de Casos de Uso

Atores:

Cliente (Usuário)
Administrador do Restaurante
Sistema de Pagamento
Casos de Uso:

Pesquisar Restaurantes
Visualizar Menu
Adicionar Itens ao Carrinho
Personalizar Pedido
Efetuar Pagamento
Rastrear Entrega
Gerenciar Menu (Administrador do Restaurante)
Gerenciar Pedidos (Administrador do Restaurante)
Processar Pagamentos (Sistema de Pagamento)
Relações:

O Cliente realiza os casos de uso: Pesquisar Restaurantes, Visualizar Menu, Adicionar Itens ao Carrinho, Personalizar Pedido, Efetuar Pagamento e Rastrear Entrega.
O Administrador do Restaurante realiza os casos de uso: Gerenciar Menu e Gerenciar Pedidos.
O Sistema de Pagamento realiza o caso de uso: Processar Pagamentos.
Neste diagrama de casos de uso, representamos as principais interações entre os atores e o sistema de aplicativo de pedido de comida.

2.2.2 Fluxos dos Casos de Uso (Casos de Uso Expandidos e Diagramas de Atividades)
Nesta seção, descreveremos os fluxos dos casos de uso para o Sistema de Aplicativo de Pedido de Comida.

Caso de Uso: Pesquisar Restaurantes
Diagrama de Atividades
Início:

O Cliente inicia o processo de pesquisa de restaurantes.
Ações:

O Cliente insere critérios de pesquisa (localização, tipo de culinária, avaliações etc.).
O sistema processa os critérios e recupera uma lista de restaurantes correspondentes.
O sistema exibe a lista de restaurantes encontrados para o Cliente.
Fim:

O Cliente visualiza os restaurantes disponíveis e pode escolher um restaurante para continuar com o pedido.
Caso de Uso: Adicionar Itens ao Carrinho
Diagrama de Atividades
Início:

O Cliente selecionou um restaurante e deseja adicionar itens ao seu carrinho.
Ações:

O Cliente navega pelo menu do restaurante.
O Cliente seleciona itens que deseja adicionar ao carrinho.
O sistema atualiza o carrinho com os itens selecionados.
O Cliente pode continuar adicionando mais itens ou prosseguir para o pagamento.
Fim:

O Cliente conclui a seleção de itens e pode prosseguir para personalizar o pedido e efetuar o pagamento.