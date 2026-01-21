# Avaliação 1 de Laboratório de Banco de Dados (Instituição Bancária)

## Enunciado
- Considerando o domínio a seguir, montar a modelagem (Diagramas de Classe e ER)
para o ambiente ser desenvolvido em Java Web, que permita inserir Agências,
Clientes e Contas Bancárias (Contas Correntes e Contas Poupança), com a
camada view implementada em HTML ou algum Framework.
- Instituições Bancárias podem ter diversas agências pelo país e são armazenadas
por um código, um nome, um CEP e uma cidade. Clientes tem um CPF, um nome, e
a data da primeira conta no banco e uma senha. Um cliente pode ter várias contas
bancárias, tanto correntes, como poupanças. Uma conta pode ser conjunta (Até 2
pessoas) ou individual. Uma conta tem um código, data de abertura e saldo. Contas
correntes tem limites de crédito. Contas poupança tem percentual de rendimento
e dia de aniversário.
- Feitas todas em Stored Procedures, as regras para inserir, atualizar ou excluir um
aluno são:
  - O código da conta deve ser o código da agência, concatenado com os 3
últimos dígitos do CPF do titular (Se for conta conjunta, deve trazer os dois),
concatenado com um dígito verificador
  - O dígito verificador é a soma de todos os dígitos do RA (registro da agência) gerado anteriormente
e o resultado dividido por 5, por fim, pega-se apenas a parte inteira do resto
da divisão.
  - A senha do aluno para acesso ao acervo deve ser cadastrada pelo usuário e,
deve ter 8 caracteres, sendo que pelo menos 3 deles devem ser numéricos.
  - Clientes com contas conjuntas não podem ser excluídos da base. O sistema
deve permitir atualizar a senha do cliente, o saldo, o limite de crédito e o
percentual de rendimento da poupança. Outros atributos não podem ser
atualizados.
  - Um cliente novo deve preencher seus dados, o tipo de conta escolhida que
inicia com saldo zerado e limite de crédito em 500,00. Se for poupança, o dia
de aniversário padrão é dia 10, com início de rendimento em 1%.
  - Uma conta conjunta nova começa com o cadastro de um cliente.
  - Para se incluir um(a) companheiro(a) na conta conjunta, esta já precisa
existir e ter um cliente cadastrado. Deve se passar por uma tela de login e
senha para autorizar a inclusão de um cliente na conta conjunta.
  - Não é permitido incluir um(a) companheiro(a) na conta conjunta em uma
conta com saldo menor ou igual a zero. Salvo conta criada no mesmo dia.
- A aplicação web deve permitir o CRUD de Agência, Clientes e das Contas.
Para ver os dados das contas, o cliente deve fazer login e senha por chamada e
validação direta no BD (Não se deve usar Spring Security).
- Nessa avaliação, operações financeiras nas contas bancárias não são
consideradas.
- As modelagens devem estar em uma pasta chamada [doc](./doc) no projeto Java Web.

## Diagramas

### DIagrama Entidade Relacionamento (DER)
![DIagrama Entidade Relacionamento (DER)](./doc/DER.jpg)

### Diagrama de Classe de Projeto (VCP - Visão de Classes Participantes)
![Diagrama de Classes](./doc/VCP.jpg)


## Telas do Projeto

### Menu
<img width="513" height="100" alt="image" src="https://github.com/user-attachments/assets/5e6aea31-003a-4df2-8d50-d91c82bb5ab3" />

### Cadastro
<img width="1439" height="499" alt="image" src="https://github.com/user-attachments/assets/6012f278-7f7b-4f0c-b61d-c99329895d62" />

### Login
<img width="1439" height="269" alt="image" src="https://github.com/user-attachments/assets/058d1296-d0ff-477d-910f-6f4210d9b6e4" />

### Agências
<img width="1408" height="723" alt="image" src="https://github.com/user-attachments/assets/6b6f49b4-7df8-4e74-89b8-f2c4a690b63a" />

### Menu Cliente
<img width="1358" height="707" alt="image" src="https://github.com/user-attachments/assets/f1593d28-db9b-4669-b693-3a35e9ffbdb7" />

### Atualizar/Modificar Cliente
<img width="437" height="256" alt="image" src="https://github.com/user-attachments/assets/16bf9f70-52b0-4067-8241-b28a35cd4e22" />

### Contas Correntes
<img width="1278" height="306" alt="image" src="https://github.com/user-attachments/assets/a0138fae-6bd3-4320-8db5-211de8a0108b" />

### Contas Poupanças
<img width="1296" height="336" alt="image" src="https://github.com/user-attachments/assets/49f086d9-daf9-4719-8d3f-2a3ddaa2dfdc" />


<b> Créditos: [@GustavoPereira-DeV](https://github.com/GustavoPereira-Dev) (Projeto Java) e [@Joaoftito](https://github.com/Joaoftito) (Diagramação/Modelagem e SQL)
