* Controller: ControladorReserva() atua como controlador central de casos de uso relacionados à reserva. Ele coordena o processo entre a interface (TelaReserva()) e os objetos de negócio (SistemasSalas()). 

 

* Creator: ControladorReserva() é responsável por criar instâncias de SistemasSalas() porque ele possui todas as informações necessárias (cliente, sala, horário), seguindo o padrão Creator. 



* Information Expert: O objeto SistemaSalas() é responsável por verificar a disponibilidade da sala, pois é quem detém essa informação, aplicando o padrão Expert. 



* Low Coupling: Cada classe está especializada em seu papel, o que evita dependências desnecessárias entre objetos — por exemplo, o Cliente não acessa diretamente o SistemaSalas. 



* High Cohesion: Os objetos têm responsabilidades bem definidas e coesas: TelaReserva apenas exibe e coleta dados; ControladorReserva coordena; SistemaSalas cuida da lógica de disponibilidade. 

[Diagrama de Sequencia_ Reservar Sala.pdf](https://github.com/user-attachments/files/20319712/Diagrama.de.Sequencia_.Reservar.Sala.pdf)

![image](https://github.com/user-attachments/assets/63d3b30b-00c1-4aec-8522-8d2c1747fa45)

