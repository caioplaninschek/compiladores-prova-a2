# Exercícios teóricos para estudar para A2 — Compiladores

> Origem: `Exercicios teoricos para estudar para A2.pdf` (2 páginas, só texto). Transcrição literal dos 21 enunciados; o PDF não traz respostas.

## Página 1

**1.** Em linguagens de programação, diferentes características podem ser associadas aos elementos que compõem um programa. Explique o que são atributos de um elemento da linguagem e apresente exemplos de informações que podem estar associadas a uma variável ou função.

**2.** Após a análise sintática, o compilador precisa verificar se o programa, embora estruturalmente correto, possui significado válido segundo as regras da linguagem. Explique o papel da análise semântica nesse processo e apresente exemplos de problemas que podem ser identificados nessa etapa.

**3.** Explique o que é verificação de tipos (type checking) e qual sua importância durante a compilação. Apresente exemplos de situações em que operações envolvendo tipos de dados incompatíveis podem gerar erros semânticos.

**4.** As linguagens de programação oferecem diferentes categorias de tipos de dados. Explique a diferença entre tipos primitivos e tipos compostos, apresentando exemplos de cada categoria. Comente também a relação entre os tipos numéricos oferecidos por uma linguagem e as representações de dados disponibilizadas pela arquitetura do computador.

**5.** Explique a finalidade da tabela de símbolos em um compilador. Quais informações normalmente precisam ser armazenadas para cada identificador declarado no programa? Apresente exemplos de como essas informações podem ser utilizadas durante a compilação.

**6.** Considere uma linguagem que permite a declaração de variáveis em blocos aninhados, nos quais uma variável pode ter o mesmo nome de outra declarada em um bloco externo. Explique como o compilador deve proceder para controlar essas declarações e determinar qual delas está sendo referenciada em cada ponto do programa.

**7.** Descreva como podem ser implementadas operações de inserção, consulta e remoção de identificadores em uma tabela de símbolos que trabalha com escopos aninhados. Explique especificamente o que deve acontecer quando um bloco é encerrado e por que uma declaração de um escopo interno não deve eliminar definitivamente uma declaração de mesmo nome pertencente a um escopo externo. Não é necessário mostrar código.

**8.** Existem diferentes estruturas de dados que podem ser utilizadas para implementar uma tabela de símbolos. Compare listas lineares, árvores de busca e tabelas de hashing, considerando principalmente o custo das operações de inserção e consulta. Justifique qual dessas estruturas costuma ser uma escolha adequada para essa finalidade.

**9.** Durante a execução de um programa, a memória pode ser organizada em diferentes regiões, cada uma com uma finalidade específica. Explique a função das seguintes regiões:

- a) Área de código (code/text).
- b) Área de dados globais e estáticos.
- c) Pilha de execução (stack).
- d) Área de alocação dinâmica (heap).

**10.** Explique como funciona a alocação de memória em um ambiente de execução baseado em pilha. Em sua resposta, aborde a relação entre chamadas de funções, variáveis locais, argumentos e registros de ativação.

## Página 2

**11.** O que é um registro de ativação? Descreva sua finalidade e explique quais informações podem estar armazenadas nele durante a execução de uma função.

**12.** Explique a função do ponteiro de quadros (frame pointer) no ambiente de execução. Como ele auxilia o acesso às variáveis locais e aos parâmetros de uma função?

**13.** Compare um ambiente de execução com alocação estática e outro baseado em pilha de execução. Considere como ocorre a reserva de memória para variáveis locais, como são tratadas as chamadas de funções e quais são as consequências para a implementação de recursividade.

**14.** Explique o que é uma representação intermediária (Intermediate Representation – IR) e qual sua importância na arquitetura de um compilador. Por que utilizar uma representação intermediária pode facilitar a tradução de uma linguagem de programação para diferentes arquiteturas de computadores?

**15.** O código de três endereços é uma forma de representação intermediária bastante utilizada em compiladores.

- a) Explique o formato geral de uma instrução desse tipo.
- b) Apresente um exemplo de instrução de três endereços que represente uma operação aritmética.
- c) Explique por que expressões complexas precisam ser divididas em várias instruções mais simples.

**16.** Considere a expressão:

```text
x = (a+b)*(c-d)
```

Apresente uma possível sequência de instruções em código de três endereços para representá-la. Explique a finalidade dos nomes temporários utilizados na sequência.

**17.** Na geração de código intermediário, é comum utilizar rótulos associados a determinadas instruções. Explique a finalidade desses rótulos e como eles são empregados na representação de estruturas de controle, como condicionais e laços de repetição.

**18.** Em determinadas representações intermediárias, utiliza-se os símbolos & e * associados a uma variável ou identificador. Explique o significado dessas notações e sua utilidade na representação de operações que envolvem endereços de memória.

**19.** Considere uma variável composta por vários elementos do mesmo tipo, armazenados sequencialmente na memória, como ocorre com os vetores em C. Explique como o compilador pode determinar o endereço de um elemento a partir do endereço inicial da estrutura, do índice solicitado e do tamanho de cada elemento. Apresente a fórmula utilizada e um exemplo numérico.

**20.** Em uma estrutura de registros (struct), os campos podem possuir tipos e tamanhos diferentes. Explique como o compilador determina a posição de um campo na memória a partir do endereço inicial da estrutura. O que representa o deslocamento (offset) de um campo?

**21.** A geração de código de máquina não depende exclusivamente das características da linguagem de programação utilizada. Explique quais fatores relacionados ao programa e ao ambiente computacional precisam ser considerados nessa etapa da compilação. Comente a influência da arquitetura do processador, do sistema operacional e da organização do ambiente de execução.
