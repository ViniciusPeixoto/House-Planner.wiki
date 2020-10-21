#### Com a HPL você pode definir uma lista de cômodos e verificar a validade destes, analisando a estrutura básica de uma casa e a área disponível para a construção.
![Logo](https://drive.google.com/file/d/1I-BSMcdGRBYSMsZ8eOGJEmjdYa0bCgYT/view?usp=sharing)

A linguagem foi projetada durante a discilplina de Construção de Compiladores 1, ministrada pelo professor Danieal Lucrédio **@dlucredio**, durante o Ensino Não Presencial Empergencial - 2020, da Universidade Federal de São Carlos (UFSCar), por:
* Luciana Oliveira de Souza Gomes **@lufscar**
* Vinicius de Oliveira Peixoto **@viniciuspeixoto**

#### Comandos na HPL:
* `construction blockname is` Definição de um módulo "blockname"
* `declare _identifier as Type;` Declaração de um identificador "_identifier" do tipo "Type"
* `define CONSTANT as NUMBER;` Definição uma constante "CONSTANT" como "NUMBER"
* `set UserType` Declaração de um novo tipo de identificador "UserType"
* `measureArea(_identifier);` Leitura da área e atribuição ao cômodo _identifier
* `addRoom(_identifier);` Adição do cômodo _identifier na planta da casa
* `subRoom(_identifier);` Remoção do cômodo _identifier na planta da casa
* `createAlert(observações);` Escrita da string "obsvações"
* `buildHouse();` verificação de fim de código e retono do resultado

#### Tipos de Dado: 
* **Identificador / _IDENTIFIER_**: usado para os cômodos da casa, na forma: underline + string iniciando em letra minúscula
* **Número / _NUMBER_**: usado para expressão da área, na forma de número inteiro ou real (com ponto)
* **Tipos Básicos / _basicType_**: usado para definir os cômodos essenciais para uma casa completa e simples
> * **Bedroom**: Quarto 
> * **LivingRoom**: Sala 
> * **BathRoom**: Banheiro 
> * **Kitchen**: Cozinha
* **Tipo do Usuário / _USERTYPE_**: usado para definir novos tipos de cômodo