Neste tutorial será criado, com instruções passo a passo, um pequeno compilador, ou para ser mais preciso um interpretador, para expressões numéricas.

Neste interpretador serão aceitas espressões com números, as quatro operações básicas e parênteses. Multiplicação e divisão deverão ter prioridade maior que adição e subtração.

Serão detalhadas as especificações léxica e sintática, será implementado o analisador semântico e por fim será feito um programa para testar os analisadores.

##  Primeiros Passos 

Assim que se abre o GALS, ele está pronto para a criação de um analisador léxico e sintático em conjunto. Se você for em Ferramentas -> Opções você podera configurar isso.

Entre as opções disponíveis estão:

* Quais analisadores gerar (léxico, sintático ou ambos)
* Em que linguágem gerar código (Java, C++ ou Delphi)
* Nomes das classes geradas
* Forma de entrada do analizador léxico
* Técnica utilizada pelo analisador sintático

Para este tutorial serão feitos o analisador léxico e o sintático, e os exemplos de código serão em Java, mas em alguns casos serão também dados exemplos em C++ e em Delphi para mostrar as diferênças.

## Especificação Léxica

A primeira coisa a se fazer em uma especificação léxica e saber quais os tokens que deverão ser reconhecidos pelo analisador.

Como neste exemplo vão ser precisos números, operadores e parênteses, já é possível ter uma idéia de quais tokens serão precisos:

* NUMERO
* \+
* \-
* \*
* /
* (
* )

Antes de especificar de fato os _tokens_, é preciso notar que a especificação léxica é dividida em duas partes: Definições Regulares e Definição dos _Tokens_.

Os _tokens _são definidos na segunda parte. Nas definições regulares são definidas expressões auxiliáres, para serem utilizadas na definição dos _tokens_.

### Definições Regulares

Pare este exemplo será feira apenas a seguinte definição:

    D : [0-9]

Esta definição diz que D (digito) é qualquer letra entre 0 e 9.

### Tokens

Os tokens para este exemplo são definidos da seguinte forma:

    "+"
    "-"
    "*"
    "/"
    "("
    ")"
    NUMERO : {D}+
     : [\s\t\n\r]*

Primeiro são definidos os operadores. Uma grupo de caracteres entre aspas define um tokens cuja representação é a de string entre aspas.

Em seguida é definido NUMERO. Para este token é fornecida uma expressão regular para representá-lo. Nesta expressão é utilizada a definição regular anteriormente definida. Um NUMERO é um D (digito) repetido uma ou mais vezes. Para utilizar uma definição deve-se colocá-la entre { e }.

Por fim é descrita uma expressão sem um token associado. Isto indica ao analisador que ele deve ignorar esta expressão sempre que encontrá-la. Neste caso devem ser ignorados espaço em branco (\s), tabulação (\t) e quebra de linha (\n e \r).

Especificação Sintática

Implementação do Semântico

Criando um programa de teste