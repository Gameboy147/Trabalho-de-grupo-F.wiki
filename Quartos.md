## Quartos
Este módulo permite gerir o inventário de quartos do hotel, incluindo as suas características, disponibilidade e histórico de ocupação.

### Estrutura de dados

Os quartos são armazenados numa lista de dicionários denominada quartos.
Cada dicionário contém os seguintes campos:

|id | Número de identificação do quarto.|
|-- | -- |
|tipo | Categoria do quarto (Standard, Superior ou Suite).|
|cama | Tipo de cama existente no quarto. |
|estado | Estado atual do quarto. |
|historico | Lista de hóspedes que ocuparam o quarto.|

### Estados possíveis dos quartos

- Disponível – o quarto encontra-se livre para ocupação.
- Ocupado – o quarto encontra-se ocupado por um hóspede.
- Manutenção – o quarto não está disponível devido a trabalhos de manutenção.

### Funcionalidades disponíveis