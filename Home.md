**Com a House Planner Language (HPL) você pode definir uma lista de cômodos e:**
* **Verificar a validade analisando a estrutura básica de uma casa.**
* **Verificar a validade quanto à área disponível para a construção. [1]** *Dica: Defina a constante `MAX `em seu programa.*
* **Verificar o cálculo da Taxa do INSS na construção civil, prevista em Lei. [2]** *Dica: Defina a constante `CUB `em seu programa.*
* **Realizar todas essas verificações para diferentes cenários dentro de um mesmo programa.** *Dica: Use o comando `buildHouse();` a cada cenário possível.*
***

A linguagem foi projetada durante a discilplina de Construção de Compiladores 1, ministrada pelo *professor Daniel Lucrédio* **@dlucredio**, durante o Ensino Não Presencial Empergencial - 2020, da *Universidade Federal de São Carlos (UFSCar)*, pelos estudantes de computação:
* *Luciana Oliveira de Souza Gomes* **@lufscar**
* *Rafael Rodrigues Bordin* **@bordax**
* *Vinicius de Oliveira Peixoto* **@viniciuspeixoto**

[Para acessar o vídeo de apresentação da HPL clique aqui :)](https://youtu.be/2j2d1EjllL4)

![Logo](https://github.com/ViniciusPeixoto/House-Planner/blob/main/image/HPL%20%20Logo.gif)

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

***

#### Observações:
**[1]** Para consultar o Custo Unitário Básico (CUB) atual [CLIQUE AQUI!](http://www.cub.org.br/)


**[2]** Trecho da Lei nº 12.995/2014, que determina retenção de 3,5% de INSS na Construção Civil:

> Art. 7o Até 31 de dezembro de 2014, contribuirão sobre o valor da receita bruta, excluídas as vendas canceladas e os descontos incondicionais concedidos, em substituição às contribuições previstas nos incisos I e III do art. 22 da Lei
nº 8.212, de 24 de julho de 1991, à alíquota de 2% (dois por cento):
(...) § 6o No caso de contratação de empresas para a execução dos serviços referidos no caput, mediante cessão de mão de obra, na forma definida pelo art. 31 da Lei no 8.212, de 24 de julho de 1991, e para fins de elisão da responsabilidade solidária prevista no inciso VI do art. 30 da Lei no 8.212, de 24 de julho de 1991, a empresa contratante deverá reter 3,5% (três inteiros e cinco décimos por cento) do valor bruto da nota fiscal ou da fatura de prestação de
serviços.