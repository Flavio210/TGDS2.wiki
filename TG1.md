Tg1 Cenário de negócio, concepção do sistema e modelo de caso de uso

Cenário de Negócio / Concepção - Sistema de Gestão de Reservas para Coworking:

Nos anos recentes, a adoção do trabalho remoto e a expansão do setor freelancer têm contribuído para a ascensão dos espaços de coworking. Esses ambientes proporcionam uma opção versátil para empresas e trabalhadores autônomos que desejam um local de trabalho colaborativo e bem organizado. Contudo, o aumento da procura apresenta desafios para a administração desses espaços, especialmente em relação à organização de reservas, ao controle de ocupação e à gestão eficiente dos pagamentos.


O Problema ou Oportunidade Percebida:

Vários escritórios de coworking ainda utilizam abordagens manuais ou planilhas antigas para administrar as reservas, o que leva a sobreposições de horários, reservas em duplicidade e complicações na supervisão da utilização dos espaços. Ademais, a ausência de um sistema centralizado para controlar pagamentos e cobranças pode acarretar prejuízos financeiros e prejudicar a experiência dos usuários.


Razão ou Justificativa:

A ideia de desenvolver um sistema de gerenciamento de reservas para espaços de coworking aparece como uma alternativa para aprimorar a gestão desses locais. Um sistema eficiente poderá minimizar a probabilidade de falhas humanas, proporcionar uma navegação mais tranquila para os usuários e oferecer uma visão estratégica aos gestores, favorecendo a tomada de decisões e elevando a rentabilidade do empreendimento.


Descrição Sucinta do Produto de Software:

A solução proposta consistirá em uma plataforma online acessível pela internet, permitindo que os usuários verifiquem a disponibilidade de salas, façam reservas de maneira independente, monitorem seus históricos de uso e administrem pagamentos. Para os gestores, a plataforma contará com funcionalidades para controle de acesso, criação de relatórios e gestão financeira integrada. Haverá uma seção específica para a equipe de suporte, destinada a gerenciar solicitações e ajudar clientes que enfrentam dificuldades.


Clientes, Usuários e Envolvidos/Impactados com o Produto:
   
   •Clientes: Profissionais autônomos, freelancers, pequenas empresas e startups que utilizam os espaços de coworking para reuniões, eventos e trabalho diário.
   
   •Usuários: Clientes cadastrados, administradores do coworking (responsáveis pela gestão do espaço e tomada de decisões) e equipe de suporte (responsável por auxiliar clientes em dificuldades).
  
   •Envolvidos/Impactados: Proprietários do espaço, que buscam maximizar a rentabilidade e a ocupação das salas, além de parceiros comerciais e fornecedores de serviços.


Critérios de Qualidade para o Produto:
   
   •Usabilidade: Interface intuitiva, acessível e responsiva, garantindo que usuários de diferentes níveis de familiaridade com tecnologia possam navegar 
   sem dificuldades.
   
   •Segurança: Proteção de dados sensíveis dos usuários, criptografia nas transações financeiras e controle rigoroso de acessos.
   
   •Confiabilidade: Alta disponibilidade do sistema para evitar interrupções no acesso ou problemas durante o uso.
   
   •Escalabilidade: Capacidade de se adaptar ao crescimento do negócio, permitindo incluir novos espaços, salas ou serviços futuramente.
   
   •Eficiência: Processos automatizados para reduzir a carga operacional dos administradores e evitar conflitos de agenda.


Atores e seus Casos de Uso:
   
   1.Usuário Cliente:

   •Realizar login e logout
   
   •Consultar disponibilidade de salas
   
   •reserva de sala
  
   •Cancelar reserva
   
   •Consultar histórico de reservas
   
   •Efetuar pagamento da reserva
   
   •Solicitar suporte técnico

  
   2.Administrador:

   •Gerenciar usuários (CRUD)
   
   •Monitorar transações financeiras
   
   •Gerenciar reservas (confirmar, alterar ou cancelar)
   
   •Configurar salas e horários disponíveis

   
   3.Equipe de Suporte:
   
   •Receber e responder a solicitações de suporte técnico
   
   •Auxiliar na recuperação de contas e senhas
   
   •Mediar conflitos de agendamento entre clientes


Descrição Casos de uso Resumida:

Realizar login e logout (Usuário Cliente):
O usuário insere suas credenciais no sistema. O sistema checa as informações, fornece acesso e possibilita a navegação. Após utilizar o sistema, o usuário faz logout e a sessão é encerrada.

Consultar disponibilidade de salas (Usuário Cliente):
O usuário indica a data e o horário desejados para checar as salas disponíveis. O sistema apresenta as opções que estão livres para reserva.

Reserva de sala (Usuário Cliente):
O usuário seleciona uma sala que esteja disponível, determina o período de utilização e confirma a reserva. O sistema anota a reserva e bloqueia o horário selecionado.

Cancelar Reserva (Usuário Cliente):
O usuário acessa seu histórico de reservas, seleciona a reserva que deseja cancelar e confirma a operação. O sistema efetua o cancelamento da reserva e libera o horário que tinha sido reservado anteriormente.

Consultar histórico de reservas (Usuário Cliente): 
O usuário entra em seu perfil e visualiza todo o histórico das reservas que fez. O sistema apresenta a lista completa.

Efetuar pagamento da reserva (Usuário Cliente): 
O usuário seleciona um método de pagamento, fornece os dados necessários e confirma a operação. O sistema verifica o pagamento e confirma a reserva.

Solicitar suporte técnico (Usuário Cliente): 
O usuário acessa a seção de suporte, explica sua necessidade e envia a solicitação. O sistema registra a solicitação e encaminha à equipe de suporte.

Gerenciar usuários e permissões (Administrador):
O administrador registra, modifica ou remove usuários, designando diferentes níveis de acesso. O sistema atualiza as informações conforme solicitado.

Monitorar transações financeiras (Administrador): 
O administrador verifica o histórico das transações financeiras e confere os pagamentos efetuados. O sistema mostra os registros completos.

Gerenciar reservas (confirmar, alterar ou cancelar) (Administrador): 
O administrador revisa reservas pendentes, faz mudanças ou cancela reservas quando necessário. O sistema atualiza as informações de forma automática.

Configurar salas e horários disponíveis (Administrador): 
O administrador modifica a disponibilidade das salas e os horários em que estão abertas. O sistema altera os dados conforme as novas configurações.

Receber e responder a solicitações de suporte técnico (Equipe de Suporte):
A equipe acessa os pedidos de suporte feitos pelos usuários e fornece respostas conforme necessário. A interação é registrada pelo sistema.

Auxiliar na recuperação de contas e senhas (Equipe de Suporte):
A equipe recebe pedidos para recuperar contas ou redefinir senhas. O sistema confirma a identidade do usuário e faz a redefinição de acesso.

Mediar conflitos de agendamento entre clientes (Equipe de Suporte):
A equipe examina os conflitos de agendamento que os clientes relatam e sugere soluções apropriadas. A resolução acordada é registrada pelo sistema.

[Caso de Uso Critico.xlsx](https://github.com/user-attachments/files/19304283/Caso.de.Uso.Critico.xlsx)

![image](https://github.com/user-attachments/assets/7024d31a-9157-4699-82b0-32c811536795)

