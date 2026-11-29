## Clientes

Este módulo permite gerir os dados pessoais e os contactos dos clientes do hotel.

### Estrutura de dados

Os clientes são armazenados numa lista chamada ```dados_clientes```.
Cada cliente é representado por uma lista com quatro elementos:

|Posição | Informação|
|-- | --|
|0 | Nome|
|1 | Número de ID civil|
|2 | Email|
|3 | Número de telemóvel|

### Funcionalidades disponíveis

|Opção | Funcionalidade | Descrição|
|-- | -- | --|
|1 | Inserir cliente | Regista um novo cliente.|
|2 | Ver clientes | Consulta todos os clientes ou pesquisa por nome ou ID civil.|
|3 | Editar cliente | Altera os dados de um cliente.|
|4 | Remover cliente | Elimina um cliente após confirmação.|
|5 | Sair | Regressa ao menu principal.|

### Funções principais
- ```guardar_clientes()```: guarda os clientes no ficheiro JSON.
- ```carregar_clientes()```: carrega os clientes guardados.
- ```mostrar_clientes(filtro)```: apresenta todos os clientes ou filtra os resultados.
- ```inserir_cliente()```: recolhe os dados e regista um novo cliente.
- ```ver_clientes()```: permite escolher o tipo de consulta.
- ```editar_cliente()```: permite modificar os dados existentes.
- ```remover_cliente()```: elimina um cliente.
- ```menu_clientes()```: apresenta o menu de gestão.

### Pesquisa de clientes

A aplicação dá três formas de consulta:
1. Visualizar todos os clientes.
2. Pesquisar clientes pelo nome.
3. Pesquisar clientes pelo número de ID civil.

Na edição, os campos deixados em branco mantêm os valores anteriores.

[Página principal](Home)