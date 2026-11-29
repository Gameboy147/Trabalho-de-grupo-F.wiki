## Reservas

Este módulo permite criar, consultar, editar e remover as reservas efetuadas pelos clientes.
É uma das componentes fundamentais da aplicação, pois permite organizar as estadias dos hóspedes.

### Estrutura de dados

As reservas são armazenadas numa lista chamada ```dados_reservas```.
Cada reserva é representada por uma lista com nove elementos:

|Posição | Informação | Descrição|
|-- | -- | --|
|0 | Nome | Nome da pessoa que efetuou a reserva.|
|1 | Check-in | Data de chegada.|
|2 | Check-out | Data de saída.|
|3 | Duração | Número de dias da estadia.|
|4 | Hora de chegada | Hora prevista de chegada.|
|5 | Tipo de quarto | Categoria do quarto reservado.|
|6 | Quarto | Número do quarto reservado.|
|7 | Preço | Valor total da reserva.|
|8 | Pedidos | Pedidos especiais do cliente.|

### Funcionalidades disponíveis

|Opção | Funcionalidade | Descrição|
|-- | -- | --|
|1 | Inserir reserva | Regista uma nova reserva.|
|2 | Ver reservas | Consulta as reservas por diferentes critérios.|
|3 | Editar reserva | Altera os dados de uma reserva.|
|4 | Remover reserva | Elimina uma reserva após confirmação.|
|5 | Sair | Regressa ao menu principal.|

### Funções principais

- ```guardar_reservas()```: guarda as reservas no ficheiro JSON.
- ```carregar_reservas()```: carrega os dados das reservas.
- ```mostrar_reservas(ordem)```: apresenta as reservas ordenadas.
- ```inserir_reserva()```: regista uma nova reserva.
- ```ver_reservas()```: permite escolher o critério de consulta.
- ```editar_reserva()```: altera os dados de uma reserva.
- ```remover_reserva()```: elimina uma reserva.
- ```menu_reservas()```: controla o menu de reservas.

### Ordenação das reservas

O utilizador pode consultar as reservas segundo três critérios:
- Por data: ordenação através do campo de duração, conforme o código implementado.
- Por nome: ordenação alfabética pelo nome do cliente.
- Por quarto: ordenação através do último campo da reserva.

### Cálculo automático da duração

A aplicação utiliza a biblioteca datetime, especificamente a classe date, para calcular automaticamente o número de dias da estadia.

O cálculo é realizado através da diferença entre a data de check-out e a data de check-in.

[Página principal](Main)