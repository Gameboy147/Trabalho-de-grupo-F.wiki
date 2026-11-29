## Funcionários

Este módulo permite gerir os colaboradores do hotel, incluindo os seus dados pessoais, funções, salários e horários de trabalho.

### Estrutura de dados

Os funcionários são armazenados numa lista chamada ```Dados_Funcionarios```.
Cada funcionário é representado por uma lista com seis elementos:

|Posição | Informação|
|-- | --|
|0 | Nome|
|1 | Idade|
|2 | Número de telemóvel|
|3 | Função|
|4 | Salário|
|5 | Horário|

### Funções disponíveis

O programa dá sete funções profissionais:

|Código | Função|
|-- | --|
|1 | Rececionista|
|2 | Limpeza|
|3 | Serviço de quartos|
|4 | Cozinheiro|
|5 | Empregado de mesa|
|6 | Segurança|
|7 | Manutenção|

### Funcionalidades disponíveis

|Opção | Funcionalidade | Descrição|
|-- | -- | --|
|1 | Ver funcionários | Apresenta todos os funcionários registados.|
|2 | Criar funcionário | Regista um novo funcionário.|
|3 | Editar funcionário | Permite alterar os dados de um funcionário.|
|4 | Eliminar funcionário | Remove um funcionário após confirmação.|
|5 | Sair | Regressa ao menu principal.|

### Funções principais
- ```guardar_funcionarios()```: guarda os dados no ficheiro JSON.
- ```carregar_funcionarios()```: carrega os funcionários existentes.
- ```inserir_funcionarios()```: regista um novo funcionário.
- ```ver_funcionarios()```: apresenta a lista de funcionários.
- ```editar_funcionario()```: permite alterar os dados.
- ```eliminar_funcionario()```: elimina um funcionário.
- ```menu_funcionarios()```: apresenta o menu de gestão.

[Página principal](Main)