#### Com a House Planner Language (HPL) você pode definir uma lista de cômodos e verificar a validade destes, analisando a estrutura básica de uma casa e a área disponível para a construção.
A linguagem foi projetada durante a discilplina de Construção de Compiladores 1, ministrada pelo professor Daniel Lucrédio **@dlucredio**, durante o Ensino Não Presencial Empergencial - 2020, da Universidade Federal de São Carlos (UFSCar), por:
* Luciana Oliveira de Souza Gomes **@lufscar**
* Vinicius de Oliveira Peixoto **@viniciuspeixoto**

![Logo](https://github.com/ViniciusPeixoto/House-Planner/blob/main/Logo/HPL%20%20Logo.gif)

#### Comandos na HPL:
* `construction blockname is` Definição de um módulo "blockname"
* `declare _identifier as Type;` Declaração de um identificador "_identifier" do tipo "Type"
* `define CONSTANT as NUMBER;` Definição uma constante "CONSTANT" como "NUMBER"
* `set UserType` Declaração de um novo tipo de identificador "UserType"
* `measureArea(_identifier);` Leitura da área em metros quadrados e atribuição ao cômodo _identifier
* `addRoom(_identifier);` Adição do cômodo _identifier na planta da casa
* `subRoom(_identifier);` Remoção do cômodo _identifier na planta da casa
* `createAlert(observações);` Escrita da string "obsvações"
* `buildHouse();` verificação de fim de código e retorno do resultado

#### Tipos de Dado: 
* **Módulo/ blockname**: usado para definir um módulo do programa, na forma do nome de um imóvel com todas as letra minúsculas Ex.: casa
* **Identificador / _IDENTIFIER_**: usado para os cômodos da casa, na forma: cadeia de caracteres iniciando com underline seguido de uma letra minúscula Ex.: _quartoDeHospedes1
* **Número / _NUMBER_**: usado para expressão da área em metros quadrados pelo usuário, na forma de número inteiro ou real (com ponto) Ex.: 506.87
* **Tipos Básicos / _basicType_**: usado para definir os cômodos essenciais para uma casa completa e simples, na forma das palavras reservadas destacadas abaixo:
> * **Bedroom**: Quarto 
> * **LivingRoom**: Sala 
> * **BathRoom**: Banheiro 
> * **Kitchen**: Cozinha
* **Tipo do Usuário / _USERTYPE_**: usado para definir novos tipos de cômodo, na forma de uma cadeia de letras com a inicial maiúscula e pelo menos uma letra minúscula Ex.:Lavanderia