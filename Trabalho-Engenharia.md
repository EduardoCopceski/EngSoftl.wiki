Welcome to the EngSoftl wiki!
Uma problemática comum em aplicativos de pedido de comida está relacionada à eficiência
e qualidade da entrega. Os usuários frequentemente enfrentam atrasos nas entregas de
alimentos, pedidos incorretos ou alimentos que não atendem às expectativas de qualidade.
Isso pode levar à insatisfação dos clientes e afetar a reputação do aplicativo. Resolver essa
questão envolve aprimorar a logística de entrega, garantir um rigoroso controle de qualidade
dos restaurantes parceiros e estabelecer uma comunicação eficaz entre os clientes, os
restaurantes e os entregadores.
Outra problemática relevante é a segurança das transações e dados dos clientes. Como os
aplicativos de entrega de alimentos envolvem informações pessoais, financeiras e de
localização dos usuários, eles se tornam alvos potenciais para ataques cibernéticos e
violações de dados. Garantir a segurança e a proteção das informações dos clientes é
essencial para construir confiança e manter a integridade do aplicativo. Isso requer
investimentos significativos em medidas de segurança cibernética e conformidade com
regulamentações de privacidade de dados, como o RGPD (Regulamento Geral de Proteção
de Dados).

@startuml
start
:Realizar Pedido;
:Verificar Disponibilidade do Restaurante;
if (Restaurante Disponível?) then (Sim)
:Preparar Pedido;

if (Pedido Preparado?) then (Sim)
:Chamar Entregador;
if (Entregador Aceitar?) then (Sim)
:Entregar Pedido;
if (Pedido Entregue?) then (Sim)
:Finalizar Pedido;
else (Não)
:Registrar Problema na Entrega;
endif
else (Não)
:Buscar Novo Entregador;
endif
else (Não)
:Informar Atraso ao Cliente;
endif
else (Não)
:Informar Indisponibilidade ao Cliente;
endif
:Garantir Segurança de Dados;
:Conformidade com Regulamentações de Privacidade;
stop
@enduml

@startuml
:Ator: --> (Caso de Uso 1)
:Ator: --> (Caso de Uso 2)
:Ator: --> (Caso de Uso 3)
(Caso de Uso 2) --> (Caso de Uso 4)
(Caso de Uso 2) --> (Caso de Uso 5)

(Caso de Uso 3) --> (Caso de Uso 6)
@enduml
![trabalho](https://github.com/EduardoCopceski/EngSoftl/assets/142616819/da1e8987-b0d6-4a3d-b6be-9fd733943717)
![trabalho 2](https://github.com/EduardoCopceski/EngSoftl/assets/142616819/99e1528f-bdb1-4c24-9faf-1ee16fcc1793)
