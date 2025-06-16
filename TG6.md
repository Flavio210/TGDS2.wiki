![Diagrama de Pacotes - Arquitetura Lógica - Classe UML](https://github.com/user-attachments/assets/a6e3fe10-a6c3-4973-95ea-150df9236d18)

O sistema foi constituído com base na arquitetura em camadas. O projeto está dividido em 4 camadas principais:

*  Apresentação.
*  Aplicação.
*  Negócio.
*  Persistência.

### Camada de Apresentação:
Responsável por lidar com a interação entre o usuário e o sistema.


* UIReservaSala: Tela que permite ao usuário realizar uma reserva.

* UIChecarSalas: Tela para consulta de disponibilidade de salas.


### Camada de Aplicação:
Atua como intermediária entre a interface e a lógica de negócio, coordenando os fluxos do sistema.


* ControladorReservas: Gerencia o processo de reserva.

* ControladorSalas: Gerencia a consulta de disponibilidade de salas.

### Camada de Negócio (Domínio):
Contém as regras de negócio, entidades e serviços principais do sistema.


* Reservas: Entidade que representa e valida o processo de reserva.

* Cliente: Representa um usuário do sistema.

* Sala: Representa uma sala disponível para reserva.

### Camada de Persistência:
Responsável pelo armazenamento e recuperação dos dados.


* DAOReservas

* DAOClientes

* DAOSalas


### Dependências:

### Apresentação → Aplicação:


UIReservaSala → ControladorReservas

UIChecarSalas → ControladorSalas

Essas dependências se apresentam porque as interfaces gráficas não incluem regras de negócio — elas somente registram as ações do usuário (como clicar em "Reservar") e as direcionam para os controladores da camada de aplicação, que são responsáveis por processar tais ações.


### Aplicação → Negócio:

ControladorReservas → Reservas

ControladorReservas → Cliente

ControladorReservas → Sala

ControladorSalas → Sala

Os controladores coordenam objetos capazes de criar regras de negócio:
O ControladorReservas coordena o processo de criação de uma reserva, porém a verificação da data e da disponibilidade é realizada pelo objeto Reserva e pelo objeto Sala. Já o ControladorSalas tem a capacidade de verificar as salas disponíveis utilizando as informações e as funções estabelecidas no objeto Sala.


### Negócio → Persistência:

Reservas → DAOReservas

Cliente → DAOClientes

Sala → DAOSalas

As entidades de negócio desconhecem o local ou a forma de armazenamento dos dados, mas necessitam manter ou pesquisar informações. Consequentemente, elas atribuem essa tarefa aos objetos DAO, que são projetados para interagir com o banco de dados.


