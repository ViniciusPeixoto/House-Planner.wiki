## Como Usar?

Você precisa:
1.  Baixar ou clonar este repositório na sua máquina local
2.  Ter instalada a IDE Apache NetBeans IDE 12.0 (ou equivalente)
3.  Abrir o projeto na sua IDE e "construir" o projeto, na IDE sugerida basta clicar no botão "clean and build" simbolizado por um martelo e uma vassoura
4.  Escrever o seu programa na linguagem HPL num arquivo .txt 
5.  Uma outra opção para o ítem 4 seria utilizar os exemplos disponíveis na pasta **Teste** deste projeto
6.  Abrir o seu prompt de comando e usar o seguinte comando, com as modificações sugeridas no ítem 7:
> `java -jar "C:\CAMINHO\House-Planner\house-planner\target\house-planner-1.0-SNAPSHOT-jar-with-dependencies.jar" "C:\CAMINHO\PROGRAMA.txt" "C:\CAMINHO\SAIDA.txt"`

7. Não se esqueça de substituir **CAMINHO**, **respectivamente**, pelo caminho até o diretório do **projeto**, até seu **programa** e até o local onde a **saída** deve ser salva. Também substitua **PROGRAMA** pelo **nome** **do** **seu** **programa** salvo e SAIDA para o nome desejado para o arquivo de saída.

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
#### Análise Semântico:
O analisador semântico pode identificar os seguintes erros: 
* Declaração de um indentificador já existente
* Uso de um identificador não declarado
* Uso de um tipo não declarado
#### Geração de Código: 
Ao rodar o código é gerada uma tabela com os cômodos validados e as seguintes infos pra cada cômodo:
* Nome: IDENTIFIER
* Tipo: type
* Área: NUMBER
