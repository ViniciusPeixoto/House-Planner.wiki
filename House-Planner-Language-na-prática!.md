## Como Usar?

Para programar em HPL ou testar um programa na nossa linguagem, você deve:
1.  Baixar ou clonar este repositório na sua máquina local
2.  Ter instalada a IDE Apache NetBeans IDE 12.0 (ou equivalente) e o java como sua variável de ambiente JAVAHOME
3.  Abrir o projeto na sua IDE e "construir" o projeto, na IDE sugerida basta clicar no botão "clean and build" simbolizado por ícone que contém um martelo e uma vassoura
4.  Escrever o seu programa na linguagem HPL num arquivo .txt 
> *  Uma outra opção para o ítem 4 seria utilizar os exemplos disponíveis na pasta **Teste** deste projeto
5.  Abrir o seu prompt de comando e usar o seguinte comando, com as modificações sugeridas abaixo:
> `java -jar "C:\CAMINHO\House-Planner\house-planner\target\house-planner-1.0-SNAPSHOT-jar-with-dependencies.jar" "C:\CAMINHO\PROGRAMA.txt" "C:\CAMINHO\SAIDA.txt"`

> * Não se esqueça de substituir **CAMINHO**, **respectivamente**, pelo caminho até o diretório do **projeto**, até seu **programa** e até o local onde a > **saída** deve ser salva. Também substitua **PROGRAMA** pelo **nome** **do** **seu** **programa** salvo e SAIDA para o nome desejado para o arquivo de saída. Um exemplo de comando após a substituição, seria:

> `java -jar "C:\House-Planner\house-planner\target\house-planner-1.0-SNAPSHOT-jar-with-dependencies.jar" "C:\House-Planner\Testes\teste_1.txt" "C:\House-Planner\Testes\Saidas\out_teste_1.html"`

> * No exemplo acima, assumimos que você está com o projeto na sua pasta raíz do disco C e que você tem como entrada o teste_1.txt e como saída o arquivo out_teste_1.html

## Como Funciona?
A HPL é definida por uma gramática, explicada na página Home desta Wiki, e pode ser encontrada no arquivo HP.g4 dentro deste projeto.
O compilador da lingúagem é composto por 3 analisadores (léxico, sintático e semântico) e por um gerador de código.
#### Análise Léxica:
O analisador léxico pode identificar os seguintes erros: 
* Simbolo não indentificado
* Cadeia não fechada
#### Análise Sintática:
O analisador sintático pode identificar os seguintes erros: 
* Operação entre tipos de dados diferentes
* Comandos incompletos
#### Análise Semântica:
O analisador semântico pode identificar os seguintes erros: 
* Declaração de um indentificador já existente
* Uso de um identificador não declarado
* Uso de um tipo não declarado
#### Geração de Código: 
Ao executar o código é gerada uma página html contendo os erros encontrados ou uma tabela contendo a área total, o cálculo da taxa do INSS e os cômodos validados com as seguintes informações:
* Nome: IDENTIFIER Ex.: _quartoDeHospedes
* Tipo: type Ex.: Bedroom
* Área: NUMBER Ex.: 10.5