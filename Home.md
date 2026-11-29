# 1. Introdução

O projeto consiste no desenvolvimento de uma aplicação de consola em Python para a gestão de um estabelecimento hoteleiro.

A aplicação permite gerir quatro áreas fundamentais do funcionamento de um hotel:
- Gestão de quartos;
- Gestão de clientes;
- Gestão de reservas;
- Gestão de funcionários.
O sistema foi desenvolvido através de vários módulos independentes, cada um responsável por uma área específica. A navegação é feita através de menus na consola, permitindo ao utilizador executar diferentes operações de forma simples e organizada.

# 2. Estrutura do projeto

A aplicação está dividida em cinco ficheiros Python:

- ```main.py``` (Principal)
  - Controla o menu principal e encaminha o utilizador para os diferentes módulos.

- [```quartos.py```](Quartos)
  - Responsável pela gestão dos quartos e pelo histórico de ocupação.

- [```clientes.py```](Clientes)
  - Responsável pelo registo e gestão dos clientes.

- [```reservas.py```](Reservas)
  - Responsável pela criação e gestão das reservas.

- [```Funcionarios.py```](Funcionários)
  - Responsável pela gestão dos funcionários do hotel.

Ficheiros utilizados para guardar os dados de forma persistente:

- ```lista_clientes.json```
- ```lista_reservas.json```
- ```Dados_Funcionarios.json```

# 3. Tecnologias e bibliotecas utilizadas

O projeto foi desenvolvido utilizando a linguagem Python e algumas das suas bibliotecas integradas.

- Python - Linguagem de programação utilizada no desenvolvimento.
- json - Leitura e escrita dos dados em ficheiros JSON.
- os - Verificação da existência dos ficheiros.
- datetime.date - Manipulação de datas e cálculo da duração das reservas.

# 4. Como executar a aplicação

Para executar o programa, é necessário ter o Python instalado no computador.

Passos para iniciar:
1. Guardar todos os ficheiros Python na mesma pasta.
2. Garantir que os módulos têm os nomes utilizados nos imports.
3. Abrir um terminal nessa pasta.
4. Executar o comando: ```python main.py```
5. O menu principal será apresentado na consola.
6. Escolher a área de gestão pretendida através do número correspondente.