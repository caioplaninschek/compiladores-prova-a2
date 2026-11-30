# Exercícios para a prova A2 — Compiladores (enunciados e respostas)

> Origem: compilação de `Exercicios A2.pdf` (1 página, só enunciados) e `Exercicios A2 - Respostas.pdf` (3 páginas, enunciados com as respostas em verde). Os enunciados dos dois PDFs são idênticos. As respostas estão como aparecem no PDF; as tabelas de memória viraram tabelas Markdown, e as setas do desenho estão descritas em "Leitura do diagrama". O que estiver marcado como **Observação** não está no PDF.

## Exercício 1 — Gramática de atributos (página 1 dos dois PDFs)

### Enunciado

Considere a gramática a seguir para declarações simples em Pascal:

```text
decl → var-lista : tipo
var-lista → var-lista , id | id
tipo → integer | real
```

Escreva a gramática de atributos para o tipo de uma variável.

### Resposta

| Regra gramatical | Regra semântica |
|---|---|
| decl → var-lista : tipo | var-lista.dtipo = tipo.dtipo |
| var-lista1 → var-lista2 , id | id.dtipo = var-lista1.dtipo<br>var-lista2.dtipo = var-lista1.dtipo |
| var-lista → id | id.dtipo = var-lista.dtipo |
| tipo → integer | tipo.dtipo = inteiro |
| tipo → real | tipo.dtipo = real |

**Observação:** o atributo `dtipo` nasce em `tipo` (pelas regras de `integer` e `real`) e desce para a lista de variáveis e, dela, para cada `id`. Os índices 1 e 2 em `var-lista1` e `var-lista2` só distinguem as duas ocorrências do mesmo não terminal na mesma regra.

## Exercício 2 — Ambiente de execução após entrar no bloco A (páginas 1 e 2 das respostas)

### Enunciado

Apresente uma organização possível para o ambiente de execução para o programa em C a seguir após entrar no bloco A na função g.

```c
int a[10];
char *s = "hello";
void g(char *s) {
  char c = s[0];
  A:{ int a[5];
      ...
  }
}
int main(void) {
  g(s);
  return 0;
}
```

### Resposta

Memória de cima para baixo, como no desenho (a coluna da esquerda é o rótulo que aparece fora da célula):

| Rótulo | Conteúdo | Região |
|---|---|---|
| a[0] | | Área global |
| a[1] | | Área global |
| a[2] | | Área global |
| a[3] | | Área global |
| a[4] | | Área global |
| a[5] | | Área global |
| a[6] | | Área global |
| a[7] | | Área global |
| a[8] | | Área global |
| a[9] | | Área global |
| s | 'h' | Área global |
| | 'e' | Área global |
| | 'l' | Área global |
| | 'l' | Área global |
| | 'o' | Área global |
| | \0 | Área global |
| | | Registro de ativação de main() |
| s | Contém endereço base de s (global) | Registro de ativação de g() |
| | Vinculação de controle | Registro de ativação de g() |
| | Endereço de retorno | Registro de ativação de g() |
| c | 'h' | Registro de ativação de g() |
| a[0] | | Registro de ativação de g() |
| a[1] | | Registro de ativação de g() |
| a[2] | | Registro de ativação de g() |
| a[3] | | Registro de ativação de g() |
| a[4] | | Registro de ativação de g() |
| sp | | (fora das regiões marcadas) |

**Leitura do diagrama:** o desenho tem duas setas.

- Da célula `s` do registro de g() (o parâmetro) sai uma seta para a célula `s` da área global, a que guarda `'h'`: o parâmetro aponta para o início da string "hello".
- Da célula "Vinculação de controle" sai uma seta para a célula do registro de ativação de main(): a vinculação de controle aponta para o registro de quem chamou g().

**Observação:** `sp` marca o topo da pilha, logo depois do último local do bloco A. O `a[5]` do bloco A fica no registro de g() e esconde o `a[10]` global dentro do bloco. O registro de main() aparece como uma única célula vazia, porque main() não tem variáveis locais.

## Exercício 3 — Pilha de registros de ativação durante "b = c + c;" (página 2 das respostas)

### Enunciado

Apresente a pilha de registros de ativação para o programa a seguir, mostrando as vinculações de controle durante a execução da instrução "b = c + c;".

```c
int a;
int duplica(int c) {
    int b;
    b = c + c;
    return b;
}
int main(void) {
    int b=3;
    b = duplica(b);
    return 0;
}
```

### Resposta

| Rótulo | Conteúdo | Região |
|---|---|---|
| b | 3 | Registro de ativação de main() |
| c | 3 | Registro de ativação de duplica() |
| | Vinculação de controle | Registro de ativação de duplica() |
| | Endereço de retorno | Registro de ativação de duplica() |
| b | 6 | Registro de ativação de duplica() |
| sp | | (fora das regiões marcadas) |

**Leitura do diagrama:** uma seta sai da célula "Vinculação de controle" e aponta para a célula `b = 3`, o início do registro de ativação de main().

**Observação:** a variável global `int a` não aparece no desenho da resposta. O `b` de duplica() já vale 6 porque a figura mostra o estado depois de `b = c + c` ser executado; o `b` de main() continua 3 até duplica() retornar.

## Exercício 4 — Passagem por valor e por referência (páginas 2 e 3 das respostas)

### Enunciado

Diferencie, apresentando exemplos em uma linguagem de programação (que pode ser fictícia), os métodos de passagem de parâmetros por valor e por referência.

### Resposta

**PASSAGEM POR VALOR**

Quando uma função é chamada uma cópia do valor da variável passada como parâmetro é enviada para a função. Assim, o ato de modificar o parâmetro dentro da função altera apenas a cópia local. A variável original utilizada para a passagem do valor permanece intacta.

```cpp
#include <iostream>
void somarDez(int num) {
    num += 10; // Altera apenas a cópia local
    cout << "Dentro da funcao: " << num << endl;
}
int main() {
    int x = 5;
    somarDez(x);
    cout << "Fora da funcao (main): " << x << endl; // Continua sendo 5
    return 0;
}
```

**PASSAGEM POR REFERÊNCIA**

Quando uma função é chamada e endereço de memória da variável original é passado para a função, e não uma cópia. Qualquer modificação feita no parâmetro dentro da função reflete diretamente na variável original.

```cpp
#include <iostream>
// O uso do '&' indica que é uma passagem por referência
void somarDezPorReferencia(int &num) {
    num += 10; // Altera diretamente a variável original
    cout << "Dentro da funcao: " << num << endl;
}
int main() {
    int x = 5;
    somarDezPorReferencia(x);
    cout << "Fora da funcao (main): " << x << endl; // Mudou para 15
    return 0;
}
```

**Observação:** os dois códigos usam `cout` e `endl` sem `std::` e sem `using namespace std;`. Como estão, não compilam; numa resposta de prova vale escrever `std::cout` ou incluir a linha `using namespace std;`. Na primeira execução as saídas são "Dentro da funcao: 15" e "Fora da funcao (main): 5"; na segunda, 15 e 15.

## Exercício 5 — Código de 3 endereços para uma expressão (página 3 das respostas)

### Enunciado

Apresente a sequência instruções de código de 3 endereços para a expressão: `x=2*3+4*5`

### Resposta

```text
T1 = 2 * 3
T2 = 4 * 5
x = T1 + T2
```

**Observação:** as multiplicações vêm antes da soma por precedência; T1 e T2 são temporários que guardam os resultados parciais.

## Exercício 6 — Código de 3 endereços para um laço com condicional (página 3 das respostas)

### Enunciado

Apresente a sequência instruções de código de 3 endereços para o trecho de programa:

```c
for (i=0; i<4; i++)
    if (i<2)
        a = a + 1;
    else
        a = a + 2;
```

### Resposta

```text
i = 0
label L1
t1 = i < 4
if_false t1 goto L2
t2 = i < 2
if_false t2 goto L3
t3 = a + 1
a = t3
goto L4
label L3
t4 = a + 2
a = t4
label L4
t5 = i+1
i = t5
goto L1
label L2
```

**Observação, papel de cada rótulo:**

| Rótulo | Onde fica | Para que serve |
|---|---|---|
| L1 | antes do teste `i < 4` | início de cada volta do `for`; o `goto L1` no fim volta para cá |
| L2 | depois do `goto L1` | saída do laço, quando `i < 4` é falso |
| L3 | início do `else` | desvio quando `i < 2` é falso |
| L4 | depois do `else` | ponto em que os dois ramos do `if` se juntam, antes do incremento `i++` |
