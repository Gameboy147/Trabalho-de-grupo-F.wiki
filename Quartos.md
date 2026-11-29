## Quartos
Este módulo permite gerir o inventário de quartos do hotel, incluindo as suas características, disponibilidade e histórico de ocupação.

### Estrutura de dados

Os quartos são armazenados numa lista de dicionários denominada quartos.
Cada dicionário contém os seguintes campos:

|id | Número de identificação do quarto.|
|-- | -- |
|```tipo``` | Categoria do quarto (Standard, Superior ou Suite).|
|```cama``` | Tipo de cama existente no quarto. |
|```estado``` | Estado atual do quarto. |
|```historico``` | Lista de hóspedes que ocuparam o quarto.|

### Estados possíveis dos quartos

- Disponível – o quarto encontra-se livre para ocupação.
- Ocupado – o quarto encontra-se ocupado por um hóspede.
- Manutenção – o quarto não está disponível devido a trabalhos de manutenção.

### Funcionalidades disponíveis

|Opção | Funcionalidade | Descrição|
|-- | -- | --|
|1 | Visualizar quartos | Apresenta todos os quartos e respetivos detalhes.|
|2 | Adicionar quarto | Regista um novo quarto no inventário.|
|3 | Editar estado | Altera o estado de um quarto.|
|4 | Consultar histórico | Apresenta os hóspedes associados a um quarto.|
|5 | Remover quarto | Elimina um quarto do inventário.|
|0 | Voltar | Regressa ao menu principal.|

### Funções principais

- ```_encontrar_quarto(id_quarto)```: procura um quarto através do seu identificador.
- ```listar_quartos()```: apresenta o inventário completo.
- ```criar_quarto()```: adiciona um novo quarto.
- ```editar_estado_quarto()```: altera o estado de um quarto e pode registar um novo hóspede.
- ```ver_historico_quarto()```: consulta o histórico de ocupação.
- ```remover_quarto()```: remove um quarto.
- ```menu_quartos()```: controla o menu de gestão de quartos.

[Página principal](Home)