**Com a House Planner Language (HPL) você pode definir uma lista de cômodos e:**
* **Verificar a validade analisando a estrutura básica de uma casa.**
* **Verificar a validade quanto à área disponível para a construção.** *Dica: Defina a constante `MAX `em seu programa.*
* **Verificar o cálculo da Taxa do INSS sobre a construção civil desejada.** *Dica: Defina a constante `CUB `em seu programa.*
* **Realizar todas essas verificações para diferentes cenários dentro de um mesmo programa.** *Dica: Use o comando `buildHouse();` a cada cenário possível.*
***

A linguagem foi projetada durante a discilplina de Construção de Compiladores 1, ministrada pelo *professor Daniel Lucrédio* **@dlucredio**, durante o Ensino Não Presencial Empergencial - 2020, da *Universidade Federal de São Carlos (UFSCar)*, pelos estudantes de computação:
* *Luciana Oliveira de Souza Gomes* **@lufscar**
* *Rafael Rodrigues Bordin* **@bordax**
* *Vinicius de Oliveira Peixoto* **@viniciuspeixoto**


![Logo](https://github.com/ViniciusPeixoto/House-Planner/blob/main/Logo/HPL%20%20Logo.gif)

***

#### Comandos na HPL:
* **`construction blockname is`** Definição de um módulo "blockname"
* **`declare _identifier (NUMBER) as Type;`** Declaração de um identificador "_identifier" do tipo "Type" com área total "NUMBER"
* **`define CONSTANT as NUMBER`** Definição de uma constante "CONSTANT" como "NUMBER"
* **`set UserType`** Declaração de um novo tipo de identificador "UserType"
* **`measureArea(_identifier);`** Leitura da área em metros quadrados e atribuição/atualização ao cômodo _identifier
* **`addRoom(_identifier);`** Adição do cômodo _identifier na planta da casa
* **`subRoom(_identifier);`** Remoção do cômodo _identifier na planta da casa
* **`createAlert(observações);`** Escrita da string "obsvações"
* **`buildHouse();`** verificação de fim da construção e retorno do resultado (pode ser usado várias vezes, para verificar vários cenários)

#### Tipos de Dado: 
* **Módulo/ blockname**: usado para definir um módulo do programa, na forma do nome de um imóvel com todas as letra minúsculas Ex.: casa
* **Identificador / _IDENTIFIER_**: usado para os cômodos da casa, na forma: cadeia de caracteres iniciando com underline seguido de uma letra minúscula Ex.: _quartoDeHospedes1
* **Número / _NUMBER_**: usado para expressão da **área em metros quadrados** pelo usuário, na forma de número inteiro ou real (com ponto) Ex.: 506.87
* **Tipos Básicos / _basicType_**: usado para definir os cômodos essenciais para uma casa completa e simples, na forma das palavras reservadas destacadas abaixo:
> * **`Bedroom`**: Quarto 
> * **`LivingRoom`**: Sala 
> * **`BathRoom`**: Banheiro 
> * **`Kitchen`**: Cozinha
* **Tipo do Usuário / _USERTYPE_**: usado para definir novos tipos de cômodo, na forma de uma cadeia de letras com a inicial maiúscula e pelo menos uma letra minúscula Ex.:Lavanderia

#### Dicas:
1. Para consultar o Custo Unitário Básico (CUB) atual [CLIQUE AQUI!](http://www.cub.org.br/)