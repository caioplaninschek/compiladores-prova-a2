# Slides para estudar para A2 — Compiladores

> Origem: `Slides para estudar para A2.pptx` (243 slides), deck de revisão montado com slides das aulas de Análise Semântica, Ambientes de Execução e Geração de Código. Cada cabeçalho traz a página do PDF de conferência (página N = slide N) e, quando o slide é igual ao da aula, o slide de origem. 225 seções foram copiadas das transposições das aulas; 18 slides foram transpostos do zero porque o texto ou as figuras mudaram. O deck não tem slide de bibliografia.
>
> **Mapa final (faixas de slides por aula):**
> - **Slides 1 a 129 — Análise Semântica**, de `Compiladores 04 - Análise semântica.md` (slides 401 a 528 de lá): slides 1 a 63 correspondem aos slides 401 a 463 (slide N = slide N + 400); o slide 64 é novo (o deck dividiu o slide 463 em dois); slides 65 a 129 correspondem aos slides 464 a 528 (slide N = slide N + 399).
> - **Slides 130 a 181 — Ambientes de Execução**, de `Compiladores 05 - Ambientes de Execução.md` (slides 1 a 52; slide N = slide N − 129).
> - **Slides 182 a 243 — Geração de Código**, de `Compiladores 06 - Geração de Código.md` (slides 1 a 62; slide N = slide N − 181). Os slides 63 a 91 da aula 06 não estão no deck.
> - **Transpostos do zero (18):** 2, 9, 10, 11, 13, 42, 54, 57, 63, 64, 68, 84, 105, 127, 150, 152, 193, 207. O que mudou em cada um, em relação ao slide parecido da aula, está em “Dúvidas e limites”.

## Slide 1 — Compiladores (página 1 do PDF; origem: slide 401 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide de abertura traz o título “Compiladores” e o subtítulo “Análise Semântica”.

**Explicação didática:** marca o início da parte do material dedicada à análise semântica.

### Elemento visual

**Relevância visual incerta:** a figura pode ilustrar a noção de significado, mas o slide não estabelece essa relação explicitamente.

**Descrição observável:** desenho de duas cabeças em perfil, frente a frente, ligadas por linhas pontilhadas à palavra “Planta” escrita entre elas; dentro da cabeça da esquerda aparece uma fábrica com chaminé e, dentro da da direita, uma planta com flores amarelas.

**Interpretação didática:** a mesma palavra é associada a dois significados diferentes, o que pode remeter à ideia de significado presente no título. O slide não explica a figura, por isso a relação com o conteúdo técnico fica como interpretação.

![Duas cabeças associando a palavra Planta a uma fábrica e a uma planta](imagens_04/slide_401_img_1.jpg)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 2 — Análise semântica (página 2 do PDF)

### Conteúdo em palavras

**Informação explícita:** a **análise semântica** computa informações adicionais necessárias para a compilação quando a estrutura sintática do programa já é conhecida. A informação computada está fortemente relacionada com o significado do programa traduzido. Em uma linguagem com tipagem estática, como C, a análise semântica **utiliza informações sobre os identificadores, declarações e tipos** para realizar tarefas como **resolução de nomes**, **verificação de tipos**, **verificação de declarações** e **compatibilidade de operações**. Subitem destacado: “**Requer a construção de uma tabela de símbolos.**”

**Explicação didática:** a análise semântica vem depois da sintática: parte de uma estrutura já reconhecida e acrescenta informação ligada ao significado. As quatro tarefas destacadas dependem de saber o que cada identificador declara e qual o seu tipo; daí a necessidade da tabela de símbolos.

### Elemento visual

**Visual decorativo:** faixas coloridas e barra de título do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 3 — Atributos e gramáticas de atributos (página 3 do PDF; origem: slide 403 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide introduz a seção “Atributos e gramáticas de atributos”, sem desenvolver conteúdo.

**Explicação didática:** é uma transição para o conceito de atributo.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 4 — Atributos e gramáticas de atributos (página 4 do PDF; origem: slide 404 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** um **atributo** é qualquer propriedade de uma construção de linguagem de programação. Os atributos podem variar imensamente em conteúdo e complexidade e, particularmente, no momento em que podem ser determinados (tradução/execução). Exemplos típicos de atributos:

- tipo de uma expressão;
- tipo de um identificador;
- valor constante de uma expressão;
- referência à declaração correspondente a um identificador;
- localização/offset;
- informação de escopo;
- valor de uma constante;
- tamanho de um tipo.

**Explicação didática:** “atributo” é um termo amplo: qualquer informação associada a uma parte do programa. A lista mostra que alguns atributos dizem respeito a tipos, outros a valores, outros à localização ou ao escopo, e que o momento em que cada um pode ser conhecido varia.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 5 — Atributos e gramáticas de atributos (página 5 do PDF; origem: slide 405 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o processo de computar um atributo e associar o valor computado à construção da linguagem recebe o nome de **amarração**. O momento durante a compilação/execução em que a amarração ocorre é o **tempo de amarração**. Os tempos de amarração de diferentes atributos variam, e o mesmo atributo pode ter tempos de amarração diferentes dependendo da linguagem. Atributos que podem ser determinados antes da execução são **estáticos**; os que só podem ser determinados durante a execução são **dinâmicos**.

**Explicação didática:** o slide separa três ideias: amarrar (calcular e associar o valor), quando isso acontece (tempo de amarração) e a classificação resultante (estático, se antes da execução; dinâmico, se durante).

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 6 — Gramáticas de atributos (página 6 do PDF; origem: slide 406 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide introduz a seção “Gramáticas de atributos”, sem desenvolver conteúdo.

**Explicação didática:** é uma transição para a notação formal de atributos associados à gramática.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 7 — Gramáticas de atributos (página 7 do PDF; origem: slide 407 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** se **X** for um símbolo gramatical e **a** for um atributo associado a X, escreve-se **X.a** para o valor de a associado a X. Dada uma coleção de atributos a₁, …, a_k, o princípio da semântica dirigida pela sintaxe implica que, para cada regra gramatical X₀ → X₁ X₂ … X_n (onde X₀ é um não-terminal e os outros Xᵢ são símbolos arbitrários), os valores dos atributos Xᵢ.aⱼ de cada símbolo Xᵢ são relacionados aos valores dos atributos dos outros símbolos na regra. Se o mesmo símbolo Xᵢ aparecer mais de uma vez na regra, cada ocorrência deve ser diferenciada com índices apropriados. Cada relação é especificada por uma **equação de atributos** ou **regra semântica** da forma:

```
Xi.aj = fij(X0.a1, ..., X0.ak, X1.a1, ..., X1.ak, ..., Xn.a1, ..., Xn.ak)
```

**Explicação didática:** a notação X.a lê-se “o atributo a do símbolo X”. A fórmula diz que cada atributo de um símbolo da regra é calculado por uma função fᵢⱼ dos atributos dos símbolos daquela mesma regra; os índices servem para distinguir ocorrências repetidas do mesmo símbolo.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 8 — Gramáticas de atributos (página 8 do PDF; origem: slide 408 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** na prática, as funções fᵢⱼ são, em geral, bastante simples, e é raro que os atributos dependam de um número muito grande de outros atributos. Tipicamente, as gramáticas de atributos são escritas em forma de tabelas, com cada regra gramatical listada junto com o conjunto de equações de atributos, ou regras semânticas, associadas.

**Explicação didática:** a tabela é o formato padrão usado nos exemplos seguintes: uma coluna para a regra da gramática e outra para as equações que calculam atributos.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela esquemática com as colunas “Regra gramatical” e “Regras semânticas”; linhas “Regra 1 — Equações de atributos associadas”, reticências verticais e “Regra *n* — Equações de atributos associadas”.

**Interpretação didática:** mostra o formato geral da tabela, sem um exemplo concreto.

| Regra gramatical | Regras semânticas |
|---|---|
| Regra 1 | Equações de atributos associadas |
| ⋮ | ⋮ |
| Regra *n* | Equações de atributos associadas |

![Formato geral de tabela de gramática de atributos](imagens_04/slide_408_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 9 — Gramáticas de atributos (página 9 do PDF)

### Conteúdo em palavras

**Informação explícita:** exemplo: considere a gramática simples para números sem sinal. Logo abaixo, um subitem avisa: “Apenas para efeito de exemplo. Essa regra não acontece na prática.”

```
número → número dígito | dígito
dígito → 0|1|2|3|4|5|6|7|8|9
```

O atributo mais significativo de um número é o seu valor, que recebe o nome **val**. A regra gramatical **dígito → 0** indica que dígito tem valor 0 nesse caso. Isso pode ser expresso pela equação **dígito.val = 0**, e essa equação é associada à regra dígito → 0. Cada número tem um valor baseado nos dígitos que ele contém. Se um número for derivado com base na regra **número → dígito**, o número conterá apenas um dígito e seu valor.

**Explicação didática:** para cada regra que produz um algarismo, a equação fixa diretamente o val. Quando o número tem um só dígito, seu valor é o valor desse dígito. O aviso “apenas para efeito de exemplo” marca a gramática como didática; o slide não diz a qual regra exatamente a frase “Essa regra não acontece na prática” se refere.

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 10 — Gramáticas de atributos (página 10 do PDF)

### Conteúdo em palavras

**Informação explícita:** se um número contiver mais de um dígito, ele será derivado utilizando a regra gramatical **número → número dígito**. Devemos expressar a relação entre o valor do símbolo à esquerda da regra gramatical e os valores dos símbolos à direita. As duas ocorrências de número na regra gramatical devem ser diferenciadas, ficando **número₁ → número₂ dígito**. A equação do atributo fica **número₁.val = número₂.val * 10 + dígito.val**. Uma gramática de atributos completa para o atributo ***val*** é dada na tabela.

Abaixo do texto, um quadro repete a gramática de números sem sinal:

```
número → número dígito | dígito
dígito → 0|1|2|3|4|5|6|7|8|9
```

**Explicação didática:** a multiplicação por 10 desloca o valor já acumulado uma casa decimal à esquerda, e o novo dígito entra como unidade. O quadro lembra a gramática original, sem índices; a tabela mostra a mesma gramática com as ocorrências de número diferenciadas e uma equação por regra.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** à direita, tabela com as colunas “Regra gramatical” e “Regras semânticas”.

| Regra gramatical | Regras semânticas |
|---|---|
| número₁ → número₂ dígito | número₁.val = número₂.val * 10 + dígito.val |
| número → dígito | número.val = dígito.val |
| dígito → 0 | dígito.val = 0 |
| dígito → 1 | dígito.val = 1 |
| dígito → 2 | dígito.val = 2 |
| dígito → 3 | dígito.val = 3 |
| dígito → 4 | dígito.val = 4 |
| dígito → 5 | dígito.val = 5 |
| dígito → 6 | dígito.val = 6 |
| dígito → 7 | dígito.val = 7 |
| dígito → 8 | dígito.val = 8 |
| dígito → 9 | dígito.val = 9 |

**Interpretação didática:** é a gramática de atributos completa para val, reunindo a regra recursiva, a regra de um dígito e as dez regras de dígito.

![Gramática de atributos para val de números sem sinal](imagens_A2/slide_010_img_1.png)

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 11 — Gramáticas de atributos (página 11 do PDF)

### Conteúdo em palavras

**Informação explícita:** árvore de análise sintática para o número 345 de acordo com a gramática de atributos anterior.

**Explicação didática:** o valor é construído de baixo para cima: 3, depois 3 * 10 + 4 = 34, depois 34 * 10 + 5 = 345.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** à esquerda, a mesma tabela “Regra gramatical / Regras semânticas” do slide 10 (número₁ → número₂ dígito com número₁.val = número₂.val * 10 + dígito.val; número → dígito com número.val = dígito.val; dígito → 0 a dígito → 9 com dígito.val = 0 a 9). À direita, árvore com raiz número (val = 34 * 10 + 5 = 345), cujos filhos são número (val = 3 * 10 + 4 = 34) e dígito (val = 5) → 5. O número de val 34 tem filhos número (val = 3) e dígito (val = 4) → 4. O número de val 3 tem filho dígito (val = 3) → 3.

**Interpretação didática:** com a tabela ao lado, dá para conferir que cada nó interno aplica a equação da sua regra aos valores dos filhos.

```mermaid
graph TD
  A["número<br/>val = 34 * 10 + 5 = 345"] --> B["número<br/>val = 3 * 10 + 4 = 34"]
  A --> C["dígito<br/>val = 5"]
  C --> C1[5]
  B --> D["número<br/>val = 3"]
  B --> E["dígito<br/>val = 4"]
  E --> E1[4]
  D --> F["dígito<br/>val = 3"]
  F --> F1[3]
```

![Árvore de análise sintática anotada para 345](imagens_A2/slide_011_img_1.png)

![Gramática de atributos para val ao lado da árvore](imagens_A2/slide_011_img_2.png)

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 12 — Gramáticas de atributos (página 12 do PDF; origem: slide 412 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo: a gramática para expressões de aritmética de inteiros simples:

```
exp → exp + termo | exp – termo | termo
termo → termo * fator | fator
fator → ( exp ) | número
```

O atributo principal de exp (ou termo ou fator) é o seu valor numérico, denotado **val**. As equações para val são mostradas na tabela.

**Explicação didática:** cada regra soma, subtrai ou multiplica os val dos filhos, ou simplesmente repassa o val do único filho.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela com as colunas “Regra gramatical” e “Regras semânticas”.

**Interpretação didática:** é a gramática de atributos para val nas expressões.

| Regra gramatical | Regras semânticas |
|---|---|
| exp₁ → exp₂ + termo | exp₁.val = exp₂.val + termo.val |
| exp₁ → exp₂ − termo | exp₁.val = exp₂.val − termo.val |
| exp → termo | exp.val = termo.val |
| termo₁ → termo₂ * fator | termo₁.val = termo₂.val * fator.val |
| termo → fator | termo.val = fator.val |
| fator → ( exp ) | fator.val = exp.val |
| fator → **número** | fator.val = **número**.val |

![Gramática de atributos para val de expressões](imagens_04/slide_412_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 13 — Gramáticas de atributos (página 13 do PDF)

### Conteúdo em palavras

**Informação explícita:** a expressão **(34–3)*42** expressa a semântica do seu valor na árvore de análise sintática, segundo a gramática:

```
exp → exp + termo | exp – termo | termo
termo → termo * fator | fator
fator → ( exp ) | número
```

**Explicação didática:** o valor 1302 surge na raiz depois de calcular 34 − 3 = 31 dentro dos parênteses e multiplicar por 42.

### Elemento visual

**Classificação:** a árvore é didaticamente relevante; a tabela abaixo do texto tem relevância visual incerta (ver adiante).

**Descrição observável da árvore:** exp (val = 1302) → termo (val = 31 * 42 = 1302), cujos filhos são termo (val = 31), o símbolo * e fator (val = 42). fator (val = 42) → número (val = 42). termo (val = 31) → fator (val = 31) → “(”, exp (val = 34 – 3 = 31), “)”. Esse exp tem filhos exp (val = 34), “-” e termo (val = 3). exp (val = 34) → termo (val = 34) → fator (val = 34) → número (val = 34). termo (val = 3) → fator (val = 3) → número (val = 3).

**Interpretação didática:** cada val é obtido pelas equações da gramática de expressões aplicadas aos filhos de cada nó.

```mermaid
graph TD
  E0["exp<br/>val = 1302"] --> T0["termo<br/>val = 31 * 42 = 1302"]
  T0 --> T1["termo<br/>val = 31"]
  T0 --> M["*"]
  T0 --> F42["fator<br/>val = 42"]
  F42 --> N42["número<br/>val = 42"]
  T1 --> F31["fator<br/>val = 31"]
  F31 --> LP["("]
  F31 --> E1["exp<br/>val = 34 – 3 = 31"]
  F31 --> RP[")"]
  E1 --> E2["exp<br/>val = 34"]
  E1 --> MI["-"]
  E1 --> T3["termo<br/>val = 3"]
  E2 --> T34["termo<br/>val = 34"] --> F34["fator<br/>val = 34"] --> N34["número<br/>val = 34"]
  T3 --> F3["fator<br/>val = 3"] --> N3["número<br/>val = 3"]
```

![Árvore anotada para (34-3)*42](imagens_A2/slide_013_img_1.png)

**Relevância visual incerta:** abaixo da gramática aparece uma tabela “Regra gramatical / Regras semânticas” de declarações de variáveis, e não de expressões. O slide não diz por que ela está ali nem a relaciona com (34–3)*42. Transcrição da tabela:

| Regra gramatical | Regras semânticas |
|---|---|
| decl → tipo var-lista | var-lista.dtipo = tipo.dtipo |
| tipo → **int** | tipo.dtipo = integer |
| tipo → **float** | tipo.dtipo = real |
| var-lista₁ → **id**, var-lista₂ | **id**.dtipo = var-lista₁.dtipo<br>var-lista₂.dtipo = var-lista₁.dtipo |
| var-lista → **id** | **id**.dtipo = var-lista.dtipo |

![Tabela da gramática de atributos para dtipo](imagens_A2/slide_013_img_2.png)

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 14 — Gramáticas de atributos (página 14 do PDF; origem: slide 414 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo: a gramática simples de declarações de variáveis:

```
decl → tipo var-lista
tipo → int | float
var-lista → id , var-lista | id
```

Queremos definir um atributo de *tipo de dado* para as variáveis, o que é feito com a construção de uma gramática de atributos para um atributo ***dtipo***, mostrada na tabela.

**Explicação didática:** o tipo vem da palavra int ou float e precisa chegar a cada id da lista; as equações copiam dtipo de tipo para var-lista e daí para cada id.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela com as colunas “Regra gramatical” e “Regras semânticas”.

**Interpretação didática:** é a gramática de atributos para dtipo.

| Regra gramatical | Regras semânticas |
|---|---|
| decl → tipo var-lista | var-lista.dtipo = tipo.dtipo |
| tipo → **int** | tipo.dtipo = integer |
| tipo → **float** | tipo.dtipo = real |
| var-lista₁ → **id**, var-lista₂ | **id**.dtipo = var-lista₁.dtipo; var-lista₂.dtipo = var-lista₁.dtipo |
| var-lista → **id** | **id**.dtipo = var-lista.dtipo |

![Gramática de atributos para dtipo](imagens_04/slide_414_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 15 — Gramáticas de atributos (página 15 do PDF; origem: slide 415 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** árvore de análise sintática para a declaração **float x,y**.

**Explicação didática:** o valor real nasce em tipo e é copiado para var-lista e, a partir dela, para os dois id.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** árvore: decl tem filhos tipo (dtipo = real) e var-lista (dtipo = real). tipo → **float**. var-lista tem filhos **id** (x) (dtipo = real), “,” e var-lista (dtipo = real), que tem filho **id** (y) (dtipo = real). No canto inferior esquerdo, a tabela da gramática de atributos para dtipo (a mesma do slide 14) é repetida.

**Interpretação didática:** exemplifica a gramática de dtipo aplicada a uma declaração concreta.

```mermaid
graph TD
  D[decl] --> T["tipo<br/>dtipo = real"]
  D --> V1["var-lista<br/>dtipo = real"]
  T --> FL[float]
  V1 --> X["id (x)<br/>dtipo = real"]
  V1 --> C[","]
  V1 --> V2["var-lista<br/>dtipo = real"]
  V2 --> Y["id (y)<br/>dtipo = real"]
```

![Árvore anotada para float x,y](imagens_04/slide_415_img_1.png)

![Gramática de atributos para dtipo](imagens_04/slide_414_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 16 — Gramáticas de atributos (página 16 do PDF; origem: slide 416 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo: uma gramática de números decimais ou octais:

```
base-num → num basecar
basecar → o | d
num → num dígito | dígito
dígito → 0|1|2|3|4|5|6|7|8|9
```

É apresentada a gramática de atributos para ***base*** e ***val***. A cadeia **189o** é sintaticamente correta, mas não pode receber nenhum valor; portanto, um novo valor **erro** é requerido para esses casos.

**Explicação didática:** o sufixo o indica octal (base 8) e d indica decimal (base 10), conforme as regras basecar.base = 8 e basecar.base = 10. Em 189o aparecem os algarismos 8 e 9, para os quais a tabela devolve erro quando a base é 8; por isso a gramática precisa do valor erro.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela com as colunas “Regra gramatical” e “Regras semânticas”.

**Interpretação didática:** é a gramática de atributos para base e val; as regras de 8 e 9 testam a base para produzir erro.

| Regra gramatical | Regras semânticas |
|---|---|
| base-num → num basecar | base-num.val = num.val; num.base = basecar.base |
| basecar → **o** | basecar.base = 8 |
| basecar → **d** | basecar.base = 10 |
| num₁ → num₂ dígito | num₁.val = **if** dígito.val = erro **or** num₂.val = erro **then** erro **else** num₂.val * num₁.base + dígito.val; num₂.base = num₁.base; dígito.base = num₁.base |
| num → dígito | num.val = dígito.val; dígito.base = num.base |
| dígito → **0** | dígito.val = 0 |
| dígito → **1** | dígito.val = 1 |
| … | … |
| dígito → **7** | dígito.val = 7 |
| dígito → **8** | dígito.val = **if** dígito.base = 8 **then** erro **else** 8 |
| dígito → **9** | dígito.val = **if** dígito.base = 8 **then** erro **else** 9 |

![Gramática de atributos para base e val](imagens_04/slide_416_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 17 — Gramáticas de atributos (página 17 do PDF; origem: slide 417 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** árvore de análise sintática para o número **345o**.

**Explicação didática:** a base 8 vem de basecar e é passada para os num e dígitos; os valores são acumulados multiplicando por 8: 3, 3 * 8 + 4 = 28, 28 * 8 + 5 = 229.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** árvore: base-num (val = 229) tem filhos num (val = 28 * 8 + 5 = 229; base = 8) e basecar (base = 8) → o. Esse num tem filhos num (val = 3 * 8 + 4 = 28; base = 8) e dígito (val = 5; base = 8) → 5. O num de val 28 tem filhos num (val = 3; base = 8) e dígito (val = 4; base = 8) → 4. O num de val 3 tem filho dígito (val = 3; base = 8) → 3. À esquerda, a tabela da gramática de base e val é repetida, cortada após dígito → 1.

**Interpretação didática:** mostra os dois atributos convivendo: base desce pela árvore e val sobe.

```mermaid
graph TD
  B["base-num<br/>val = 229"] --> N1["num<br/>val = 28 * 8 + 5 = 229<br/>base = 8"]
  B --> BC["basecar<br/>base = 8"]
  BC --> O[o]
  N1 --> N2["num<br/>val = 3 * 8 + 4 = 28<br/>base = 8"]
  N1 --> D5["dígito<br/>val = 5<br/>base = 8"]
  D5 --> L5[5]
  N2 --> N3["num<br/>val = 3<br/>base = 8"]
  N2 --> D4["dígito<br/>val = 4<br/>base = 8"]
  D4 --> L4[4]
  N3 --> D3["dígito<br/>val = 3<br/>base = 8"]
  D3 --> L3[3]
```

![Árvore anotada para 345o](imagens_04/slide_417_img_1.png)

![Gramática de atributos para base e val](imagens_04/slide_416_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 18 — Simplificações e extensões das gramáticas de atributos (página 18 do PDF; origem: slide 418 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide introduz a seção “Simplificações e extensões das gramáticas de atributos”, sem desenvolver conteúdo.

**Explicação didática:** é uma transição.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 19 — Simplificações e extensões das gramáticas de atributos (página 19 do PDF; origem: slide 419 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o uso de uma expressão **if-then-else** estende os tipos de expressões úteis que podem aparecer em uma equação de atributos. A coleção de expressões permitidas em uma equação de atributos é denominada **metalinguagem**. Queremos uma metalinguagem próxima de uma linguagem de programação, pois as equações de atributos farão parte do código executável em um analisador semântico.

**Explicação didática:** o if-then-else já apareceu nas regras de num e dígito do exemplo octal. A metalinguagem é a “linguagem das equações”; aproximá-la de uma linguagem de programação facilita transformar as equações em código.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 20 — Simplificações e extensões das gramáticas de atributos (página 20 do PDF; origem: slide 420 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** uma simplificação útil é usar uma forma ambígua, porém mais simples, da gramática original. Como a análise sintática já determinou uma estrutura para o programa, a especificação semântica pode usar uma representação simplificada dessa estrutura, mesmo que ambígua. A gramática de expressões aritméticas pode ser simplificada de:

```
exp → exp + termo | exp – termo | termo
termo → termo * fator | fator
fator → ( exp ) | número
```

para:

```
exp → exp + exp | exp – exp | exp * exp | ( exp ) | número
```

**Explicação didática:** a ambiguidade não atrapalha aqui porque a estrutura do programa já foi determinada pela análise sintática; a gramática simplificada só precisa descrever as formas sobre as quais as equações operam.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 21 — Simplificações e extensões das gramáticas de atributos (página 21 do PDF; origem: slide 421 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** a regra gramatical passa a ser a mostrada na tabela.

**Explicação didática:** com a gramática simplificada, há uma equação por operador, usando índices para distinguir as ocorrências de exp.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela com as colunas “Regra gramatical” e “Regras semânticas”.

**Interpretação didática:** é a gramática de atributos de val para a gramática ambígua simplificada.

| Regra gramatical | Regras semânticas |
|---|---|
| exp₁ → exp₂ + exp₃ | exp₁.val = exp₂.val + exp₃.val |
| exp₁ → exp₂ − exp₃ | exp₁.val = exp₂.val − exp₃.val |
| exp₁ → exp₂ * exp₃ | exp₁.val = exp₂.val * exp₃.val |
| exp₁ → (exp₂) | exp₁.val = exp₂.val |
| exp → **número** | exp.val = **número**.val |

![Gramática de atributos simplificada para val](imagens_04/slide_421_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 22 — Simplificações e extensões das gramáticas de atributos (página 22 do PDF; origem: slide 422 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** também é possível simplificar usando uma **árvore de sintaxe abstrata** em vez de uma árvore de análise sintática. A expressão **(34–3)*42** pode ter sua semântica completamente expressa pela árvore de sintaxe abstrata ao lado.

**Explicação didática:** comparada à árvore do slide 13, a árvore abstrata elimina os nós intermediários (termo, fator, parênteses) e mantém só operadores e operandos com seus valores.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** árvore: raiz * (val = 31 * 42 = 1302) com filhos - (val = 34 − 3 = 31) e 42 (val = 42); o nó - tem filhos 34 (val = 34) e 3 (val = 3).

**Interpretação didática:** mostra que a mesma informação de valor cabe numa estrutura bem menor.

```mermaid
graph TD
  M["*<br/>val = 31 * 42 = 1302"] --> S["-<br/>val = 34 – 3 = 31"]
  M --> N42["42<br/>val = 42"]
  S --> N34["34<br/>val = 34"]
  S --> N3["3<br/>val = 3"]
```

![Árvore de sintaxe abstrata anotada para (34-3)*42](imagens_04/slide_422_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 23 — Simplificações e extensões das gramáticas de atributos (página 23 do PDF; origem: slide 423 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo: a gramática para expressões de aritmética de inteiros simples:

```
exp → exp + termo | exp – termo | termo
termo → termo * fator | fator
fator → ( exp ) | número
```

A árvore de sintaxe abstrata pode ser montada com base na tabela.

**Explicação didática:** aqui o atributo calculado é a própria árvore: cada regra com operador cria um nó com mkOpNode, cada número cria uma folha com mkNumNode, e as demais regras apenas repassam a árvore já construída.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela com as colunas “Regra gramatical” e “Regras semânticas”.

**Interpretação didática:** é uma gramática de atributos cujo atributo, *árvore*, constrói a árvore de sintaxe abstrata.

| Regra gramatical | Regras semânticas |
|---|---|
| exp₁ → exp₂ + termo | exp₁.árvore = mkOpNode(+, exp₂.árvore, termo.árvore) |
| exp₁ → exp₂ − termo | exp₁.árvore = mkOpNode(−, exp₂.árvore, termo.árvore) |
| exp → termo | exp.árvore = termo.árvore |
| termo₁ → termo₂ * fator | termo₁.árvore = mkOpNode(*, termo₂.árvore, fator.árvore) |
| termo → fator | termo.árvore = fator.árvore |
| fator → (exp) | fator.árvore = exp.árvore |
| fator → **número** | fator.árvore = mkNumNode(**número**.lexval) |

![Gramática de atributos que constrói a árvore de sintaxe abstrata](imagens_04/slide_423_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 24 — Algoritmos para computação de atributos (página 24 do PDF; origem: slide 424 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide introduz a seção “Algoritmos para computação de atributos”, sem desenvolver conteúdo.

**Explicação didática:** é uma transição.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 25 — Algoritmos para computação de atributos (página 25 do PDF; origem: slide 425 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** é preciso transformar a equação de atributos em regras de computação. A equação Xᵢ.aⱼ = fᵢⱼ(X₀.a₁, …, X₀.a_k, X₁.a₁, …, X₁.a_k, …, X_n.a₁, …, X_n.a_k) é vista como uma atribuição do valor da expressão funcional à direita ao atributo Xᵢ.aⱼ; os valores de todos os atributos à direita já devem existir. O problema é encontrar uma ordem de avaliação e atribuição dos atributos que **garanta que todos os valores utilizados em cada computação estejam disponíveis**. A primeira tarefa é **explicitar as restrições de ordem com grafos direcionados que representem essas restrições**; esses grafos são denominados **grafos de dependência**.

**Explicação didática:** ler a equação como atribuição cria uma exigência: só se calcula um atributo depois dos atributos de que ele depende. O grafo de dependência registra essas exigências.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 26 — Grafos de dependência e ordem de avaliação (página 26 do PDF; origem: slide 426 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide introduz a seção “Grafos de dependência e ordem de avaliação”, sem desenvolver conteúdo.

**Explicação didática:** é uma transição.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 27 — Grafos de dependência e ordem de avaliação (página 27 do PDF; origem: slide 427 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** cada escolha de regra gramatical tem um grafo de dependências associado. Esse grafo tem um nó rotulado para cada atributo Xᵢ.aⱼ de cada símbolo na regra e, para cada equação Xᵢ.aⱼ = fᵢⱼ(…, X_m.a_k, …), existe um arco de cada nó X_m.a_k à direita para o nó Xᵢ.aⱼ (que expressa a dependência entre Xᵢ.aⱼ e X_m.a_k). Dada uma cadeia legal na linguagem, o grafo de dependências da cadeia é a união dos grafos de dependências das escolhas de regras gramaticais que representam cada nó (não-folha) da árvore de análise sintática da cadeia.

**Explicação didática:** a seta vai do atributo usado para o atributo calculado. O grafo de uma cadeia inteira é montado juntando os grafos das regras usadas em cada nó interno da árvore.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 28 — Grafos de dependência e ordem de avaliação (página 28 do PDF; origem: slide 428 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo: a gramática simples para números sem sinal:

```
número → número dígito | dígito
dígito → 0|1|2|3|4|5|6|7|8|9
```

cuja gramática de atributos é representada pela tabela. O grafo de dependências para ***número₁.val = número₂.val * 10 + dígito.val*** é mostrado.

**Explicação didática:** número₁.val é calculado a partir de dois atributos, por isso recebe duas setas.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** grafo com três nós: setas de número₂.val e de dígito.val apontando para número₁.val. Ao lado, a tabela da gramática de atributos para val (a mesma do slide 10).

**Interpretação didática:** é o grafo de dependências da regra número₁ → número₂ dígito.

```mermaid
graph BT
  A[número₂.val] --> C[número₁.val]
  B[dígito.val] --> C
```

![Grafo de dependências de número1.val](imagens_04/slide_428_img_1.png)

![Gramática de atributos para val de números sem sinal](imagens_04/slide_410_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 29 — Grafos de dependência e ordem de avaliação (página 29 do PDF; origem: slide 429 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o grafo de dependências para a regra ***número → dígito*** com equação ***número.val = dígito.val*** é mostrado, e também o grafo de dependências da cadeia 345.

**Explicação didática:** o grafo da cadeia é a união dos grafos das regras usadas nos nós da árvore do slide 11: uma regra de um dígito na base e duas regras recursivas acima.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** primeiro grafo: seta de dígito.val para número.val. Segundo grafo (cadeia 345): dígito.val → número.val; esse número.val e um dígito.val → número.val; esse número.val e outro dígito.val → número.val do topo.

**Interpretação didática:** os valores sobem sempre dos filhos para o pai.

```mermaid
graph BT
  d1[dígito.val] --> n1[número.val]
```

```mermaid
graph BT
  d3[dígito.val] --> n3[número.val]
  n3 --> n2[número.val]
  d4[dígito.val] --> n2
  n2 --> n1[número.val]
  d5[dígito.val] --> n1
```

![Grafo de dependências de número → dígito](imagens_04/slide_429_img_1.png)

![Grafo de dependências da cadeia 345](imagens_04/slide_429_img_2.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 30 — Grafos de dependência e ordem de avaliação (página 30 do PDF; origem: slide 430 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo: a gramática simples de declarações de variáveis:

```
decl → tipo var-lista
tipo → int | float
var-lista → id , var-lista | id
```

A gramática de atributos é mostrada na tabela.

**Explicação didática:** retoma o exemplo de dtipo para construir seus grafos de dependência nos slides seguintes.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela com as colunas “Regra gramatical” e “Regras semânticas”.

**Interpretação didática:** é a mesma gramática de atributos para dtipo do slide 14.

| Regra gramatical | Regras semânticas |
|---|---|
| decl → tipo var-lista | var-lista.dtipo = tipo.dtipo |
| tipo → **int** | tipo.dtipo = integer |
| tipo → **float** | tipo.dtipo = real |
| var-lista₁ → **id**, var-lista₂ | **id**.dtipo = var-lista₁.dtipo; var-lista₂.dtipo = var-lista₁.dtipo |
| var-lista → **id** | **id**.dtipo = var-lista.dtipo |

![Gramática de atributos para dtipo](imagens_04/slide_430_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 31 — Grafos de dependência e ordem de avaliação (página 31 do PDF; origem: slide 431 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** a regra var-lista₁ → id, var-lista₂ tem as equações de atributos:

```
id.dtipo = var-lista1.dtipo
var-lista2.dtipo = var-lista1.dtipo
```

e um grafo de dependências mostrado. Da mesma forma, a regra var-lista → id tem um grafo de dependências mostrado.

**Explicação didática:** aqui as setas descem: o valor de var-lista é copiado para os filhos.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** primeiro grafo: de var-lista.dtipo saem duas setas, para **id**.dtipo e para var-lista.dtipo. Segundo grafo: seta de var-lista.dtipo para **id**.dtipo.

**Interpretação didática:** as dependências vão do pai para os filhos.

```mermaid
graph TD
  P[var-lista.dtipo] --> I[id.dtipo]
  P --> V[var-lista.dtipo]
```

```mermaid
graph TD
  P2[var-lista.dtipo] --> I2[id.dtipo]
```

![Grafo de dependências de var-lista1 → id, var-lista2](imagens_04/slide_431_img_1.png)

![Grafo de dependências de var-lista → id](imagens_04/slide_431_img_2.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 32 — Grafos de dependência e ordem de avaliação (página 32 do PDF; origem: slide 432 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** a regra decl → tipo var-lista com a equação var-lista.dtipo = tipo.dtipo tem um grafo de dependências mostrado. Como *decl* não está diretamente envolvida no grafo de dependências, desenha-se o grafo superposto a um segmento da árvore de análise sintática; assim fica mais claro a qual regra gramatical está associado. O grafo anterior pode ser desenhado na forma mostrada.

**Explicação didática:** a dependência é entre irmãos (tipo → var-lista); desenhar o pai decl ajuda a ver de que regra ela vem.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** primeiro: tipo.dtipo ⟶ var-lista.dtipo. Segundo: nó decl ligado por linhas tracejadas a “tipo dtipo” e “dtipo var-lista”, com uma seta contínua de “tipo dtipo” para “dtipo var-lista”.

**Interpretação didática:** as linhas tracejadas são a árvore e a seta contínua é a dependência.

```mermaid
graph LR
  T[tipo.dtipo] --> V[var-lista.dtipo]
```

```mermaid
graph TD
  D[decl] -.- T2["tipo dtipo"]
  D -.- V2["dtipo var-lista"]
  T2 --> V2
```

![Grafo tipo.dtipo para var-lista.dtipo](imagens_04/slide_432_img_1.png)

![Grafo superposto ao segmento da árvore de decl](imagens_04/slide_432_img_2.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 33 — Grafos de dependência e ordem de avaliação (página 33 do PDF; origem: slide 433 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** ao desenhar os nós da árvore de análise sintática, suprime-se a notação de pontos para os atributos e os atributos de cada nó são escritos junto ao nó associado. O primeiro grafo de dependências do exemplo pode ser escrito na forma mostrada.

**Explicação didática:** é a mesma regra var-lista₁ → id, var-lista₂ do slide 31, agora desenhada com a árvore por baixo.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** “dtipo var-lista” no alto, ligado por linhas tracejadas a **id**, “,” (vírgula) e var-lista; setas contínuas partem do dtipo superior para “dtipo” à esquerda (junto a id) e para “dtipo” junto à var-lista inferior.

**Interpretação didática:** as setas mostram o dtipo do pai sendo copiado para id e para a var-lista filha.

```mermaid
graph TD
  P["dtipo var-lista"] -.- I["dtipo id"]
  P -.- C[","]
  P -.- V["dtipo var-lista"]
  P --> I
  P --> V
```

![Grafo de var-lista com a árvore superposta](imagens_04/slide_433_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 34 — Grafos de dependência e ordem de avaliação (página 34 do PDF; origem: slide 434 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o grafo de dependências para a cadeia **float x,y** é mostrado.

**Explicação didática:** o dtipo sai de tipo, vai para a var-lista do topo e é copiado para id (x) e para a var-lista interna, que o copia para id (y).

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** árvore tracejada: decl → “tipo dtipo” e “dtipo var-lista”; tipo → **float**; var-lista → “dtipo id (x)”, “,” e “dtipo var-lista”; essa var-lista → “dtipo id (y)”. Setas contínuas: tipo dtipo → dtipo da var-lista superior; desse dtipo → dtipo de id (x) e → dtipo da var-lista inferior; dtipo da var-lista inferior → dtipo de id (y).

**Interpretação didática:** é a união dos grafos das regras usadas na árvore de float x,y (slide 15).

```mermaid
graph TD
  D[decl] -.- T["tipo dtipo"]
  D -.- V1["dtipo var-lista"]
  T -.- F[float]
  V1 -.- X["dtipo id (x)"]
  V1 -.- C[","]
  V1 -.- V2["dtipo var-lista"]
  V2 -.- Y["dtipo id (y)"]
  T --> V1
  V1 --> X
  V1 --> V2
  V2 --> Y
```

![Grafo de dependências para float x,y](imagens_04/slide_434_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 35 — Grafos de dependência e ordem de avaliação (página 35 do PDF; origem: slide 435 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo: uma gramática de números decimais ou octais:

```
base-num → num basecar
basecar → o | d
num → num dígito | dígito
dígito → 0|1|2|3|4|5|6|7|8|9
```

O grafo de dependências para a regra base-num → num basecar é mostrado.

**Explicação didática:** as duas equações dessa regra (num.base = basecar.base e base-num.val = num.val) viram duas setas: uma de basecar para num, entre irmãos, e outra subindo de num para base-num.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela parcial da gramática de base e val (até num → dígito) e grafo: “base-num val” ligado por tracejado a “base num val” e “basecar base”; seta curva de base (de basecar) para base (de num); seta de val (de num) para val (de base-num).

**Interpretação didática:** é o grafo da regra base-num → num basecar.

```mermaid
graph TD
  BN["base-num val"] -.- N["num<br/>base, val"]
  BN -.- BC["basecar base"]
  BC -- "base → base" --> N
  N -- "val → val" --> BN
```

![Grafo de dependências de base-num → num basecar](imagens_04/slide_435_img_2.png)

![Gramática de atributos para base e val](imagens_04/slide_416_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 36 — Grafos de dependência e ordem de avaliação (página 36 do PDF; origem: slide 436 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o grafo de dependências da regra gramatical **num → num dígito** é mostrado.

**Explicação didática:** a base desce do num pai para o num filho e para o dígito; o val do pai depende do val dos dois filhos e também da sua própria base.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** “base num val” no alto, ligado por tracejado a “base num val” e “base dígito val”. Setas: base do pai → base do num filho; base do pai → base do dígito; seta curva de base do pai para val do pai; val do num filho → val do pai; val do dígito → val do pai. Ao lado, a tabela parcial da gramática de base e val.

**Interpretação didática:** reflete as equações num₁.val (que usa num₂.val, num₁.base e dígito.val), num₂.base = num₁.base e dígito.base = num₁.base.

```mermaid
graph TD
  Pb["num₁.base"] --> Cb["num₂.base"]
  Pb --> Db["dígito.base"]
  Pb --> Pv["num₁.val"]
  Cv["num₂.val"] --> Pv
  Dv["dígito.val"] --> Pv
```

![Grafo de dependências de num → num dígito](imagens_04/slide_436_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 37 — Grafos de dependência e ordem de avaliação (página 37 do PDF; origem: slide 437 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** são mostrados o grafo de dependências para a regra **num → dígito** e o grafo para a regra **dígito → 9**.

**Explicação didática:** em num → dígito a base desce e o val sobe. Em dígito → 9 o val depende da base, porque a tabela devolve erro para 9 quando a base é 8.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** primeiro grafo: “base num val” sobre “base dígito val”, com seta de base para base (descendo), tracejado num–dígito e seta de val para val (subindo). Segundo grafo: “base dígito val” com tracejado até 9 e seta curva de base para val. Ao lado, a tabela completa da gramática de base e val.

**Interpretação didática:** as setas correspondem a dígito.base = num.base, num.val = dígito.val e dígito.val = if dígito.base = 8 then erro else 9.

```mermaid
graph TD
  Nb[num.base] --> Db[dígito.base]
  Dv[dígito.val] --> Nv[num.val]
```

```mermaid
graph LR
  B[dígito.base] --> V[dígito.val]
```

![Grafo de dependências de num → dígito](imagens_04/slide_437_img_1.png)

![Grafo de dependências de dígito → 9](imagens_04/slide_437_img_2.png)

![Gramática de atributos para base e val](imagens_04/slide_416_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 38 — Grafos de dependência e ordem de avaliação (página 38 do PDF; origem: slide 438 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o grafo de dependências para a cadeia **345o** é mostrado.

**Explicação didática:** juntando os grafos das regras: a base parte de basecar (o), entra no num superior e desce até cada dígito; os val sobem dos dígitos até base-num.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** árvore tracejada de base-num → num e basecar (→ o); num → num e dígito (→ 5); num → num e dígito (→ 4); num → dígito (→ 3). Em cada nível aparecem os rótulos base, num, val; as setas repetem os padrões dos slides 35 a 37 (base descendo e para o val do próprio nó; val subindo).

**Interpretação didática:** é a união dos grafos das regras usadas na árvore de 345o (slide 17).

![Grafo de dependências da cadeia 345o](imagens_04/slide_438_img_1.png)

Limitação: o grafo tem muitos cruzamentos de setas e não foi convertido em Mermaid; a imagem preserva a estrutura.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 39 — Grafos de dependência e ordem de avaliação (página 39 do PDF; origem: slide 439 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** como formular um algoritmo para computar os atributos de uma gramática de atributos? O algoritmo deve computar o atributo em cada nó do grafo de dependências antes de tentar computar qualquer atributo sucessor. Uma ordem de percurso do grafo que obedeça a essa restrição é denominada **ordenação topológica**. Uma condição necessária e suficiente para a existência de uma ordenação topológica é que o grafo seja acíclico; esse grafo é denominado **grafo direcionado acíclico**, ou **DAG**.

**Explicação didática:** se houvesse um ciclo, um atributo dependeria indiretamente de si mesmo e não haveria por onde começar; sem ciclos, existe uma ordem válida.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 40 — Grafos de dependência e ordem de avaliação (página 40 do PDF; origem: slide 440 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o grafo de dependências para a cadeia **345o** é um DAG. Exemplos de ordenação possíveis:

- 1 2 3 4 5 6 7 8 9 10 11 12 13 14
- 12 6 9 1 2 11 3 8 4 5 7 10 13 14

**Explicação didática:** as duas sequências são apresentadas como ordenações topológicas do mesmo grafo: em cada uma, um atributo só aparece depois daqueles de que depende.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** à esquerda, o mesmo grafo do slide 38; à direita, o grafo com os 14 atributos numerados em círculos (por exemplo, 1 em base de basecar, 2 a 5 nos base que descem pela árvore, 14 em val de base-num).

**Interpretação didática:** a numeração permite ler as ordenações listadas no slide.

![Grafo de dependências da cadeia 345o](imagens_04/slide_438_img_1.png)

![Grafo de 345o com atributos numerados de 1 a 14](imagens_04/slide_440_img_2.png)

Limitação: a posição exata de cada número no grafo deve ser conferida na imagem; o grafo não foi convertido em Mermaid.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 41 — Grafos de dependência e ordem de avaliação (página 41 do PDF; origem: slide 441 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** na imagem anterior, os nós 1, 6, 9 e 12 são raízes do grafo. Uma **raiz** de um grafo é um **nó sem predecessores**. Os valores de atributos nesses nós não dependem de outros atributos e são computados diretamente com base em informação disponível.

**Explicação didática:** por isso a segunda ordenação do slide 40 pode começar por 12, 6, 9 e 1: são atributos que não esperam por nenhum outro.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 42 — Grafos de dependência e ordem de avaliação (página 42 do PDF)

### Conteúdo em palavras

**Informação explícita:** um algoritmo para a análise de atributos pode se basear na construção do grafo de dependências durante a compilação. Como a construção do grafo de dependências se baseia na árvore de análise sintática específica durante a compilação, esse método é denominado **método de árvore de análise sintática**. Uma gramática de atributos deve ser testada previamente quanto à ausência de circularidades. Em uma gramática de atributos geral, determinar propriedades de avaliação pode ser computacionalmente difícil; por isso, na prática, são utilizadas subclasses de gramáticas de atributos com propriedades que garantem uma ordem de avaliação eficiente. Além disso, a complexidade dessa abordagem é muito alta.

**Explicação didática:** o método monta o grafo para cada programa compilado e depois busca uma ordem de avaliação. O slide aponta dois custos: verificar previamente a ausência de ciclos e a complexidade alta.

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 43 — Grafos de dependência e ordem de avaliação (página 43 do PDF; origem: slide 443 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** **uma alternativa** adotada em praticamente todos os compiladores é o projetista analisar a gramática de atributos e **fixar uma ordem para a avaliação** desses atributos **durante a construção do compilador**. O método é denominado **método baseado em regras**.

**Explicação didática:** a diferença em relação ao slide anterior é o momento da decisão: a ordem é escolhida uma vez, ao construir o compilador, e não a partir da árvore de cada compilação.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 44 — Atributos sintetizados e herdados (página 44 do PDF; origem: slide 444 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** a avaliação de atributos baseada em regras depende de um percurso explícito ou implícito da árvore sintática. Diferentes tipos de percursos têm poderes diferentes em termos dos tipos de dependências de atributos que podem manipular. Precisamos **classificar os atributos por seus tipos de dependências**.

**Explicação didática:** o slide motiva a classificação que vem a seguir (sintetizados e herdados): o tipo de dependência determina que percurso da árvore serve.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 45 — Atributos sintetizados e herdados (página 45 do PDF; origem: slide 445 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** **DEFINIÇÃO.** Um atributo é **sintetizado** se todas as suas dependências apontarem de filho para pai na árvore de análise sintática. De modo equivalente, um atributo a é sintetizado se, dada uma regra gramatical A → X₁X₂ … X_n, a única equação de atributos associada com um a à esquerda tiver a forma:

```
A.a = f(X1.a1, ..., X1.ak, ..., Xn.a1, ..., Xn.ak)
```

Uma gramática de atributos em que todos os atributos são sintetizados é denominada **gramática S-atribuída**.

**Explicação didática:** sintetizado significa que o valor do pai é calculado só a partir dos filhos. O val dos números sem sinal e das expressões dos exemplos anteriores tem essa forma.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 46 — Atributos sintetizados e herdados (página 46 do PDF; origem: slide 446 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** se uma árvore sintática foi construída por um analisador sintático, os valores de atributos de uma gramática S-atribuída podem ser computados por um único percurso ascendente (em pós-ordem) da árvore, pelo pseudocódigo:

```
procedure Pós-Eval(T: nó-árvore);
begin
  for cada filho C de T do
    Pós-Eval (C);
  compute cada atributo sintetizado de T;
end;
```

**Explicação didática:** primeiro se processam todos os filhos e só depois o próprio nó; assim, quando o nó é calculado, os atributos dos filhos já estão prontos.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 47 — Atributos sintetizados e herdados (página 47 do PDF; origem: slide 447 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo: a gramática para expressões de aritmética de inteiros simples:

```
exp → exp + termo | exp – termo | termo
termo → termo * fator | fator
fator → ( exp ) | número
```

**Explicação didática:** todos os atributos val dessa gramática são sintetizados, o que a torna adequada ao Pós-Eval; o código C correspondente aparece no slide seguinte.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela com as colunas “Regra gramatical” e “Regras semânticas”.

**Interpretação didática:** é a mesma gramática de atributos para val do slide 12.

| Regra gramatical | Regras semânticas |
|---|---|
| exp₁ → exp₂ + termo | exp₁.val = exp₂.val + termo.val |
| exp₁ → exp₂ − termo | exp₁.val = exp₂.val − termo.val |
| exp → termo | exp.val = termo.val |
| termo₁ → termo₂ * fator | termo₁.val = termo₂.val * fator.val |
| termo → fator | termo.val = fator.val |
| fator → ( exp ) | fator.val = exp.val |
| fator → **número** | fator.val = **número**.val |

![Gramática de atributos para val de expressões](imagens_04/slide_447_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 48 — Atributos sintetizados e herdados (página 48 do PDF; origem: slide 448 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o código em linguagem C seria:

```c
typedef enum {
  Mais,Menos,Vezes} OpKind;
typedef enum {
  OpKind,ConstKind} ExpKind;
typedef struct streenode {
  ExpKind kind;
  OpKind op;
  struct streenode *lchild, *rchild;
  int val;
} STreeNode;
typedef STreeNode *SyntaxTree;
```

```c
void postEval(SyntaxTree t) {
  int temp;
  if (t->kind == OpKind) {
    postEval(t->lchild);
    postEval(t->rchild);
    switch (t->op) {
      case Mais:
        t->val = t->lchild->val + t->rchild->val;
        break;
      case Menos:
        t->val = t->lchild->val – t->rchild->val;
        break;
      case Vezes:
        t->val = t->lchild->val * t->rchild->val;
        break;
    }
  }
}
```

**Explicação didática:** postEval segue o Pós-Eval: visita filho esquerdo e direito e só então calcula val do nó conforme o operador. Nós que não são de operador não entram no if. O código usa o nome OpKind tanto para o tipo enumerado de operadores quanto para uma constante de ExpKind, e o sinal de subtração aparece como “–” (traço tipográfico); ambos foram transcritos como estão no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 49 — Atributos sintetizados e herdados (página 49 do PDF; origem: slide 449 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** **DEFINIÇÃO.** Um atributo que não é sintetizado é denominado atributo **herdado**. Os atributos herdados têm dependências que fluem de pai para filhos na árvore sintática ou entre irmãos.

**Explicação didática:** dtipo e base, dos exemplos anteriores, têm dependências desse tipo: dtipo vai de tipo para var-lista (irmãos) e de var-lista para os filhos; base vai de basecar para num e desce para os filhos.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** três diagramas. “Herança de pai para filhos”: nó *a A* com linhas tracejadas para *a B* e *a C* e setas contínuas de A para B e para C. “Herança entre irmãos”: A com tracejados para *a B* e *a C* e seta curva de B para C. “Herança entre irmãos através de ponteiros entre irmãos”: A ligado por tracejado só a *a B*, e B ligado a *a C* por linha tracejada horizontal, com seta curva de B para C.

**Interpretação didática:** ilustra as formas de dependência que caracterizam um atributo herdado.

```mermaid
graph TD
  subgraph H1[Herança de pai para filhos]
    A1[a A] -.- B1[a B]
    A1 -.- C1[a C]
    A1 --> B1
    A1 --> C1
  end
  subgraph H2[Herança entre irmãos]
    A2[A] -.- B2[a B]
    A2 -.- C2[a C]
    B2 --> C2
  end
  subgraph H3[Herança entre irmãos através de ponteiros entre irmãos]
    A3[A] -.- B3[a B]
    B3 -.- C3[a C]
    B3 --> C3
  end
```

![Três formas de herança de atributos](imagens_04/slide_449_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 50 — Atributos sintetizados e herdados (página 50 do PDF; origem: slide 450 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** atributos herdados podem ser computados por um percurso em pré-ordem, ou pela combinação de pré-ordem e in-ordem, pelo pseudocódigo:

```
procedure Pré-Eval(T: nó-árvore);
begin
  for cada filho C de T do
    compute cada atributo herdado de C;
  Pré-Eval ( C );
end;
```

**Explicação didática:** o atributo do filho é calculado antes de descer até ele, invertendo a ordem do Pós-Eval. Como impresso, a chamada Pré-Eval ( C ) aparece em linha separada do corpo do laço, sem begin/end, embora use a variável C do laço; a transcrição mantém a forma do slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 51 — Atributos sintetizados e herdados (página 51 do PDF; origem: slide 451 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** a ordem da computação dos atributos herdados dos filhos é importante, pois os atributos herdados podem ter dependências entre os atributos dos filhos. A ordem em que cada filho C de T é visitado deve obedecer aos requisitos das dependências.

**Explicação didática:** quando um irmão depende de outro (como var-lista depende de tipo), o irmão de quem se depende precisa ser tratado primeiro.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 52 — Atributos sintetizados e herdados (página 52 do PDF; origem: slide 452 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo: a gramática simples de declarações de variáveis:

```
decl → tipo var-lista
tipo → int | float
var-lista → id , var-lista | id
```

A gramática de atributos é mostrada na tabela.

**Explicação didática:** retoma dtipo como exemplo de atributo herdado, a ser computado no slide seguinte.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela com as colunas “Regra gramatical” e “Regras semânticas”.

**Interpretação didática:** é a mesma gramática de atributos para dtipo do slide 14.

| Regra gramatical | Regras semânticas |
|---|---|
| decl → tipo var-lista | var-lista.dtipo = tipo.dtipo |
| tipo → **int** | tipo.dtipo = integer |
| tipo → **float** | tipo.dtipo = real |
| var-lista₁ → **id**, var-lista₂ | **id**.dtipo = var-lista₁.dtipo; var-lista₂.dtipo = var-lista₁.dtipo |
| var-lista → **id** | **id**.dtipo = var-lista.dtipo |

![Gramática de atributos para dtipo](imagens_04/slide_452_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 53 — Atributos sintetizados e herdados (página 53 do PDF; origem: slide 453 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o pseudocódigo para computar o atributo tipo é:

```
procedure AvalTipo ( T: nó-árvore );
begin
  case tipo-nó de T of
    decl:
      AvalTipo ( tipo filho de T );
      Atribui dtipo de tipo filho de T a var-lista filho de T;
      AvalTipo ( var-lista filho de T );
    tipo:
      if filho de T = int then
        T.dtipo := inteiro
      else
        T.dtipo := real;
    var-lista:
      atribui T.dtipo a primeiro filho de T;
      if terceiro filho de T não é nil then
        begin
          atribui T.dtipo a terceiro filho;
          AvalTipo ( terceiro filho de T );
        end
  end case;
end;
```

Ao lado são repetidas a gramática (decl → tipo var-lista; tipo → int | float; var-lista → id , var-lista | id) e a tabela da gramática de atributos para dtipo.

**Explicação didática:** em decl, primeiro se avalia tipo, depois se copia dtipo para var-lista e só então se desce em var-lista, respeitando a dependência entre irmãos. Em var-lista, dtipo é copiado para o primeiro filho (id) e, se houver, para o terceiro filho (a var-lista depois da vírgula).

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela de dtipo repetida ao lado do código.

**Interpretação didática:** serve de referência para as atribuições do pseudocódigo.

| Regra gramatical | Regras semânticas |
|---|---|
| decl → tipo var-lista | var-lista.dtipo = tipo.dtipo |
| tipo → **int** | tipo.dtipo = integer |
| tipo → **float** | tipo.dtipo = real |
| var-lista₁ → **id**, var-lista₂ | **id**.dtipo = var-lista₁.dtipo; var-lista₂.dtipo = var-lista₁.dtipo |
| var-lista → **id** | **id**.dtipo = var-lista.dtipo |

![Gramática de atributos para dtipo](imagens_04/slide_453_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 54 — Atributos sintetizados e herdados (página 54 do PDF)

### Conteúdo em palavras

**Informação explícita:** o código anterior possui uma mistura de pré-ordem e in-ordem. A figura mostra a árvore de análise sintática e o grafo de dependência para **float x,y**. No canto inferior direito, um quadro repete o pseudocódigo de AvalTipo:

```
procedure AvalTipo ( T: nó-árvore );
begin
  case tipo-nó de T of
    decl:
      AvalTipo ( tipo filho de T );
      Atribui dtipo de tipo filho de T a var-lista filho de T;
      AvalTipo ( var-lista filho de T );
    tipo:
      if filho de T = int then
        T.dtipo := inteiro
      else
        T.dtipo := real;
    var-lista:
      atribui T.dtipo a primeiro filho de T;
      if terceiro filho de T não é nil then
        begin
          atribui T.dtipo a terceiro filho;
          AvalTipo ( terceiro filho de T );
        end
  end case;
end;
```

**Explicação didática:** o quadro é “o código anterior” a que o primeiro item se refere, agora no mesmo slide da figura. Os números nos círculos parecem indicar a ordem em que os nós são tratados por AvalTipo: tipo, a var-lista superior, id (x), a var-lista inferior e id (y). O slide não explica a numeração, por isso essa leitura é interpretação.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** à esquerda, o grafo de float x,y do slide 34 com círculos numerados: 1 junto a tipo, 2 junto à var-lista superior, 3 junto a id (x), 4 junto à var-lista inferior e 5 junto a id (y). Acima, à direita, uma árvore menor: decl com filhos tipo (dtipo = real) e id (x), e uma linha horizontal ligando id (x) a id (y). Abaixo dela, o quadro de código transcrito acima.

**Interpretação didática:** a árvore menor tem a mesma forma da árvore desenhada no slide seguinte, junto ao código em C, em que os id ficam ligados entre si.

```mermaid
graph TD
  D[decl] -.- T["① tipo dtipo"]
  D -.- V1["dtipo var-lista ②"]
  T -.- F[float]
  V1 -.- X["dtipo id (x) ③"]
  V1 -.- C[","]
  V1 -.- V2["dtipo var-lista ④"]
  V2 -.- Y["dtipo id (y) ⑤"]
  T --> V1
  V1 --> X
  V1 --> V2
  V2 --> Y
```

```mermaid
graph TD
  D2[decl] --- T2["tipo<br/>dtipo = real"]
  D2 --- X2["id (x)"]
  X2 --- Y2["id (y)"]
```

![Grafo de float x,y com ordem numerada](imagens_A2/slide_054_img_1.png)

![Árvore sintática de float x,y com ids ligados](imagens_A2/slide_054_img_2.png)

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 55 — Atributos sintetizados e herdados (página 55 do PDF; origem: slide 455 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** código em C:

```c
typedef enum {decl,tipo,id} nodekind;
typedef enum {inteiro,real} typekind;
typedef struct treeNode {
  nodekind kind;
  struct treeNode *lchild, *rchild, *sibling;
  typekind dtype; /* para nós tipo e id */
  char * name; /* apenas para nós id */
} *SyntaxTree;

void evalTipo (SyntaxTree t) {
  switch (t->kind) {
    case decl:
      t->rchild->dtype = t->lchild->dtype;
      evalTipo(t->rchild);
      break;
    case id:
      if (t->sibling != NULL) {
        t->sibling->dtype = t->dtype;
        evalTipo(t->sibling);
      }
      break;
  }
}
```

**Explicação didática:** em decl, o dtype do filho esquerdo (tipo) é copiado para o filho direito (o primeiro id); em cada id, o dtype é passado ao irmão seguinte pelo ponteiro sibling. Corresponde à “herança entre irmãos através de ponteiros entre irmãos” do slide 49.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** árvore pequena no canto inferior esquerdo: decl com filhos tipo (dtipo = real) e id (x); linha horizontal de id (x) a id (y).

**Interpretação didática:** mostra a estrutura de árvore que o código percorre.

![Árvore de decl com ids ligados como irmãos](imagens_04/slide_455_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 56 — Atributos sintetizados e herdados (página 56 do PDF; origem: slide 456 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo: uma gramática de números decimais ou octais:

```
base-num → num basecar
basecar → o | d
num → num dígito | dígito
dígito → 0|1|2|3|4|5|6|7|8|9
```

Essa gramática tem duas características:

1. Há dois atributos: o **atributo sintetizado *val*** e o **atributo herdado *base***, do qual val depende.
2. O atributo base é herdado do filho direito para o filho esquerdo de um base-num. É preciso avaliar os filhos de um ***base-num*** da direita para a esquerda, em vez de da esquerda para a direita.

**Explicação didática:** basecar fica à direita de num, mas é quem define a base; por isso o percurso visita primeiro o filho direito.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela parcial da gramática de base e val (até num → dígito) e o grafo de base-num → num basecar do slide 35.

**Interpretação didática:** o grafo mostra a seta de basecar para num, isto é, da direita para a esquerda.

![Grafo de dependências de base-num → num basecar](imagens_04/slide_456_img_2.png)

![Gramática de atributos para base e val](imagens_04/slide_416_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 57 — Atributos sintetizados e herdados (página 57 do PDF)

### Conteúdo em palavras

**Informação explícita:** pseudocódigo para um procedimento AvalComBase, que computa tanto base como val; base é computada em pré-ordem e val em pós-ordem durante uma única passada. Essas duas frases e o título estão na camada de texto, mas ficam cobertos pelo quadro de código na página renderizada (ver Elemento visual).

```
procedure AvalComBase ( T: árvore-nó );
  begin
    case nó-tipo de T of
      base-num:
        AvalComBase (filho à direita de T);
        atribui base de filho à direita de T a base de filho à esquerda;
        AvalComBase (filho à esquerda de T);
        atribui val de filho à esquerda de T a T.val;
      num:
        atribui T.base a base do filho à esquerda de T;
        AvalComBase ( filho à esquerda de T );
        if filho à direita de T não é nil then // se não é num → dígito
          atribui T.base a base do filho à direita de T;
          AvalComBase ( filho à direita de T );
          if vals de filhos à esquerda e à direita <> erro then
            T.val := T.base*(val de filho à esquerda) + val de filho à direita
          else T.val := erro;
        else T.val := val de filho à esquerda;
      basecar:
        if filho de T = o then T.base := 8
        else T.base := 10;
      dígito:
        if T.base = 8 and filho de T = 8 or 9 then T.val := erro
        else T.val := numval (filho de T);
    end case;
end;
```

**Explicação didática:** em base-num, o filho direito (basecar) é avaliado antes do esquerdo para que a base exista quando num for processado. Em num, a base é passada aos filhos antes de descer (pré-ordem) e val é calculado depois que os filhos retornam (pós-ordem). O comentário do próprio slide, `// se não é num → dígito`, indica que o ramo do `if` trata a regra num → num dígito; quando não há filho à direita, a regra é num → dígito e o `else` copia o val do filho.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** o quadro de código ocupa quase todo o slide e cobre o título e o texto. À direita, sobrepostos ao código, aparecem quatro grafos de dependência: base-num → num basecar (no alto), num → num dígito, num → dígito e dígito → 9. Na borda direita aparece a coluna “Regra gramatical” de uma tabela recortada, com as regras base-num → num basecar, basecar → o, basecar → d, num₁ → num₂ dígito e num → dígito; a coluna de regras semânticas não aparece.

**Interpretação didática:** os grafos servem de referência para as ordens de visita adotadas no pseudocódigo.

![Grafo de base-num → num basecar](imagens_A2/slide_057_img_1.png)

![Grafo de num → num dígito](imagens_A2/slide_057_img_2.png)

![Grafo de num → dígito](imagens_A2/slide_057_img_3.png)

![Grafo de dígito → 9](imagens_A2/slide_057_img_4.png)

![Coluna Regra gramatical visível no slide](imagens_A2/slide_057_img_5.png)

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 58 — Atributos sintetizados e herdados (página 58 do PDF; origem: slide 458 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** nas gramáticas de atributos sintetizados combinados com atributos herdados, se os sintetizados dependerem dos herdados, mas os herdados não dependerem de qualquer atributo sintetizado, é possível computar todos os atributos em uma passada única, como no exemplo anterior. As situações em que os herdados dependem dos sintetizados são mais complexas e exigem mais de uma passada, como no exemplo seguinte.

**Explicação didática:** no exemplo octal, val depende de base, mas base não depende de val; por isso uma passada bastou.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 59 — Atributos sintetizados e herdados (página 59 do PDF; origem: slide 459 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** considere a gramática de expressões `exp → exp / exp | num | num.num`. Ela tem uma única operação, a divisão, indicada pelo token “/”, e duas versões de números: inteiros e de ponto flutuante. As operações podem ser interpretadas de maneiras distintas, dependendo de serem de ponto flutuante ou de inteiros, ou seja, de frações serem permitidas: se não forem permitidas, 5/4 = 1; se forem permitidas, 5/4 = 1,25.

**Explicação didática:** o mesmo símbolo “/” pode significar divisão sem fração ou com fração; o significado depende do tipo dos operandos.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 60 — Atributos sintetizados e herdados (página 60 do PDF; origem: slide 460 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** suponha uma linguagem de programação que exija que as expressões mistas sejam promovidas para ponto flutuante. A expressão 5/2/2.0 vale 1,25; a expressão 5/2/2 vale 1. A descrição dessa semântica requer três atributos:

- um atributo booleano sintetizado ***éFlut*** (indica se alguma parte de uma expressão tem valor de ponto flutuante);
- um atributo herdado ***etipo***, com valores int e float;
- o valor ***val*** computado de cada subexpressão, que depende do *etipo* herdado.

Também requer que a expressão do topo seja identificada para que se saiba que não há outras subexpressões a considerar, o que é feito estendendo a gramática com um símbolo inicial: *S → exp*.

**Explicação didática:** em 5/2/2.0, a presença de 2.0 torna toda a expressão de ponto flutuante: 5/2 = 2,5 e 2,5/2,0 = 1,25. Em 5/2/2 tudo é inteiro: 5/2 = 2 e 2/2 = 1. Para saber o tipo de uma subexpressão é preciso olhar a expressão inteira (éFlut sobe) e depois devolver essa decisão às partes (etipo desce).

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 61 — Atributos sintetizados e herdados (página 61 do PDF; origem: slide 461 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** a primeira passada computa o atributo sintetizado ***éFlut*** por um percurso em pós-ordem. A segunda passada computa o atributo herdado ***etipo*** e o atributo sintetizado ***val*** em um percurso combinado em pré-ordem e pós-ordem.

**Explicação didática:** etipo depende de éFlut, que só fica conhecido depois de percorrer a expressão; por isso são necessárias duas passadas, como antecipado no slide 58.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela com as colunas “Regra gramatical” e “Regras semânticas”.

**Interpretação didática:** é a gramática de atributos para éFlut, etipo e val; na regra de divisão aparecem div (quando etipo = int) e / (caso contrário).

| Regra gramatical | Regras semânticas |
|---|---|
| S → exp | exp.etipo = **if** exp.éFlut **then** float **else** int; S.val = exp.val |
| exp₁ → exp₂ / exp₃ | exp₁.éFlut = exp₂.éFlut **or** exp₃.éFlut; exp₂.etipo = exp₁.etipo; exp₃.etipo = exp₁.etipo; exp₁.val = **if** exp₁.etipo = int **then** exp₂.val **div** exp₃.val **else** exp₂.val / exp₃.val |
| exp → **num** | exp.éFlut = **false**; exp.val = **if** exp.etipo = int **then** **num**.val **else** Float(**num**.val) |
| exp → **num.num** | exp.éFlut = **true**; exp.val = **num.num**.val |

![Gramática de atributos para éFlut, etipo e val](imagens_04/slide_461_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 62 — A dependência entre a computação de atributos e a sintaxe (página 62 do PDF; origem: slide 462 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide introduz a seção “A dependência entre a computação de atributos e a sintaxe”, sem desenvolver conteúdo.

**Explicação didática:** é uma transição.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 63 — A dependência entre a computação de atributos e a sintaxe (página 63 do PDF)

### Conteúdo em palavras

**Informação explícita:** **TEOREMA.** Dada uma gramática de atributos, todos os atributos herdados podem ser transformados em atributos sintetizados por meio de modificações apropriadas da gramática, sem alterar a linguagem dessa gramática.

**Explicação didática:** o caráter herdado ou sintetizado de um atributo depende da forma da gramática: reescrevendo as regras, o mesmo conjunto de cadeias pode ser descrito com atributos sintetizados.

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 64 — A dependência entre a computação de atributos e a sintaxe (página 64 do PDF)

### Conteúdo em palavras

**Informação explícita:** a seguir, um exemplo de como um atributo herdado pode ser transformado em atributo sintetizado por meio de modificações da gramática.

**Explicação didática:** é um slide de transição: anuncia o exemplo que vem no slide seguinte, aplicado ao teorema do slide 63.

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 65 — A dependência entre a computação de atributos e a sintaxe (página 65 do PDF; origem: slide 464 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo: a gramática simples de declarações de variáveis:

```
decl → tipo var-lista
tipo → int | float
var-lista → id , var-lista | id
```

O atributo ***dtipo*** da gramática de atributos é herdado. Mas, se a gramática for reescrita como:

```
decl → var-lista id
var-lista → var-lista id , | tipo
tipo → int | float
```

1. as mesmas cadeias serão aceitas;
2. o atributo ***dtipo*** passará a ser sintetizado.

**Explicação didática:** na gramática reescrita, tipo fica no fundo da recursão à esquerda de var-lista, e var-lista.dtipo é obtido de baixo para cima a partir de tipo.dtipo.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** duas tabelas com as colunas “Regra gramatical” e “Regras semânticas”: a primeira é a gramática de dtipo original (slide 14); a segunda corresponde à gramática reescrita.

**Interpretação didática:** comparar as tabelas mostra o dtipo saindo de tipo e subindo pela var-lista.

| Regra gramatical | Regras semânticas |
|---|---|
| decl → tipo var-lista | var-lista.dtipo = tipo.dtipo |
| tipo → **int** | tipo.dtipo = integer |
| tipo → **float** | tipo.dtipo = real |
| var-lista₁ → **id**, var-lista₂ | **id**.dtipo = var-lista₁.dtipo; var-lista₂.dtipo = var-lista₁.dtipo |
| var-lista → **id** | **id**.dtipo = var-lista.dtipo |

| Regra gramatical | Regras semânticas |
|---|---|
| decl → var-lista **id** | **id**.dtipo = var-lista.dtipo |
| var-lista₁ → var-lista₂ **id**, | var-lista₁.dtipo = var-lista₂.dtipo; **id**.dtipo = var-lista₁.dtipo |
| var-lista → tipo | var-lista.dtipo = tipo.dtipo |
| tipo → **int** | tipo.dtipo = inteiro |
| tipo → **float** | tipo.dtipo = real |

![Gramática de atributos original para dtipo](imagens_04/slide_464_img_1.png)

![Gramática de atributos reescrita para dtipo](imagens_04/slide_464_img_2.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 66 — A dependência entre a computação de atributos e a sintaxe (página 66 do PDF; origem: slide 465 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o exemplo é a declaração **`float x,y`**. As dependências entre os dois valores *`id.dtipo`* e os valores do pai ou do irmão são desenhadas com linhas tracejadas. Essas dependências "parecem ser violações do fato de não ocorrerem atributos herdados". Mas, na verdade, essas dependências estão sempre nas folhas da árvore de análise sintática, são não recursivas e não são vistas como heranças.

**Explicação didática:** o slide mostra que, nessa organização da gramática, o valor de `dtipo` chega aos identificadores por arestas que só tocam folhas (`id`). Por isso o material não as trata como atributos herdados no sentido pleno: elas não se propagam recursivamente pela árvore.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** árvore de análise sintática com linhas tracejadas entre nós. A raiz é `decl`, com filhos `var-lista` e `id (y)`. O `var-lista` superior tem filhos `var-lista`, `id (x)` e `,`. O `var-lista` inferior desce por `tipo` até a folha `float`. Ao lado dos nós aparecem rótulos `dtipo = real`: junto de `tipo`, do `var-lista` inferior, do `var-lista` superior, de `id (x)` e de `id (y)`. Setas sólidas ligam: o `dtipo = real` de `tipo` ao do `var-lista` inferior; o do `var-lista` inferior ao do `var-lista` superior; e, a partir do `dtipo = real` do `var-lista` superior, uma seta desce ao `dtipo = real` de `id (x)` e uma seta curva tracejada vai até o `dtipo = real` de `id (y)`.

**Interpretação didática:** o valor `real` sobe de `tipo` até a lista (fluxo sintetizado) e só no fim é repassado às folhas `id`, que é o caso que o slide diz não ser contado como herança.

![Árvore de float x,y com dependências de dtipo](imagens_04/slide_465_img_1.png)

```mermaid
graph TD
  decl --- VL1["var-lista (dtipo = real)"]
  decl --- IDY["id (y) — dtipo = real"]
  VL1 --- VL2["var-lista (dtipo = real)"]
  VL1 --- IDX["id (x) — dtipo = real"]
  VL1 --- V[","]
  VL2 --- T["tipo (dtipo = real)"]
  T --- F[float]
  T -. dtipo .-> VL2
  VL2 -. dtipo .-> VL1
  VL1 -. dtipo .-> IDX
  VL1 -. dtipo .-> IDY
```

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 67 — A tabela de símbolos (página 67 do PDF; origem: slide 466 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção "A tabela de símbolos", sem desenvolver conteúdo.

**Explicação didática:** é uma transição para o estudo da estrutura que guarda as informações dos nomes declarados.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 68 — A tabela de símbolos (página 68 do PDF)

### Conteúdo em palavras

**Informação explícita:** a tabela de símbolos pode ser vista como uma estrutura de dados que fornece informações de contexto às diferentes etapas da análise semântica. É também a principal estrutura de dados depois da árvore sintática. As principais operações na tabela de símbolos são:

- **inserir** → utilizada para armazenar informações fornecidas pelas declarações de nomes durante o processamento dessas declarações;
- **verificar** → requerida para recuperar a informação associada a um nome quando o nome é utilizado no código;
- **remover** → requerida para remover a informação fornecida por uma declaração quando essa declaração não mais se aplicar.

**Explicação didática:** as três operações acompanham o ciclo de vida de um nome: ele entra na tabela na declaração, é buscado nos usos e sai quando a declaração deixa de valer.

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 69 — A tabela de símbolos (página 69 do PDF; origem: slide 468 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** a informação que deve ser armazenada na tabela de símbolos é função da estrutura e do objetivo das declarações. Normalmente inclui informações sobre tipos de dados, região de aplicabilidade (escopo) e localização na memória.

**Explicação didática:** o conteúdo de cada entrada não é fixo; depende do que as declarações da linguagem precisam registrar.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 70 — A estrutura da tabela de símbolos (página 70 do PDF; origem: slide 469 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção "A estrutura da tabela de símbolos", sem desenvolver conteúdo.

**Explicação didática:** transição para as formas de organizar a tabela.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 71 — A estrutura da tabela de símbolos (página 71 do PDF; origem: slide 470 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** a eficiência das operações básicas (inserir, verificar e remover) varia de acordo com a organização da estrutura de dados. A análise da eficiência para diferentes organizações é assunto da disciplina Estruturas de Dados. Implementações típicas são: listas lineares; árvores de busca (árvores de busca binárias, árvores AVL, árvores B); tabelas de hashing.

**Explicação didática:** o slide lista as três famílias de estrutura que serão comparadas no slide seguinte.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 72 — A estrutura da tabela de símbolos (página 72 do PDF; origem: slide 471 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:**

- **Listas lineares** são estruturas básicas para implementações fáceis e diretas das três operações básicas. Podem ser boas para um compilador em que a velocidade de compilação não seja tão essencial: compiladores experimentais ou protótipos; um interpretador para programas muito pequenos.
- As **estruturas de árvores** de busca são menos úteis para a tabela de símbolos, por não apresentarem boa eficiência no pior caso e pela complexidade da operação remover.
- **Tabelas de hashing** são frequentemente utilizadas por oferecerem custo médio aproximadamente constante para busca e inserção.

**Explicação didática:** a comparação privilegia a tabela de hashing pelo custo médio; a lista vale pela simplicidade e a árvore perde pelo pior caso e pela remoção.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 73 — A estrutura da tabela de símbolos (página 73 do PDF; origem: slide 472 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** uma tabela de hashing é uma matriz cujas células são denominadas **repositórios**, indexada por um intervalo de inteiros. Uma **função de hashing** transforma a chave de busca (o nome do identificador) em um valor inteiro dentro do intervalo de índices; o item correspondente à chave é armazenado no repositório naquele índice. A função deve distribuir os índices de forma tão uniforme quanto possível pelo intervalo, para minimizar as colisões. Uma **colisão** ocorre quando duas ou mais chaves são mapeadas para o mesmo índice pela função de hashing, e provoca degradação no desempenho.

**Explicação didática:** a qualidade da função de hashing está ligada à distribuição dos nomes pelos repositórios; quanto mais colisões, pior o desempenho.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 74 — A estrutura da tabela de símbolos (página 74 do PDF; origem: slide 473 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** uma questão importante é a **resolução de colisões**. Um método aloca o espaço estritamente necessário para um único item em cada repositório e **resolve as colisões pela inserção de novos itens em repositórios sucessivos**; é denominado **endereçamento aberto**. Nele, o conteúdo da tabela é limitado pelo tamanho da matriz; à medida que a matriz é preenchida, as colisões se tornam cada vez mais frequentes, o que provoca uma degradação significativa no desempenho. Um problema adicional é a dificuldade em implementar uma operação remover.

**Explicação didática:** o endereçamento aberto é apresentado com três limitações: capacidade fixa, piora com o preenchimento e remoção difícil.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 75 — A estrutura da tabela de símbolos (página 75 do PDF; origem: slide 474 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o melhor esquema para a construção de compiladores é denominado **encadeamento separado**: **cada repositório é uma lista linear**, e as colisões são resolvidas pela inserção do novo item na lista do repositório.

**Explicação didática:** em vez de procurar outro repositório, os itens que colidem ficam encadeados na mesma posição.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** três colunas rotuladas "Índices", "Repositórios" e "Listas de itens". Índices 0 a 4. O repositório 0 aponta para um item `i`; o 1 aponta para `tamanho`, que aponta para `j`; os repositórios 2 e 4 contêm um ponto (sem lista); o 3 aponta para `temp`. O último item de cada lista termina com um ponto.

**Interpretação didática:** `tamanho` e `j` colidiram no índice 1 e ficaram na mesma lista, ilustrando o encadeamento separado.

![Tabela de hashing com encadeamento separado](imagens_04/slide_474_img_1.png)

| Índice | Lista de itens |
|---|---|
| 0 | `i` |
| 1 | `tamanho` → `j` |
| 2 | (vazio, ponto) |
| 3 | `temp` |
| 4 | (vazio, ponto) |

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 76 — A estrutura da tabela de símbolos (página 76 do PDF; origem: slide 475 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** uma questão importante é quão grande precisa ser a matriz de repositórios. Tamanhos típicos variam de algumas centenas até cerca de mil. Algumas implementações tradicionais utilizam **tamanhos primos** para a tabela, especialmente em conjunto com determinadas funções de hashing; implementações modernas podem utilizar outras estratégias. O tamanho primo melhora o comportamento das funções mais típicas de hashing. Exemplo: "para uma matriz de repositórios de tamanho 200, o tamanho efetivo deveria ser 211, pois 211 é o menor número primo maior que 200."

**Explicação didática:** o exemplo mostra a regra prática: arredondar o tamanho desejado para o próximo primo.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 77 — A estrutura da tabela de símbolos (página 77 do PDF; origem: slide 476 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** uma função de hashing converte uma cadeia de caracteres (o nome do identificador) em um inteiro no intervalo [0..tamanho-1]. Normalmente isso é feito em três passos:

1. Cada caractere na cadeia é convertido em um inteiro não negativo.
2. Os inteiros são combinados para formar um único inteiro.
3. O inteiro resultante é ajustado para o intervalo [0..tamanho-1].

Um bom método é utilizar repetidamente um número constante **α** como fator multiplicativo para a adição do valor do caractere seguinte. A fórmula exibida é:

$$h = \left(\sum_{i=1}^{n} \alpha^{n-i}\, c_i\right) \mathbf{mod}\ tamanho$$

**Explicação didática:** `c_i` é o valor do i-ésimo caractere e `n` o comprimento do nome; o primeiro caractere recebe o maior expoente de α. O `mod tamanho` realiza o passo 3.

> No slide a constante aparece como "α" no texto e com o símbolo "∝" dentro da fórmula; trata-se da mesma constante.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 78 — A estrutura da tabela de símbolos (página 78 do PDF; origem: slide 477 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo de função de hashing:

```c
#define TAMANHO ...
#define SHIFT 2
int hash(char *chave) {
  int temp = 0;
  int i = 0;
  while (chave[i] != '\0') {
    temp = ((temp << SHIFT) + chave[i]) % TAMANHO;
    ++i;
  }
  return temp;
}
```

**Explicação didática:** o deslocamento `temp << SHIFT` multiplica `temp` por 2^SHIFT = 4, o que corresponde ao fator α do slide anterior com α = 4; o `% TAMANHO` aplicado a cada passo mantém o valor no intervalo de índices.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 79 — Declarações (página 79 do PDF; origem: slide 478 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção "Declarações", sem desenvolver conteúdo.

**Explicação didática:** transição para os tipos de declaração tratados pela tabela de símbolos.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 80 — Declarações (página 80 do PDF; origem: slide 479 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** existem quatro tipos básicos de declarações que ocorrem com frequência: declarações de variáveis; declarações de procedimentos e funções; declarações de constantes; declarações de tipos. Costuma ser mais fácil utilizar uma tabela de símbolos para os nomes de todos os diferentes tipos de declarações, principalmente quando a linguagem não permite o uso do mesmo nome em diferentes declarações. Ocasionalmente pode ser melhor utilizar uma tabela de símbolos separada para cada tipo de declaração.

**Explicação didática:** a escolha entre uma tabela única ou várias depende de a linguagem permitir ou não reutilizar o mesmo nome em categorias diferentes.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 81 — Declarações (página 81 do PDF; origem: slide 480 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** os atributos vinculados a um nome por uma declaração variam com o tipo de declaração. As **declarações de constantes** associam valores a nomes. As **declarações de tipos** vinculam nomes a tipos recentemente construídos e podem também criar nomes substitutos para tipos com nomes já existentes. As **declarações de variáveis** frequentemente vinculam nomes a tipos de dados e podem também vincular implicitamente outros atributos, como o escopo, a alocação de memória e o tempo de vida.

**Explicação didática:** cada tipo de declaração preenche campos diferentes na entrada do nome.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 82 — Regras de escopo e estrutura de blocos (página 82 do PDF; origem: slide 481 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção "Regras de escopo e estrutura de blocos", sem desenvolver conteúdo.

**Explicação didática:** transição para escopo e blocos.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 83 — Regras de escopo e estrutura de blocos (página 83 do PDF; origem: slide 482 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** as regras de escopo em linguagens de programação variam muito, mas existem diversas regras comuns a muitas linguagens. Serão discutidas duas: a declaração antes do uso e a regra do aninhamento mais próximo para a estrutura de blocos.

**Explicação didática:** o slide anuncia as duas regras desenvolvidas nos slides 84 a 89.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 84 — Regras de escopo e estrutura de blocos (página 84 do PDF)

### Conteúdo em palavras

**Informação explícita:** a **declaração antes do uso** exige que um nome seja declarado no texto de um programa antes de qualquer referência a ele. Isso possibilita:

- que a tabela de símbolos seja construída durante a análise sintática;
- que as verificações na tabela sejam efetuadas assim que uma referência a um nome seja encontrada no código.

A declaração antes do uso permite a compilação de uma passada. Algumas linguagens não exigem a declaração antes do uso.

**Explicação didática:** se todo nome já foi declarado quando aparece, o compilador pode verificar tudo durante a única leitura do programa. O slide não diz o que acontece nas linguagens que não exigem a declaração antes do uso.

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 85 — Regras de escopo e estrutura de blocos (página 85 do PDF; origem: slide 484 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** a **estrutura de blocos** é uma propriedade comum das linguagens modernas. Um bloco é qualquer construção que possa conter declarações. Em Pascal, os blocos são o programa principal e as declarações de procedimento/função. Em C, um bloco é associado principalmente a uma sequência de comandos delimitada por `{` e `}`. Estruturas e uniões em C também podem ser vistas como blocos, pois contêm declarações de campos. As declarações de classes em linguagens orientadas a objetos são blocos.

**Explicação didática:** o critério do slide é amplo: basta a construção poder conter declarações.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 86 — Regras de escopo e estrutura de blocos (página 86 do PDF; origem: slide 485 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** uma linguagem é **estruturada em blocos** se permitir o aninhamento de blocos dentro de blocos e se o escopo das declarações em um bloco for limitado àquele bloco e aos blocos nele contidos, segundo a regra do aninhamento mais próximo. **Regra do aninhamento mais próximo:** "Dadas diversas declarações diferentes para o mesmo nome, a declaração que se aplica a uma referência é aquela no bloco de aninhamento mais próximo à referência."

**Explicação didática:** uma declaração interna esconde a externa de mesmo nome enquanto se está dentro do bloco interno.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 87 — Regras de escopo e estrutura de blocos (página 87 do PDF; origem: slide 486 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** para implementar os escopos aninhados e a regra do aninhamento mais próximo, a operação **inserir não pode escrever por cima** de declarações anteriores; deve ocultá-las temporariamente. De maneira similar, a operação **remover não pode remover todas as declarações** que correspondam a um nome; deve remover apenas a mais recente. A construção da tabela pode seguir com operações inserir para todos os nomes declarados ao entrar em cada bloco e operações remover correspondentes para os mesmos nomes ao sair de cada bloco.

**Explicação didática:** cada nome se comporta como uma pilha de declarações: entrar no bloco empilha, sair desempilha.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 88 — Regras de escopo e estrutura de blocos (página 88 do PDF; origem: slide 487 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** "Exemplo:" com o código abaixo e três estados da tabela de símbolos.

```c
int i,j;

int f(int tamanho)
{ char i, temp;
  ...
  { double j;
    ...
  }
  ...
  { char * j;
    ...
  }
}
```

**Explicação didática:** o exemplo aplica as operações do slide 87: as declarações internas entram à frente das externas na lista do repositório e saem ao fim do bloco.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** à esquerda, o código (imagem). À direita, três tabelas de hashing com colunas "Índices", "Repositórios" e "Listas de itens", índices 0 a 4, com legendas:

| Índice | (a) Após o processamento das declarações do corpo de `f` | (b) Após o processamento da declaração da segunda declaração composta aninhada dentro do corpo de `f` | (c) Após abandonar o corpo de `f` (e apagar suas declarações) |
|---|---|---|---|
| 0 | `i (char)` → `i (int)` | `i (char)` → `i (int)` | `i (int)` |
| 1 | `tamanho (int)` → `j (int)` | `j (char *)` → `tamanho (int)` → `j (int)` | `j (int)` |
| 2 | vazio | vazio | vazio |
| 3 | `temp (char)` | `temp (char)` | vazio |
| 4 | `f (função)` | `f (função)` | `f (função)` |

**Interpretação didática:** em (a), `i (char)` oculta `i (int)`. Em (b), o `j (char *)` do segundo bloco interno fica à frente do `j (int)` global; o `double j` do primeiro bloco já não aparece, porque foi removido ao sair do bloco. Em (c), restam só as declarações globais `i`, `j` e `f`.

![Código do exemplo de escopo](imagens_04/slide_487_img_1.png)

![Três estados da tabela de símbolos](imagens_04/slide_487_img_2.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 89 — Regras de escopo e estrutura de blocos (página 89 do PDF; origem: slide 488 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** uma alternativa para implementar escopos aninhados é construir uma nova tabela de símbolos para cada escopo e vincular essas tabelas. A operação ***verificar*** continua automaticamente a busca em uma tabela mais externa se não conseguir encontrar um nome na tabela corrente. Abandonar o escopo requer menor esforço: as declarações não precisam ser reprocessadas com operações remover; requer simplesmente o reajuste do ponteiro de acesso para o escopo externo seguinte.

**Explicação didática:** sair de um escopo passa a ser apenas mover um ponteiro para a tabela de fora.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** um quadrado isolado no canto superior esquerdo aponta para a primeira de três tabelas (colunas de cinco repositórios), encadeadas da esquerda para a direita por setas curvas a partir do repositório superior. Tabela 1: um repositório aponta para `j (char *)`. Tabela 2: repositórios apontam para `i (char)`, `tamanho (int)` e `temp (char)`. Tabela 3: repositórios apontam para `i (int)`, `j (int)` e `f (função)`. Os demais repositórios têm um ponto.

**Interpretação didática:** a figura corresponde ao mesmo exemplo do slide 88 no momento do bloco `char * j`: escopo do bloco interno → escopo do corpo de `f` → escopo global.

![Tabelas de símbolos encadeadas por escopo](imagens_04/slide_488_img_1.png)

```mermaid
graph LR
  P[ponteiro de acesso] --> T1["tabela 1: j (char *)"]
  T1 --> T2["tabela 2: i (char), tamanho (int), temp (char)"]
  T2 --> T3["tabela 3: i (int), j (int), f (função)"]
```

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 90 — Tipos de dados e verificação de tipos (página 90 do PDF; origem: slide 489 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção "Tipos de dados e verificação de tipos", sem desenvolver conteúdo.

**Explicação didática:** transição para tipos.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 91 — Tipos de dados e verificação de tipos (página 91 do PDF; origem: slide 490 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** uma das principais tarefas da análise semântica é obter, verificar e manter informações sobre os tipos de dados utilizados pelo programa; algumas linguagens também realizam **inferência de tipos**. Essa informação é utilizada para garantir que cada parte de um programa faça sentido para as regras de tipos da linguagem (**verificação de tipos**). As informações sobre tipos podem ser estáticas, dinâmicas ou uma combinação de ambas. Com informações estáticas sobre tipos, pode-se determinar a quantidade de memória requerida para alocação de cada variável e a forma de acesso à memória, e o ambiente de execução é simplificado.

**Explicação didática:** conhecer os tipos em tempo de compilação permite decidir de antemão tamanho e acesso das variáveis.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 92 — Tipos de dados e verificação de tipos (página 92 do PDF; origem: slide 491 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** um **tipo de dados** é um conjunto de valores com certas operações sobre esses valores. Esses conjuntos são, em geral, descritos por uma **expressão de tipos**, como um nome de tipo (`integer`) ou uma expressão estruturada (`array [1..10] of real`). As expressões de tipos podem ocorrer em diversos pontos de um programa, como em **declarações de variáveis** ou na **definição de um novo tipo**. Também é possível que as informações de tipos sejam implícitas, como em

```
const saudacao = "Ola pessoal!!!";
```

O slide diz: "Está implícito de *saudacao* é um array de caracteres", isto é, o tipo de `saudacao` (array de caracteres) não é escrito, mas decorre do valor.

**Explicação didática:** o tipo pode vir escrito numa expressão de tipos ou ser deduzido do contexto, como no caso da constante.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 93 — Tipos de dados e verificação de tipos (página 93 do PDF; origem: slide 492 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** informações sobre tipos **são mantidas na tabela de símbolos** e recuperadas pelo verificador de tipos. Novos tipos são inferidos a partir desses tipos e associados aos nós apropriados na árvore sintática. Exemplo: na expressão `a[i]`, os tipos de `a` e `i` são capturados da tabela de símbolos. Se `a` tiver tipo `array [1..10] of real` e `i` tiver tipo `integer`, a subexpressão `a[i]` será determinada como correta quanto aos tipos e terá tipo `real`. Saber se `i` tem um valor entre 1 e 10 é uma questão de verificação de intervalo, que não é determinável estaticamente.

**Explicação didática:** o verificador garante a compatibilidade dos tipos, mas não o valor do índice, que só se conhece em execução.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 94 — Expressões de tipos e construtores de tipos (página 94 do PDF; origem: slide 493 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção "Expressões de tipos e construtores de tipos", sem desenvolver conteúdo.

**Explicação didática:** transição para tipos simples e estruturados.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 95 — Expressões de tipos e construtores de tipos (página 95 do PDF; origem: slide 494 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** uma linguagem de programação sempre contém **tipos pré-construídos** que correspondem a tipos numéricos fornecidos internamente por diversas arquiteturas de máquinas, por exemplo `int` e `double`. As operações sobre tais tipos já existem como instruções de máquina. Existem também tipos elementares como `boolean` ou `char`, cujo comportamento é fácil de implementar. Esses são os **tipos simples**: seus valores não apresentam uma estrutura interna explícita. Uma representação típica para inteiros é a forma de complemento de dois em dois ou quatro bytes.

**Explicação didática:** tipos simples são os blocos básicos a partir dos quais os construtores dos próximos slides montam tipos estruturados.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 96 — Expressões de tipos e construtores de tipos (página 96 do PDF; origem: slide 495 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** em algumas linguagens, pode-se definir **novos tipos simples**; exemplos típicos são os **tipos de intervalo** e os **tipos enumerados**. Em Pascal, o intervalo de inteiros de 0 a 9 pode ser declarado como:

```pascal
type Digito = 0..9;
```

Um tipo enumerado composto pelos nomes vermelho, verde e azul pode ser declarado em C como:

```c
typedef enum {vermelho, verde, azul} Cor;
```

**Explicação didática:** ambos continuam sendo tipos simples, sem estrutura interna, mas com conjunto de valores definido pelo programador.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 97 — Expressões de tipos e construtores de tipos (página 97 do PDF; origem: slide 496 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** novos tipos de dados podem ser criados com construtores de tipos como `array`, `record` ou `struct`. Eles tomam tipos existentes e retornam novos tipos com uma estrutura que depende do construtor. São denominados **tipos estruturados**.

**Explicação didática:** os slides seguintes detalham os construtores matriz, registro, união e ponteiro.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 98 — Expressões de tipos e construtores de tipos (página 98 do PDF; origem: slide 497 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** **MATRIZ**. O construtor de tipo matriz recebe dois parâmetros de tipos: tipo do índice e tipo do componente. Na sintaxe de Pascal o construtor tem a forma `array [tipo índice] of tipo componente`. Exemplo: a expressão de tipos em Pascal

```pascal
array [Cor] of char;
```

cria um tipo matriz cujo tipo de índice é *Cor* e o tipo de componente é *char*.

**Explicação didática:** o índice pode ser um tipo enumerado (o `Cor` do slide 96), não só um intervalo de inteiros.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 99 — Expressões de tipos e construtores de tipos (página 99 do PDF; origem: slide 498 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** comumente, as matrizes são alocadas de forma contígua e dos menores para os maiores índices, o que permite o uso de cálculos automáticos de ajustes dos índices durante a execução. A quantidade de memória requerida é **`n*tamanho`**:

- **n** → quantidade de valores do tipo do índice;
- **tamanho** → quantidade de memória requerida para um valor do tipo do componente.

**Explicação didática:** a alocação contígua é o que torna possível calcular a posição de um elemento a partir do índice.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 100 — Expressões de tipos e construtores de tipos (página 100 do PDF; origem: slide 499 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** **REGISTRO**. Um construtor de tipos **registro** ou **estrutura** recebe uma lista de nomes e tipos associados e constrói um novo tipo, como em C:

```c
struct {
  double r;
  int i;
}
```

Os nomes são usados para acessar os componentes. Exemplo: se `x` for uma variável desse tipo, `x.r` se refere ao seu primeiro componente e `x.i` ao segundo.

**Explicação didática:** diferentemente da matriz, os componentes são acessados por nome, não por índice.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 101 — Expressões de tipos e construtores de tipos (página 101 do PDF; origem: slide 500 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o método de implementação padrão para um registro é a alocação sequencial de memória, com um bloco de memória para cada tipo de componente. Se *double* ocupar 8 bytes e *int* ocupar 4 bytes, a estrutura de registro

```c
struct {
  double r;
  int i;
}
```

exigirá 12 bytes para armazenamento, alocados conforme a figura.

**Explicação didática:** no registro os tamanhos se somam: 8 + 4 = 12 bytes.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** uma faixa horizontal dividida em dois segmentos, "8 bytes" e "4 bytes", lado a lado. Uma seta marcada `r` aponta para o início do segmento de 8 bytes e outra marcada `i` aponta para o início do segmento de 4 bytes.

**Interpretação didática:** `i` começa logo depois que `r` termina; os campos ficam em sequência.

![Layout de memória do registro: r em 8 bytes seguido de i em 4 bytes](imagens_04/slide_500_registro-memoria.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 102 — Expressões de tipos e construtores de tipos (página 102 do PDF; origem: slide 501 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** **UNIÃO**. Uma união permite que diferentes membros compartilhem a mesma região de armazenamento; em cada instante, o programa normalmente interpreta essa região através de um dos membros. Ela está presente em C com a declaração `union`, por exemplo:

```c
union {
  double r;
  int i;
}
```

que define um tipo união dos números reais e inteiros. Cada valor é visto como um real ou um inteiro, mas nunca os dois.

**Explicação didática:** registro guarda todos os campos ao mesmo tempo; união guarda um de cada vez no mesmo espaço.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 103 — Expressões de tipos e construtores de tipos (página 103 do PDF; origem: slide 502 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** a escolha da interpretação desejada fica clara pelo nome do componente utilizado para acessar o valor. Se `x` for uma variável do tipo de união anterior, `x.r` indica o valor de `x` como um número real e `x.i` indica o valor de `x` como um inteiro. O método de implementação padrão para uma união é a alocação de memória em paralelo para cada componente: a memória de cada tipo de componente se sobrepõe à outra. Num quadro, o slide repete a declaração:

```c
union {
  double r;
  int i;
}
```

**Explicação didática:** "em paralelo" quer dizer que todos os componentes começam no mesmo endereço.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 104 — Expressões de tipos e construtores de tipos (página 104 do PDF; origem: slide 503 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** "Se *double* ocupar 8 bytes e *int* ocupar 4 bytes, a estrutura de registro"

```c
unoin {
  double r;
  int i;
}
```

"exigirá 8 bytes para armazenamento", alocados conforme a figura.

**Explicação didática:** pelo contexto (slides 102 e 103), trata-se da união: o tamanho é o do maior componente, 8 bytes. A grafia "unoin" e a expressão "estrutura de registro" estão assim no slide e foram preservadas.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** duas faixas alinhadas à esquerda, uma sobre a outra: a de cima, rotulada `r`, com "8 bytes"; a de baixo, rotulada `i`, mais curta, com "4 bytes".

**Interpretação didática:** `r` e `i` começam no mesmo ponto e se sobrepõem; o espaço total é o da faixa maior.

![Layout de memória da união: r e i sobrepostos](imagens_04/slide_503_uniao-memoria.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 105 — Expressões de tipos e construtores de tipos (página 105 do PDF)

### Conteúdo em palavras

**Informação explícita:** **PONTEIRO**. Um tipo de ponteiro é composto por valores que são referências a valores de outro tipo. O valor de tipo ponteiro é um endereço de memória que armazena um valor de seu tipo básico. Em Pascal, o caractere `^` corresponde ao construtor de tipo ponteiro, e a expressão de tipo `^integer` indica um “ponteiro para inteiros”. Em C, a declaração de um ponteiro utiliza o caractere `*`. A operação básica padrão em um valor de tipo ponteiro é a operação de **derreferenciação**: “Ato de acessar o valor que está armazenado no endereço de memória apontado por um ponteiro.”

**Explicação didática:** o ponteiro guarda um endereço; derreferenciar é seguir esse endereço até o valor que está lá.

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 106 — Expressões de tipos e construtores de tipos (página 106 do PDF; origem: slide 505 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o tamanho e a representação de um ponteiro dependem da arquitetura e da implementação. Em muitas arquiteturas, ponteiros para objetos possuem o tamanho associado ao espaço de endereçamento da máquina.

**Explicação didática:** o slide não fixa um número de bytes para ponteiros; depende da máquina.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 107 — Nomes de tipos, declarações de tipos e tipos recursivos (página 107 do PDF; origem: slide 506 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção "Nomes de tipos, declarações de tipos e tipos recursivos", sem desenvolver conteúdo.

**Explicação didática:** transição para nomeação de tipos.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 108 — Nomes de tipos, declarações de tipos e tipos recursivos (página 108 do PDF; origem: slide 507 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** em geral, linguagens possuem um mecanismo para atribuir nomes a expressões de tipos, conhecido como **declarações de tipos** ou **definições de tipos**. Exemplo em C:

```c
typedef struct {
  double r;
  int i;
} RealIntRec;
```

As declarações de tipos levam os nomes de tipos declarados a serem fornecidos na tabela de símbolos.

**Explicação didática:** `RealIntRec` passa a ser um nome registrado na tabela, que pode ser usado no lugar da expressão `struct` completa.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 109 — Nomes de tipos, declarações de tipos e tipos recursivos (página 109 do PDF; origem: slide 508 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** como os nomes de tipos podem aparecer em expressões de tipos, surgem questões quanto ao uso recursivo dos nomes de tipos. Esses **tipos de dados recursivos** são extremamente importantes para a construção de listas, árvores e muitas outras estruturas. Exemplo:

```c
struct no {
  int valor;
  struct no *próximo;
}
```

**Explicação didática:** o tipo `struct no` se refere a si mesmo pelo campo ponteiro `próximo`, o que permite encadear nós.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 110 — Inferência e verificação de tipos (página 110 do PDF; origem: slide 509 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção "Inferência e verificação de tipos", sem desenvolver conteúdo.

**Explicação didática:** transição para o verificador de tipos em ações semânticas.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 111 — Inferência e verificação de tipos (página 111 do PDF; origem: slide 510 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o verificador de tipos para uma linguagem é descrito em termos de ações semânticas, com base em uma representação de tipos e uma operação **`tipoIgual`**. Seja a gramática abaixo, "ambígua, porém simples para o estudo de regras semânticas":

```
programa → var-decls ; decls
var-decls → var-decls ; var-decl | var-decl
var-decl → id : tipo-exp
tipo-exp → int | bool | array [ num ] of tipo-exp
decls → decls ; decl | decl
decl → if exp then decl | id := exp
exp  → exp + exp | exp or exp | exp [ exp ] | num | true | false | id
```

**Explicação didática:** a gramática separa declarações de variáveis (com tipos `int`, `bool` e `array`) de comandos (`if` e atribuição) e expressões.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 112 — Inferência e verificação de tipos (página 112 do PDF; origem: slide 511 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide repete a gramática do slide 111 (canto inferior esquerdo) e mostra uma tabela de regras gramaticais com as regras semânticas associadas.

**Explicação didática:** é a gramática de atributos completa do verificador; os slides 113 a 116 comentam suas linhas.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela de duas colunas, "Regra gramatical" e "Regras semânticas", transcrita abaixo.

| Regra gramatical | Regras semânticas |
|---|---|
| *var-decl* → **id** : *tipo-exp* | *inserir*(**id**.*nome*, *tipo-exp*.*tipo*) |
| *tipo-exp* → **int** | *tipo-exp*.*tipo* := *inteiro* |
| *tipo-exp* → **bool** | *tipo-exp*.*tipo* := *booleano* |
| *tipo-exp*₁ → **array** [**num**] **of** *tipo-exp*₂ | *tipo-exp*₁.*tipo* := *criaTipoNó*(*matriz*, **num**.*tamanho*, *tipo-exp*₂.*tipo*) |
| *decl* → **if** *exp* **then** *decl* | **if not** *tipoIgual*(*exp*.*tipo*, *booleano*) **then** *tipo-erro*(*decl*) |
| *decl* → **id** := *exp* | **if not** *tipoIgual*(*verificar*(**id**.*nome*), *exp*.*tipo*) **then** *tipo-erro*(*decl*) |
| *exp*₁ → *exp*₂ **+** *exp*₃ | **if not** (*tipoIgual*(*exp*₂.*tipo*, *inteiro*) **and** *tipoIgual*(*exp*₃.*tipo*, *inteiro*)) **then** *tipo-erro*(*exp*₁) ; *exp*₁.*tipo* := *inteiro* |
| *exp*₁ → *exp*₂ **or** *exp*₃ | **if not** (*tipoIgual*(*exp*₂.*tipo*, *booleano*) **and** *tipoIgual*(*exp*₃.*tipo*, *booleano*)) **then** *tipo-erro*(*exp*₁) ; *exp*₁.*tipo* := *booleano* |
| *exp*₁ → *exp*₂ [ *exp*₃ ] | **if** *éTipoMatriz*(*exp*₂.*tipo*) **and** *tipoIgual*(*exp*₃.*tipo*, *inteiro*) **then** *exp*₁.*tipo* := *exp*₂.*tipo*.*filho1* **else** *tipo-erro*(*exp*₁) |
| *exp* → **num** | *exp*.*tipo* := *inteiro* |
| *exp* → **true** | *exp*.*tipo* := *booleano* |
| *exp* → **false** | *exp*.*tipo* := *booleano* |
| *exp* → **id** | *exp*.*tipo* := *verificar*(**id**.*nome*) |

**Interpretação didática:** declarações preenchem a tabela (`inserir`), expressões calculam `tipo` de baixo para cima e comandos só verificam, chamando `tipo-erro` quando a condição falha.

![Tabela de regras semânticas do verificador de tipos](imagens_04/slide_511_img_1.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 113 — Inferência e verificação de tipos (página 113 do PDF; origem: slide 512 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** as **declarações de variáveis** levam o tipo de um identificador a ser inserido na tabela de símbolos. A regra gramatical

```
var-decl → id : tipo-exp
```

tem a ação semântica associada

```
inserir(id.nome, tipo-exp.tipo)
```

**Explicação didática:** é a primeira linha da tabela do slide 112.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 114 — Inferência e verificação de tipos (página 114 do PDF; origem: slide 513 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o tipo estruturado **array** corresponde à ação semântica `criaTipoNó(matriz, tamanho, tipo)`, que constrói um nó de tipo (figura), onde o filho do nó da matriz é a árvore de tipos dada pelo parâmetro `tipo`. Os tipos simples são os nós folha padrão nessa representação de árvore.

**Explicação didática:** tipos são representados como árvores: `array` é um nó interno e `int`/`bool` são folhas.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** uma elipse com o texto **array** e, abaixo, *(tamanho)*; uma linha desce dela até um triângulo com o rótulo *tipo*.

**Interpretação didática:** o triângulo representa uma subárvore de tipo qualquer, filha do nó `array`.

![Nó de tipo array com subárvore tipo](imagens_04/slide_513_img_1.png)

```mermaid
graph TD
  A["array (tamanho)"] --- T[/"tipo (subárvore)"\]
```

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 115 — Inferência e verificação de tipos (página 115 do PDF; origem: slide 514 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** as **declarações** não têm tipos, mas as subestruturas precisarão ser verificadas quanto à correção de tipos. Na declaração **if**, a expressão condicional deve ter tipo booleano. Na declaração de **atribuição**, o tipo da expressão deve ser compatível com o tipo exigido pelo destino, segundo as regras da linguagem; a compatibilidade pode envolver conversão ou coerção de tipos.

**Explicação didática:** corresponde às linhas `decl` da tabela do slide 112. Aqui "declaração" designa os comandos `if` e atribuição da gramática.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 116 — Inferência e verificação de tipos (página 116 do PDF; origem: slide 515 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** **expressões** constantes como números e valores booleanos têm tipos implicitamente definidos inteiro e booleano. Os nomes de variáveis têm seus tipos determinados por uma ação ***verificar*** na tabela de símbolos. Outras expressões são formadas por operadores, como o aritmético `+`, o booleano `or` e o de índices `[]`; em cada caso as subexpressões devem ter o tipo correto para a operação indicada. Regra para os índices de uma matriz:

```
exp1 → exp2 [ exp3 ]
if éTipoMatriz(exp2.tipo) and tipoIgual(exp3.tipo, inteiro)
then exp1.tipo := exp2.tipo.filho1
else tipo-erro(exp1)
```

(No slide, os números 1, 2 e 3 de `exp` e o 1 de `filho` aparecem como subscritos.)

**Explicação didática:** o tipo resultante da indexação é o filho do nó `array`, isto é, o tipo do componente.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 117 — Tópicos adicionais em verificação de tipos (página 117 do PDF; origem: slide 516 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção "Tópicos adicionais em verificação de tipos", sem desenvolver conteúdo.

**Explicação didática:** transição para sobrecarga e conversão.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 118 — Tópicos adicionais em verificação de tipos (página 118 do PDF; origem: slide 517 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** **SOBRECARGA**. Um operador é **sobrecarregado** se o mesmo nome de operador for usado para duas operações distintas. Um exemplo comum é o dos operadores aritméticos, que frequentemente representam operações em diferentes valores numéricos. Exemplo: soma de números **inteiros** e soma de números de **ponto flutuante**.

**Explicação didática:** o mesmo `+` corresponde a operações diferentes conforme o tipo dos operandos, e o verificador precisa decidir qual delas se aplica.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 119 — Tópicos adicionais em verificação de tipos (página 119 do PDF; origem: slide 518 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** **CONVERSÃO E COAÇÃO DE TIPOS**. Uma extensão comum das regras de tipos é permitir expressões aritméticas de tipos misturados, como `2.1 + 3`. Nesse caso:

1. Deve ser determinado um tipo comum que seja compatível com todos os tipos das subexpressões.
2. Operações devem ser aplicadas para converter os valores nas representações apropriadas.

Existem duas abordagens:

1. Exigir que o programador indique uma função de conversão; o exemplo seria escrito como `2.1+FLOAT(3)`.
2. O verificador de tipos efetuar a operação de conversão automaticamente; essa conversão automática é denominada **coação**.

**Explicação didática:** a diferença está em quem escreve a conversão: o programador (explícita) ou o compilador (coação). O slide 115 usa o termo "coerção"; este slide usa "coação".

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 120 — Analisador semântico para a linguagem TINY (página 120 do PDF; origem: slide 519 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção "Analisador semântico para a linguagem TINY", sem desenvolver conteúdo.

**Explicação didática:** transição para o estudo de caso TINY.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 121 — Analisador semântico para a linguagem TINY (página 121 do PDF; origem: slide 520 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** não existem declarações explícitas em TINY, e não existem constantes com nomes, tipos de dados nem procedimentos. Os nomes podem se referir apenas a variáveis, que são declaradas implicitamente pelo uso e são todas do tipo inteiro. A verificação de tipos também é extremamente simples: há apenas dois tipos simples, inteiro e booleano; os únicos valores booleanos são os que resultam da comparação de dois valores inteiros; um valor booleano só pode aparecer na expressão de teste de uma declaração *if* ou *repeat*; um valor booleano não pode ser a saída de uma declaração *write*.

**Explicação didática:** a simplicidade de TINY reduz a análise semântica a poucas verificações sobre onde booleanos podem aparecer.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 122 — Tabela de símbolos para TINY (página 122 do PDF; origem: slide 521 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção "Tabela de símbolos para TINY", sem desenvolver conteúdo.

**Explicação didática:** transição.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 123 — Tabela de símbolos para TINY (página 123 do PDF; origem: slide 522 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** como TINY não tem informações de escopo, e como todas as variáveis têm tipo inteiro, uma tabela de símbolos TINY não precisa conter essas informações. Durante a geração de código, as variáveis deverão ser alocadas na memória; essa informação estará na tabela de símbolos. A tabela também armazenará a lista de linhas nas quais cada variável é acessada.

**Explicação didática:** cada entrada da tabela TINY guarda, portanto, nome, posição de memória e linhas de uso, como mostra o slide 124.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 124 — Tabela de símbolos para TINY (página 124 do PDF; origem: slide 523 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** exemplo de código e tabela de símbolos gerada.

```
 1: { Programa de exemplo
 2:   na linguagem TINY --
 3:   computa o fatorial
 4: }
 5: read x; { entrada de inteiro }
 6: if 0 < x then { não computa se x < = 0 }
 7:   fact := 1;
 8:   repeat
 9:     fact := fact * x;
10:     x := x – 1
11:   until x = 0;
12:   write fact
13: end
```

| Variable Name | Location | Line Numbers |
|---|---|---|
| x | 0 | 5  6  9  10  10  11 |
| fact | 1 | 7  9  9  12 |

**Explicação didática:** `x` aparece duas vezes na linha 10 (`x := x – 1`), por isso o 10 se repete; o mesmo vale para `fact` na linha 9. As posições de memória 0 e 1 seguem a ordem do primeiro uso.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 125 — Tabela de símbolos para TINY (página 125 do PDF; origem: slide 524 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** a estrutura usada para a tabela de símbolos é a tabela de hashing encadeada. A tabela de símbolos é vista no arquivo **symtab.c**.

**Explicação didática:** a tabela de hashing encadeada é o encadeamento separado do slide 75.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** dois ícones de arquivo embutidos no slide, rotulados `symtab.c` (ícone com a inscrição "DEV") e `symtab.h` (ícone de bloco de notas com lápis). São objetos OLE: o conteúdo dos arquivos não aparece na página.

**Interpretação didática:** o slide aponta para o código-fonte da tabela de símbolos do TINY como material complementar, sem reproduzi-lo. Esta transposição não abriu nem reproduz o conteúdo desses arquivos embutidos.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 126 — Analisador semântico para TINY (página 126 do PDF; origem: slide 525 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção "Analisador semântico para TINY", sem desenvolver conteúdo.

**Explicação didática:** transição.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 127 — Analisador semântico para TINY (página 127 do PDF)

### Conteúdo em palavras

**Informação explícita:** "As propriedades de a tabela de símbolos são um **atributo herdado**": a tabela de símbolos pode ser construída por um percurso em **pré-ordem** da árvore sintática. O tipo de dados de uma atribuição é um **atributo sintetizado**: a verificação de tipos pode ser efetuada por um percurso em **pós-ordem**. Para TINY, essa organização é conveniente devido à simplicidade da linguagem; compiladores de linguagens mais complexas podem requerer verificações semânticas em várias passagens.

**Explicação didática:** atributo herdado desce da raiz (pré-ordem visita o pai antes dos filhos); atributo sintetizado sobe dos filhos (pós-ordem visita os filhos antes do pai).

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 128 — Analisador semântico para TINY (página 128 do PDF; origem: slide 527 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** a interface do analisador semântico com o resto do compilador (arquivo **analyze.h**) é composta por dois procedimentos:

- `void buildSymtab(TreeNode *)` → efetua um percurso em pré-ordem da árvore sintática e ativa a função ***st_insert()*** quando encontra identificadores de variáveis na árvore;
- `void typeCheck(TreeNode *)` → efetua um percurso em pós-ordem da árvore sintática e insere tipos de dados nos nós da árvore à medida que eles são computados, registrando erros de verificação de tipos no arquivo "*listing.txt*".

**Explicação didática:** os dois procedimentos implementam os dois percursos descritos no slide 127.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 129 — Analisador semântico para TINY (página 129 do PDF; origem: slide 528 de Compiladores 04)

### Conteúdo em palavras

**Informação explícita:** o slide traz apenas o título e dois arquivos embutidos, `analyze.c` e `analyze.h`.

**Explicação didática:** são os arquivos do analisador semântico de TINY cuja interface foi descrita no slide 128.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** dois ícones de arquivo embutidos, rotulados `analyze.c` (ícone com a inscrição "DEV") e `analyze.h` (ícone de bloco de notas com lápis). São objetos OLE: o conteúdo não aparece na página.

**Interpretação didática:** o slide remete ao código do analisador como material complementar. Esta transposição não abriu nem reproduz o conteúdo desses arquivos embutidos.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 7 de Compiladores 04.

---

## Slide 130 — Compiladores — Ambientes de execução (página 130 do PDF; origem: slide 1 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:** título `Compiladores`; subtítulo `Ambientes de execução`.

**Explicação didática:** O esquema reúne segmentos de código e dados e mostra as direções indicadas para pilha e heap. Os rótulos `high address` e `low address` situam as partes do mapa por endereço.

### Elemento visual

**Classificação:** didaticamente relevante.

![Esquema de memória do processo](imagens_05/slide_01_img_03.jpg)

**Descrição observável:** O diagrama marca endereços altos no topo e baixos na base. Mostra argumentos e variáveis de ambiente no alto; `stack` com seta para baixo; `heap` com seta para cima; e, abaixo, `uninitialized data (bss)`, `initialized data` e `text`. As anotações dizem que `bss` é zerada pelo `exec` e que dados inicializados e código vêm do arquivo do programa.

**Interpretação didática:** O esquema relaciona regiões de dados e código a posições do espaço de endereçamento e indica o crescimento oposto de pilha e heap.

---

## Slide 131 — Ambientes de execução (página 131 do PDF; origem: slide 2 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- As fases de análise léxica, análise sintática e análise semântica estática são predominantemente determinadas pela linguagem-fonte das propriedades da linguagem fonte.
  - São independentes da linguagem alvo.
- A geração de código, por sua vez, depende diretamente do alvo.
- Estudaremos como um compilador gera código executável.
  - A maior parte da geração de código depende dos detalhes da máquina alvo.

**Explicação didática:** A análise léxica, sintática e semântica é apresentada como dependente das propriedades da linguagem-fonte e independente da máquina-alvo. A geração de código depende do alvo.

---

## Slide 132 — Ambientes de execução (página 132 do PDF; origem: slide 3 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Quase todas as linguagens de programação usam um entre três tipos de ambiente de execução:
  - Ambiente totalmente estático.
  - Ambiente baseado em pilhas.
  - Ambiente totalmente dinâmico.
- Também é possível construir ambientes híbridos.

**Explicação didática:** O slide separa três modelos de ambiente de execução e acrescenta que um modelo híbrido também é possível.

---

## Slide 133 — Organização de memória durante a execução de programas (página 133 do PDF; origem: slide 4 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 134 — Organização de memória durante a execução de programas (página 134 do PDF; origem: slide 5 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- A memória de um computador típico é dividida em:
  - Uma área de registradores.
  - Uma memória mais lenta de acesso endereçável não sequencial (RAM).
- A área RAM pode ser subdividida em uma área de código e uma área de dados.
  - Um executável moderno pode possuir várias regiões, como segmentos de código, dados inicializados, dados não inicializados e áreas de memória alocadas em tempo de execução
- Como a área de código é fixada antes da execução, todos os endereços de código são computáveis durante a compilação.
  - A área de código pode ser visualizada da seguinte maneira:

**Explicação didática:** O texto distingue registradores de RAM e separa a RAM em áreas de código e dados. A figura associa cada ponto de entrada a um bloco de código de procedimento.

### Elemento visual

**Classificação:** didaticamente relevante.

![Pontos de entrada e blocos de código](imagens_05/slide_05_img_00.png)

**Descrição observável:** Setas identificadas como pontos de entrada dos procedimentos 1, 2 e n apontam para blocos correspondentes de código; reticências indicam os demais procedimentos.

**Interpretação didática:** A figura relaciona o ponto de entrada de cada procedimento com seu bloco na área de código.

---

## Slide 135 — Organização de memória durante a execução de programas (página 135 do PDF; origem: slide 6 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Dados globais e/ou estáticos de um programa também podem receber endereços fixos de memória.
- Constantes pequenas de tempo de execução como 0 e 1 são, em geral, inseridas diretamente no código pelo compilador.
  - Não recebem alocação de espaço de dados.
- Valores inteiros grandes, valores de ponto flutuante e literais de cadeias de caracteres podem ser armazenados em áreas estáticas ou em seções de constantes, conforme a implementação.
  - São armazenados uma vez no início da execução e capturados de suas localizações pelo código executável.

**Explicação didática:** O slide distingue valores pequenos codificados junto às instruções de dados que recebem endereços fixos ou ficam em áreas de constantes. A localização exata depende da implementação.

---

## Slide 136 — Organização de memória durante a execução de programas (página 136 do PDF; origem: slide 7 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Uma organização típica divide a área de memória em:
  - Uma área de pilha usada para dados cuja alocação ocorre de forma LIFO.
  - Uma área de heap usada para alocação dinâmica que não obedece ao protocolo LIFO.
- É comum a arquitetura da máquina alvo incluir uma pilha de processador.
  - Possibilita o uso do processador para ativações de procedimentos e de seus respectivos retornos.
- Em algumas organizações, a pilha e o heap são alocados em seções separadas da memória.

**Explicação didática:** Pilha e heap seguem regras de alocação diferentes: LIFO para a pilha e alocação dinâmica sem essa regra para o heap. As setas do desenho mostram as direções de crescimento no esquema apresentado.

### Elemento visual

**Classificação:** didaticamente relevante.

![Áreas de código, dados, pilha e heap](imagens_05/slide_07_img_02.png)

**Descrição observável:** O diagrama empilha, de cima para baixo, área de código, área global/estática, pilha, espaço livre e heap. Uma seta aponta da pilha para o espaço livre e outra aponta do heap para o mesmo espaço.

**Interpretação didática:** As setas mostram as direções de crescimento indicadas no slide; o espaço livre aparece entre pilha e heap.

---

## Slide 137 — Organização de memória durante a execução de programas (página 137 do PDF; origem: slide 8 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Uma unidade de alocação de memória importante é o registro de ativação de procedimentos.
  - Contém memória alocada para os dados locais de um procedimento quando ativado.
  - Seus componentes variam conforme a arquitetura, a convenção de chamada e as otimizações do compilador
- Um registro de ativação deve conter, no mínimo, as seguintes seções:
  - Espaço para argumentos (parâmetros).
  - Espaço para registrar informações, entre elas o endereço de retorno.
  - Espaço para dados locais.
  - Espaço para temporários locais.
- Quando os registros de ativação forem mantidos na pilha, eles serão denominados quadros de pilhas.

**Explicação didática:** Um registro de ativação reúne dados necessários a uma ativação de procedimento. O slide lista argumentos, informações de controle, dados locais e temporários; a composição varia com a arquitetura, convenção de chamada e otimizações.

---

## Slide 138 — Organização de memória durante a execução de programas (página 138 do PDF; origem: slide 9 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Os registradores de processadores também fazem parte da estrutura do ambiente de execução.
- A maioria dos processadores possuem registradores de uso específico para acompanhar a execução, como o contador de programa (pc) e o ponteiro de pilhas (sp).
- Pode haver registradores projetados especificamente para acompanhar a ativação de procedimentos.
  - Exemplos:
    - Ponteiro de quadros (fp), que aponta para o registro de ativação corrente.
    - Ponteiro de argumentos (ap), que aponta para a área do registro de ativação reservada para argumentos (valores de parâmetros).

**Explicação didática:** O `pc` e o `sp` acompanham a execução e a pilha; `fp` e `ap` podem localizar, respectivamente, o registro corrente e a área de argumentos.

---

## Slide 139 — Organização de memória durante a execução de programas (página 139 do PDF; origem: slide 10 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Uma parte importante do projeto de um ambiente de execução é a sequência de operações que devem ocorrer quando um procedimento for ativado.
- Essas operações podem incluir:
  - Alocação de memória para o registro de ativações.
  - Computação e armazenamento dos argumentos.
  - Armazenamento e ajuste dos registradores para efetivar a ativação.
- Essas operações são conhecidas como sequência de ativação.

**Explicação didática:** A sequência de ativação reúne operações para preparar a chamada: alocar o registro, computar e guardar argumentos e ajustar registradores.

---

## Slide 140 — Organização de memória durante a execução de programas (página 140 do PDF; origem: slide 11 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- As operações requeridas quando um procedimento retorna, como:
  - colocação do valor de retorno onde ele pode ser acessado pelo ativador;
  - reajuste dos registradores; e
  - liberação da memória de registros de ativação,
- são comumente consideradas parte da sequência de ativação.
- Se necessário, identificaremos como:
  - Sequência de ativação  a parte da sequência de ativação efetuada durante a ativação.
  - Sequência de retorno  a parte efetuada durante o retorno.

**Explicação didática:** O slide primeiro agrupa operações de retorno na sequência de ativação e depois nomeia os trechos: sequência de ativação para a entrada e sequência de retorno para a saída.

---

## Slide 141 — Ambientes de execução totalmente estáticos (página 141 do PDF; origem: slide 12 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 142 — Ambientes de execução totalmente estáticos (página 142 do PDF; origem: slide 13 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Tipo mais simples de ambiente de execução.
- Todos os dados são estáticos.
  - Permanecem fixos na memória durante toda a execução do programa.
- Um exemplo padrão de linguagem com essas características é FORTRAN77.
- Não apenas as variáveis globais, mas todas as variáveis são alocadas estaticamente.
- Cada procedimento tem um único registro de ativação, alocado estaticamente antes da execução.
- Toda a memória de um programa pode ser visualizada conforme a imagem.

**Explicação didática:** No modelo descrito, os dados permanecem em posições fixas e cada procedimento tem um único registro de ativação reservado antes da execução. A figura separa as áreas de código e de dados.

### Elemento visual

**Classificação:** didaticamente relevante.

![Áreas de código e dados estáticas](imagens_05/slide_13_img_00.png)

**Descrição observável:** O retângulo separa área de código e área de dados. A parte de código lista o procedimento principal, os procedimentos 1 a n e reticências. A parte de dados lista dados globais e um registro de ativação para cada procedimento.

**Interpretação didática:** A figura representa a reserva fixa de um registro por procedimento no modelo descrito.

---

## Slide 143 — Ambientes de execução totalmente estáticos (página 143 do PDF; origem: slide 14 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Não permite chamadas recursivas de procedimentos.
- Quando um procedimento é ativado, cada argumento é computado e armazenado em seu ponto de parâmetro apropriado na ativação do procedimento correspondente.
- O endereço de retorno no código do ativador é gravado, e ocorre um salto para o começo do código do procedimento ativado.
- No retorno, um salto simples é efetuado para o endereço de retorno.

**Explicação didática:** O slide afirma que o modelo estático não permite recursão e descreve o armazenamento de argumentos e endereço de retorno nas posições fixas de cada procedimento.

---

## Slide 144 — Ambientes de execução baseados em pilhas (página 144 do PDF; origem: slide 15 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 145 — Ambientes de execução baseados em pilhas (página 145 do PDF; origem: slide 16 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Em uma linguagem que permita ativações recursivas, e na qual as variáveis locais recebam novas posições a cada ativação, os registros de ativação não podem ser alocados estaticamente.
- Devem ser alocados com base em pilhas.
  - Cada novo registro de ativação é alocado no topo da pilha quando uma nova ativação de procedimento ocorrer.
    - Acontece uma colocação na pilha do registro de ativação.
- A pilha de registros de ativação (ou pilha de execução ou pilha de ativação) cresce e diminui segundo as ativações ocorridas.
- Cada procedimento pode ter diversos registros distintos de ativação na pilha de ativação ao mesmo tempo.
  - Cada um representando uma ativação distinta.
  - Requer uma estratégia de controle e acesso a variáveis mais complexa que um ambiente totalmente estático.

**Explicação didática:** A pilha permite criar um registro novo a cada ativação. Assim, várias ativações do mesmo procedimento podem coexistir, o que permite representar chamadas recursivas.

---

## Slide 146 — Ambientes baseados em pilhas sem procedimentos locais (página 146 do PDF; origem: slide 17 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 147 — Ambientes baseados em pilhas sem procedimentos locais (página 147 do PDF; origem: slide 18 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Em uma linguagem na qual todos os procedimentos são globais (como a linguagem C), um ambiente baseado em pilhas requer duas coisas:
  - A manutenção de um ponteiro para o registro de ativação corrente.
    - Para acesso a variáveis locais.
    - Normalmente denominado ponteiro de quadro, ou fp.
    - Em geral é gravado em um registrador (também denominado fp).
  - Um registro da posição ou do tamanho do registro de ativação imediatamente anterior.
    - Para permitir que o registro de ativação seja recuperado.
    - Essa informação é geralmente preservada na ativação corrente como um ponteiro para o registro de ativação anterior.
    - Identificada como vinculação de controle ou vinculação dinâmica. Às vezes é denominado fp velho.
- Pode haver um ponteiro de pilha, ou sp, que aponta para a última posição alocada (ou livre) na pilha de ativação (topo da pilha, ou tos) ou algo equivalente.

**Explicação didática:** O ponteiro de quadro localiza o registro corrente; a vinculação de controle permite recuperar o registro anterior. O ponteiro de pilha marca uma posição no topo da pilha.

---

## Slide 148 — Ambientes baseados em pilhas sem procedimentos locais (página 148 do PDF; origem: slide 19 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Exemplo 1: considere a implementação recursiva do algoritmo de Euclides para computar o máximo divisor comum de dois inteiros não negativos.
  - Suponha que o usuário forneça os valores 15 e 10.

**Código exibido no slide:**

```c
int x,y;
int gcd(int u, int v) {
  if (v == 0)
    return u;
  else
    return gcd(v,u % v);
}
main () {
  scanf("%d%d",&x,&y);
  printf("%d\n",gcd(x,y));
}
```

**Explicação didática:** Para as entradas `15` e `10`, as chamadas mostradas são `gcd(15, 10)`, `gcd(10, 5)` e `gcd(5, 0)`. A última satisfaz a condição `v == 0` e retorna `u`, isto é, `5`.

### Elemento visual

**Classificação:** o diagrama e o trecho de código destacado são didaticamente relevantes; o código está transcrito na seção acima.

![Pilha de ativações de gcd](imagens_05/slide_19_img_01.png)

**Descrição observável:** O desenho mostra `x: 15` e `y: 10`, o registro de `main` e três registros de `gcd` com `(u, v)` igual a `(15, 10)`, `(10, 5)` e `(5, 0)`. As vinculações de controle conectam as ativações; `fp` e `sp` apontam para o registro corrente e a pilha cresce na direção indicada.

**Interpretação didática:** Cada chamada recursiva tem seu próprio registro de ativação, preservando os valores das chamadas anteriores.

---

## Slide 149 — Ambientes baseados em pilhas sem procedimentos locais (página 149 do PDF; origem: slide 20 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Exemplo 2:

**Código exibido no slide:**

```c
int x = 2;
void g(int);
void f(int n) {
  static int x=1;
  g(n);
  x--; // Local
}
void g(int m) {
  int y = m-1;
  if (y > 0) {
    f(y);
    x--; // Global
    g(y);
  }
}
main () {
  g(x);
}
```

**Explicação didática:** O exemplo mantém `x` global e também declara `static int x=1` em `f`. O desenho mostra valores em registros distintos durante a segunda ativação de `g`.

### Elemento visual

**Classificação:** o diagrama e o trecho de código destacado são didaticamente relevantes; o código está transcrito na seção acima.

![Estado da pilha durante g](imagens_05/slide_20_img_02.png)

**Descrição observável:** Na área global/estática aparecem `x: 2` e `x (from f): 1`. A pilha mostra `main`, uma ativação de `g` com `m: 2` e `y: 1`, uma ativação de `f` com `n: 1` e uma segunda ativação de `g` com `m: 1` e `y: 0`; as vinculações de controle e os ponteiros `fp` e `sp` também estão desenhados. A legenda diz: “Durante a segunda ativação de g()”.

**Interpretação didática:** A figura separa os valores estáticos dos registros criados pelas chamadas e exibe o encadeamento de controle no estado indicado.

---

## Slide 150 — Ambientes baseados em pilhas sem procedimentos locais (página 150 do PDF)

### Conteúdo em palavras

**Texto do slide:**

- Uma ferramenta útil para a análise de estruturas de ativação complexas em um programa é a árvore de ativação.
- Cada registro de ativação se torna um nó da árvore.
- Os descendentes de cada nó representam todas as ativações efetuadas durante a ativação que corresponde àquele nó.

**Código exibido no slide (quadro do meio):**

```c
int x = 2;
void g(int);
void f(int n) {
  static int x=1;
  g(n);
  x--; // Local
}
void g(int m) {
  int y = m-1;
  if (y > 0) {
    f(y);
    x--; // Global
    g(y);
  }
}
main () {
  g(x);
}
```

**Código exibido no slide (quadro da direita):**

```c
int x,y;
int gcd(int u, int v) {
  if (v == 0)
    return u;
  else
    return gcd(v,u % v);
}
main () {
  scanf("%d%d",&x,&y);
  printf("%d\n",gcd(x,y));
}
```

**Explicação didática:** a árvore de ativação representa cada chamada como um nó e as chamadas feitas durante ela como descendentes. Os dois programas e as duas árvores abaixo deles mostram uma sequência linear e uma estrutura com ramificações.

### Elemento visual

**Classificação:** didaticamente relevante.

![Duas árvores de ativação](imagens_A2/slide_150_img_1.png)

**Descrição observável:** abaixo dos quadros de código há duas árvores. À esquerda, `main()` chama `gcd(15,10)`, que chama `gcd(10,5)`, que chama `gcd(5,0)`. À direita, `main()` chama `g(2)`, com descendentes `f(1)` e `g(1)`; sob `f(1)` aparece outra chamada `g(1)`.

**Interpretação didática:** o slide não liga cada árvore a um programa por escrito; a correspondência sai de seguir as chamadas. No programa de `gcd`, com entrada 15 e 10 (valores que só aparecem na árvore), `gcd(15,10)` chama `gcd(10,5)`, porque 15 % 10 = 5, e este chama `gcd(5,0)`, que retorna. No outro programa, `main` chama `g(2)`; nela `y` vale 1, então `g` chama `f(1)`, que chama `g(1)`, e depois chama `g(1)` de novo; em `g(1)`, `y` vale 0 e não há chamadas.

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 151 — Ambientes baseados em pilhas sem procedimentos locais (página 151 do PDF; origem: slide 22 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Considere a função g() no exemplo 2.
- Cada registro de ativação de g() tem exatamente a mesma forma.
  - O parâmetro m e a variável local y estão sempre exatamente na mesma posição relativa no registro de ativação.
- Se essas distâncias forem denominadas mDeslocamento e yDeslocamento, durante qualquer ativação de g() teremos:
- Tanto m quanto y podem ser acessados com base em seus deslocamentos fixos a partir de fp.

**Código exibido no slide:**

```c
void g(int m) {
  int y = m-1;
  if (y > 0) {
    f(y);
    x--;
    g(y);
  }
}
```

**Explicação didática:** Como os campos `m` e `y` ocupam posições relativas fixas no registro de `g`, o exemplo os localiza por deslocamentos a partir de `fp`.

### Elemento visual

**Classificação:** o diagrama e o trecho de código destacado são didaticamente relevantes; o código está transcrito na seção acima.

![Deslocamentos no registro de g](imagens_05/slide_22_img_00.png)

**Descrição observável:** O quadro contém `m`, vinculação de controle, endereço de retorno e `y`. `fp` aponta para a região entre `m` e a vinculação de controle; setas identificam `mDeslocamento` e `yDeslocamento`.

**Interpretação didática:** O exemplo mostra como localizar o parâmetro e a variável local a partir de `fp` usando deslocamentos fixos.

---

## Slide 152 — Ambientes baseados em pilhas sem procedimentos locais (página 152 do PDF)

### Conteúdo em palavras

**Texto do slide:**

- Exemplo:
  - Assumindo:
    - 2 bytes para inteiros.
    - 4 bytes para endereços.
    - 1 byte para caracteres.
    - 8 bytes para ponto flutuante.
  - Um acesso de `a[i]` requer a computação do endereço:
    - `(-24+2*i) (fp)`
  - O fator 2 no produto `2*i` é o fator de escala.

**Código exibido no slide:**

```c
void f(int x, char c) {
  int a[10];
  double y;
  ...
}
```

**Fórmula exibida:** `endereço(a[i]) = base(a) + i × sizeof(a[0])`.

**Explicação didática:** o exemplo declara os tamanhos usados no cálculo e mostra deslocamentos relativos a `fp`. Para o vetor `a`, o endereço do elemento depende da base do vetor, do índice e de `sizeof(a[0])`; com inteiros de 2 bytes, o deslocamento de `a[i]` a partir de `fp` é `−24 + 2×i`.

### Elemento visual

**Classificação:** o diagrama, a tabela e a fórmula são didaticamente relevantes.

![Quadro de ativação](imagens_A2/slide_152_img_1.png)
![Tabela de deslocamentos](imagens_A2/slide_152_img_2.png)
![Fórmula do endereço de a[i]](imagens_A2/slide_152_img_3.png)

**Descrição observável:** o quadro organiza `x`, `c`, vinculação de controle, endereço de retorno, elementos de `a[9]` a `a[0]` e `y`, com `fp` apontando para a fronteira entre vinculação de controle e endereço de retorno; setas marcam o deslocamento de `x`, de `c`, de `a` e de `y`. A tabela mostra `x: +5`, `c: +4`, `a: −24` e `y: −32`. A fórmula aparece num quadro na parte de baixo do slide.

**Interpretação didática:** a figura liga os tipos e tamanhos assumidos aos deslocamentos no quadro e ao cálculo do endereço de um elemento do vetor.

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 153 — Ambientes baseados em pilhas sem procedimentos locais (página 153 do PDF; origem: slide 24 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- A sequência de ativação é composta pelos passos a seguir.
  - Quando um procedimento for ativado:
    - Compute os argumentos e os armazene nas posições corretas no novo registro de ativação do procedimento.
    - Armazene (coloque na pilha) o fp e a vinculação de controle no novo registro de ativação.
    - Modifique o fp para que ele aponte para o começo do novo registro de ativação.
    - Armazene o endereço de retorno no novo registro de ativação.
    - Efetue um salto para o código do procedimento ativado.
  - Ao encerrar um procedimento:
    - Copie o fp no sp.
    - Carregue a vinculação de controle no fp.
    - Efetue um salto para o endereço de retorno.
    - Altere o sp para retirar da pilha os argumentos.
- A ordem e o local de armazenamento dos dados dependem da convenção de chamada da arquitetura-alvo.

**Explicação didática:** O quadro enumera operações de chamada e retorno e ressalta que sua ordem e localização dependem da convenção de chamada da máquina-alvo.

---

## Slide 154 — Ambientes baseados em pilhas com procedimentos locais (página 154 do PDF; origem: slide 25 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 155 — Ambientes baseados em pilhas com procedimentos locais (página 155 do PDF; origem: slide 26 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Considere o código em Pascal.
- Durante a ativação de q o ambiente de execução ficaria:

**Código exibido no slide:**

```pascal
program nonLocalRef;
procedure p;
  var n: integer;
  procedure q;
  begin
  (* n eh nao local e nao global *)
  end;
  procedure r(n: integer);
  begin
    q;
  end;
begin (* p *)
  n := 1;
  r (2);
end; (* p *)
begin (* main *)
  p;
end.
```

**Explicação didática:** O código Pascal declara `q` aninhado em `p` e uma chamada a `q` dentro de `r`. No estado desenhado, `p` contém `n: 1` e `r` contém `n: 2`; a questão do acesso léxico é explicada no slide seguinte.

### Elemento visual

**Classificação:** o diagrama e o trecho de código destacado são didaticamente relevantes; o código está transcrito na seção acima.

![Código Pascal e pilha de ativações](imagens_05/slide_26_img_03.png)

**Descrição observável:** O código Pascal declara `q` dentro de `p` e `r` também dentro de `p`. O quadro desenhado contém `main`, `p` com `n: 1`, `r` com `n: 2` e `q`; setas de vinculação de controle acompanham a sequência de chamadas, e `fp`/`sp` apontam para a ativação de `q`.

**Interpretação didática:** O exemplo coloca lado a lado a estrutura léxica do código e a ordem dinâmica de chamadas mostrada pela pilha.

---

## Slide 156 — Ambientes baseados em pilhas com procedimentos locais (página 156 do PDF; origem: slide 27 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Com base na regra de escopo estático padrão, qualquer menção a n dentro de q deve se referir à variável inteira local n de p.
- Nessa implementação as tabelas de símbolos locais para cada procedimento devem ser preservadas durante a execução para permitir que um identificador seja encontrado em cada registro de ativação.
- A solução para esse problema é acrescentar uma informação adicional de controle denominada vinculação de acesso para cada registro de ativação.
  - Similar à vinculação de controle, exceto que aponta para o registro de ativação que representa o ambiente de definição do procedimento, em vez do ambiente de ativação.
  - Por essa razão ela é por vezes denominada vinculação estática.

**Explicação didática:** A vinculação de controle acompanha quem chamou o procedimento; a vinculação de acesso aponta para o registro que representa o ambiente de definição. A informação adicional permite localizar `n` de `p` a partir de `q` sob escopo estático.

### Elemento visual

**Classificação:** didaticamente relevante.

![Pilha com vinculações de acesso](imagens_05/slide_27_img_00.png)

**Descrição observável:** Além das vinculações de controle, os quadros de `p`, `r` e `q` mostram vinculações de acesso. As setas de acesso conectam os registros relacionados ao ambiente de definição; a pilha mantém também `fp` e `sp`.

**Interpretação didática:** A ligação de acesso representa o ambiente léxico do procedimento; a ligação de controle continua representando a chamada anterior.

---

## Slide 157 — Memória dinâmica (página 157 do PDF; origem: slide 28 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 158 — Ambientes de execução totalmente dinâmicos (página 158 do PDF; origem: slide 29 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 159 — Ambientes de execução totalmente dinâmicos (página 159 do PDF; origem: slide 30 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Os ambientes de execução baseados em pilhas são as formas mais comuns de ambientes entre as linguagens imperativas padrão, como C, Pascal e Ada.
- No entanto eles possuem limitações.
- Em uma linguagem em que a referência a uma variável local em um procedimento pode ser retornada para o ativador, implícita ou explicitamente, um ambiente baseado em pilhas resultará em uma referência inválida para um objeto cuja duração de armazenamento terminou.

**Explicação didática:** Uma referência a variável local que sobrevive ao retorno pode apontar para um objeto cuja duração de armazenamento terminou. O slide apresenta isso como limitação do ambiente baseado em pilhas.

---

## Slide 160 — Ambientes de execução totalmente dinâmicos (página 160 do PDF; origem: slide 31 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Exemplo: Uma atribuição addr=proc() leva addr a indicar um ponto desprotegido na pilha de ativação.
- A linguagem C considera esse programa como errôneo, mas nenhum compilador gera uma mensagem de erro.
  - Alguns compiladores emitem aviso.
  - A semântica de C se fundamenta no ambiente baseado em pilhas.
- Existem linguagens que não possuem este tipo de restrição.
  - Por exemplo: LISP e ML.
- Para essa classe de linguagens devem ser utilizados ambientes totalmente dinâmicos.
  - Retiram os registros de ativação apenas quando todas as referências a eles tiverem desaparecido.
  - São significativamente mais complicados do que um ambiente baseado em pilhas.
    - Requerem o acompanhamento das referências durante a execução e a capacidade de encontrar e liberar áreas inacessíveis de memória em instantes arbitrários durante a execução (coleta de lixo).

**Código exibido no slide:**

```c
int *proc(void) {
  int x;
  return &x;
}
```

**Explicação didática:** O código retorna o endereço da variável local `x`. O texto contrapõe esse caso a linguagens que mantêm registros de ativação enquanto houver referências e precisam identificar áreas inacessíveis para coleta de lixo.

### Elemento visual

**Classificação:** didaticamente relevante; o slide destaca o código transcrito acima como exemplo.

---

## Slide 161 — Memória dinâmica em linguagens orientadas a objetos (página 161 do PDF; origem: slide 32 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 162 — Memória dinâmica em linguagens orientadas a objetos (página 162 do PDF; origem: slide 33 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Em linguagens orientadas a objetos um objeto na memória pode ser visto como um cruzamento entre uma estrutura de registros tradicional e um registro de ativação, em que as variáveis de instâncias são os campos do registro.
- Uma forma de implementação é preservar uma descrição completa da estrutura de classes na memória, com a herança mantida por ponteiros de superclasses, e todos os ponteiros de métodos preservados como campos na estrutura de classes.
  - Grafo de heranças.
- Cada objeto preserva um ponteiro para sua classe de definição, por meio do qual todos os métodos são identificados.
  - Os ponteiros de métodos são gravados apenas uma vez, e não são copiados na memória para cada objeto.
- Esse mecanismo também implementa herança e vinculação dinâmica, pois os métodos são encontrados por uma busca pela hierarquia de classes.

**Explicação didática:** O slide descreve uma implementação em que objetos guardam uma referência à classe, enquanto a estrutura de classes guarda a relação de herança e os ponteiros de métodos. A busca de métodos pela hierarquia é associada à herança e à vinculação dinâmica.

---

## Slide 163 — Gerenciamento de heap (página 163 do PDF; origem: slide 34 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 164 — Gerenciamento de heap (página 164 do PDF; origem: slide 35 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Na maioria das linguagens mesmo um ambiente baseado em pilhas requer recursos dinâmicos para tratar a alocação e a liberação de ponteiros.
- A estrutura de dados que manipula essa alocação é denominada heap.
- Um heap tem duas operações associadas:
  - Alocar  Recebe um parâmetro de tamanho e retorna um ponteiro para um bloco de memória de tamanho correto.
  - Liberar  Recebe um ponteiro para um bloco de memória alocado e o marca como livre.
- Essas operações existem com nomes distintos em muitas linguagens.
  - Pascal: new e dispose.
  - C++: new e delete.
  - C: tem diversas versões, mas as básicas são malloc e free.

**Explicação didática:** O heap oferece operações de alocação e liberação de blocos; os nomes variam entre linguagens. O slide lista `new`/`dispose`, `new`/`delete` e `malloc`/`free`.

---

## Slide 165 — Mecanismos para passagem de parâmetros (página 165 do PDF; origem: slide 36 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 166 — Mecanismos para passagem de parâmetros (página 166 do PDF; origem: slide 37 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Em uma ativação de parâmetros, esses parâmetros correspondem a pontos no registro de ativação, que são preenchidos ativador, antes de saltar para o código do procedimento ativado.
- Para o procedimento ativado um parâmetro representa um valor que serve apenas para estabelecer um ponto no registro de ativação, onde o código pode encontrar seu valor final.
- O processo de construção desses valores recebe o nome de amarração entre os parâmetros e argumentos.
- A interpretação dos valores dos argumentos depende dos mecanismos de passagem de parâmetros.

**Explicação didática:** Os argumentos fornecem valores associados às posições dos parâmetros no registro de ativação. A amarração entre argumentos e parâmetros depende do mecanismo de passagem escolhido.

---

## Slide 167 — Mecanismos para passagem de parâmetros (página 167 do PDF; origem: slide 38 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Os mecanismos de passagem de parâmetros mais comuns são:
  - Passagem por valor.
  - Passagem por referência.
  - Passagem por valor-resultado.
  - Passagem por nome.
- Uma questão importante é a ordem de avaliação dos argumentos.
- Na maioria das situações, essa ordem não é importante, mas existem linguagens que permitem que argumentos sejam acrescentados às ativações, provocando efeitos colaterais.
- Por exemplo, a chamada f(++x,x) em C.
  - Diferentes ordens de avaliação geram resultados diferentes.

**Explicação didática:** A lista apresenta quatro mecanismos de passagem e destaca que a ordem de avaliação dos argumentos pode afetar o exemplo `f(++x, x)`. O slide não fornece um resultado específico para essa chamada.

---

## Slide 168 — Passagem por valor (página 168 do PDF; origem: slide 39 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 169 — Passagem por valor (página 169 do PDF; origem: slide 40 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Os argumentos são expressões avaliadas durante a ativação, e seus valores são os valores dos parâmetros durante a execução do procedimento.
  - É o único mecanismo de passagem de parâmetros em C e é o mecanismo básico em Pascal e em Ada.
- A passagem por valor pode ser interpretada como a substituição de todos os parâmetros no corpo de um procedimento pelos valores dos argumentos.
  - Em Ada esses parâmetros não podem receber atribuições nem ser usados como variáveis locais.
  - Em C e em Pascal os parâmetros de valores são vistos essencialmente como variáveis locais com valores iniciais, que podem ser usadas como variáveis ordinárias.
    - Mas as alterações de seus valores não provocam alterações não locais.

**Explicação didática:** Na passagem por valor, o procedimento recebe valores dos argumentos. O slide distingue as regras citadas para Ada das descritas para C e Pascal e ressalta que mudanças nos parâmetros não alteram os argumentos no chamador.

---

## Slide 170 — Passagem por valor (página 170 do PDF; origem: slide 41 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- A passagem por valor é facilmente implementada e não exige esforço especial por parte do compilador.

**Explicação didática:** O slide registra uma propriedade de implementação da passagem por valor: ela é simples para o compilador.

---

## Slide 171 — Passagem por referência (página 171 do PDF; origem: slide 42 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 172 — Passagem por referência (página 172 do PDF; origem: slide 43 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Os argumentos devem ser variáveis com localizações alocadas.
- A passagem por referência passa a localização da variável, e o parâmetro se torna um nome substituto para o argumento.
- Qualquer alteração no parâmetro ocorre também no argumento.
  - Em FORTRAN77 a passagem por referência é o único mecanismo de passagem de parâmetros.
  - Em Pascal a passagem por referência é efetuada com o uso da palavra-chave var.
  - Em C++ a passagem por referência é feita com o uso do símbolo especial & na declaração do parâmetro.

**Explicação didática:** Na passagem por referência, o parâmetro dá acesso à localização do argumento. Por isso, alterações feitas por meio do parâmetro também aparecem no argumento.

---

## Slide 173 — Passagem por referência (página 173 do PDF; origem: slide 44 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- A passagem por referência exige que o compilador:
  - Compute o endereço do argumento, o qual é armazenado no registro de ativação corrente.
  - Transforme acessos locais a um parâmetro de referência em acessos indiretos.

**Explicação didática:** Para implementar passagem por referência, o compilador guarda o endereço do argumento e gera acessos indiretos quando o procedimento usa o parâmetro.

---

## Slide 174 — Passagem por valor-resultado (página 174 do PDF; origem: slide 45 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 175 — Passagem por valor-resultado (página 175 do PDF; origem: slide 46 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Proporciona resultado similar à passagem por referência, exceto que não é criado um nome substituto.
- O valor do argumento é copiado e usado no procedimento, e o valor final do parâmetro é copiado de volta no local do argumento quando o procedimento é encerrado.
- O registro de ativação não pode ser liberado pelo ativado, pois os valores copiados devem estar disponíveis para o ativador.

**Explicação didática:** A passagem por valor-resultado copia o valor para o procedimento e copia o resultado de volta ao encerrar. O registro precisa permanecer disponível até essa cópia de retorno.

---

## Slide 176 — Passagem por nome (página 176 do PDF; origem: slide 47 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 177 — Passagem por nome (página 177 do PDF; origem: slide 48 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Ele também recebe o nome de avaliação atrasada, pois a ideia da passagem por nome é que o argumento não é avaliado antes de seu uso no programa ativado.
- O nome do argumento, ou sua representação textual no ponto de ativação, substitui o nome do parâmetro correspondente.
- Exemplo: no código, se uma ativação como proc(a[i]) for efetuada, o efeito é a avaliação de ++(a[i]).

**Código exibido no slide:**

```c
void proc(int x) {
  ++x;
}
```

**Explicação didática:** Na passagem por nome, a representação do argumento é avaliada quando usada, conforme a explicação do slide. No exemplo, substituir `x` por `a[i]` transforma `++x` em `++(a[i])`.

### Elemento visual

**Classificação:** didaticamente relevante; o slide destaca o código transcrito acima como exemplo.

---

## Slide 178 — Ambiente de execução para a linguagem TINY (página 178 do PDF; origem: slide 49 de Compiladores 05)

### Conteúdo em palavras

O slide apresenta apenas o título visível, que marca a transição para o tema indicado.

### Elemento visual

**Visual decorativo:** bloco azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

---

## Slide 179 — Ambiente de execução para a linguagem TINY (página 179 do PDF; origem: slide 50 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- O ambiente requerido por TINY é extremamente simples.
- TINY não tem procedimentos e todas as suas variáveis são globais, assim não existe necessidade de uma pilha de registros de ativação.
- O único armazenamento necessário é dos temporários durante a avaliação de expressões.

**Explicação didática:** O ambiente TINY não precisa de registros de ativação porque, segundo o slide, a linguagem não tem procedimentos e suas variáveis são globais. O armazenamento temporário fica restrito à avaliação de expressões.

---

## Slide 180 — Ambiente de execução para a linguagem TINY (página 180 do PDF; origem: slide 51 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- Um esquema simples para um ambiente TINY é colocar as variáveis em endereços absolutos no final da memória do programa, e alocar a pilha temporária no início da memória.
- Dado um programa que utilizou quatro variáveis x, y, z e w, essas variáveis obteriam os endereços absolutos de 0 a 3 no final da memória.
- Em um ponto da execução onde três temporários são armazenados, o ambiente de execução ficaria como na imagem.

**Explicação didática:** O desenho coloca variáveis em endereços 0 a 3 no final da memória e temporários no início. A área livre separa as duas regiões no estado ilustrado.

### Elemento visual

**Classificação:** didaticamente relevante.

![Memória do ambiente TINY](imagens_05/slide_51_img_00.png)

**Descrição observável:** No topo, `início da memória`, aparecem `temp1`, `temp2` e `temp3`, seguidos da região livre. Na base, `final da memória`, aparecem `w`, `z`, `y` e `x` nos endereços 3, 2, 1 e 0; uma seta marca o início da pilha temporária.

**Interpretação didática:** O esquema reserva uma região para temporários e outra para variáveis, com memória livre entre elas no estado ilustrado.

---

## Slide 181 — Ambiente de execução para a linguagem TINY (página 181 do PDF; origem: slide 52 de Compiladores 05)

### Conteúdo em palavras

**Texto do slide:**

- É interessante utilizar registradores de controle para apontar para o final e/ou início da memória.
  - Os endereços das variáveis são utilizados como deslocamentos.
  - Os registradores são utilizados como base do deslocamento.
- Também seria possível usar a pilha do processador como pilha temporária.
- A tabela de símbolos no compilador TINY precisa manter os endereços das variáveis na memória.
  - Esta informação é inserida e recuperada pelas funções já estudadas:

```c
void st_insert(char * name, int lineno, int loc);
int st_lookup(char * name);
```

**Explicação didática:** Os endereços das variáveis podem funcionar como deslocamentos a partir de registradores-base. A tabela de símbolos guarda a localização usada pelo gerador de código.

### Elemento visual

**Classificação:** didaticamente relevante; o slide destaca os protótipos de `st_insert` e `st_lookup` como exemplo de consulta e registro de endereços.

---

## Slide 182 — Compiladores: Geração de código (página 182 do PDF; origem: slide 1 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide apresenta o tema “Geração de código” dentro da disciplina “Compiladores”.

**Explicação didática:** esta é a abertura da sequência dedicada à etapa do compilador que produz código para a máquina-alvo.

### Elemento visual

**Classificação:** didaticamente relevante como contextualização.

**Descrição observável:** fotografia retangular de algarismos binários verdes (`0` e `1`) sobre fundo escuro.

**Interpretação didática:** a imagem evoca uma representação binária de código, em consonância com o tema. Ela não mostra a saída de um programa específico nem um algoritmo de geração.

![Algarismos binários usados na capa](imagens_06/slide_01_codigo-binario.jpg)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 183 — Geração de código (página 183 do PDF; origem: slide 2 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** a geração de código depende das características da linguagem-fonte e de informações detalhadas sobre a arquitetura-alvo, a estrutura do ambiente de execução e o sistema operacional da máquina-alvo. A fase também envolve tentativas de otimizar a velocidade e/ou o tamanho do código-alvo. Por sua complexidade, costuma ser dividida em várias passadas, que usam estruturas de dados intermediárias e frequentemente alguma forma de código intermediário.

**Explicação didática:** a fase final depende de detalhes concretos do destino e pode envolver mais de uma transformação. O código intermediário funciona como uma forma de passagem entre o programa analisado e o código-alvo.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 184 — Código intermediário e estruturas de dados para geração de código (página 184 do PDF; origem: slide 3 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide introduz a seção “Código intermediário e estruturas de dados para geração de código”, sem desenvolver ainda um conceito.

**Explicação didática:** funciona como transição para a representação usada entre a árvore sintática e o código-alvo.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 185 — Código intermediário e estruturas de dados para geração de código (página 185 do PDF; origem: slide 4 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** uma estrutura de dados que representa o programa-fonte durante a tradução é uma **representação intermediária**, ou **IR**. A árvore sintática abstrata pode servir à geração de código, mas não se parece com o código-alvo. O programador do compilador deve gerar, a partir dela, uma nova representação que se aproxime mais do alvo e depois gerar o código-alvo a partir dessa nova forma. Essa representação semelhante ao alvo é chamada **código intermediário** e também pode facilitar o redirecionamento do compilador para outros alvos.

**Explicação didática:** o slide distingue a IR em sentido amplo da forma de código intermediário mais próxima do alvo. A sequência apresentada é: árvore sintática → representação intermediária adequada ao alvo → código-alvo.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 186 — Código de três endereços (página 186 do PDF; origem: slide 5 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide anuncia a seção “Código de três endereços”, sem apresentar ainda uma definição.

**Explicação didática:** é uma transição para uma forma de código intermediário que será exemplificada nos slides seguintes.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 187 — Código de três endereços (página 187 do PDF; origem: slide 6 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** a forma mais básica de uma instrução de código de três endereços é:

```text
x = y op z
```

Ela aplica o operador `op` aos valores de `y` e `z` e atribui o resultado a `x`. O nome da representação vem dessa forma. Em geral, `x`, `y` e `z` representam endereços de memória; `y` e `z` também podem representar constantes ou literais sem endereço durante a execução.

**Explicação didática:** uma operação binária fica isolada em uma instrução: dois operandos entram, e o resultado é guardado em um destino. A expressão “três endereços” refere-se às três posições nomeadas por `x`, `y` e `z`; o slide ressalva que nem todos precisam corresponder a endereços efetivamente alocados.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 188 — Código de três endereços (página 188 do PDF; origem: slide 7 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** para a expressão aritmética `2*a+(b-3)`, o slide mostra a árvore sintática e o código correspondente:

```text
t1 = 2 * a
t2 = b - 3
t3 = t1 + t2
```

**Explicação didática:** a árvore agrupa primeiro `2*a` e `b-3`, e depois soma os dois resultados. Cada operação interna da árvore recebe um temporário; a última instrução combina os dois resultados parciais.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** árvore com raiz `+`; o ramo esquerdo é `*` com folhas `2` e `a`; o ramo direito é `-` com folhas `b` e `3`. Abaixo aparece a sequência de três instruções com `t1`, `t2` e `t3`.

**Interpretação didática:** a árvore determina a ordem das operações e os temporários materializam os resultados dos nós internos.

```mermaid
flowchart TD
  add["+"] --> mul["*"]
  add --> sub["-"]
  mul --> two["2"]
  mul --> a["a"]
  sub --> b["b"]
  sub --> three["3"]
```

![Árvore sintática da expressão e código correspondente](imagens_06/slide_07_arvore-sintatica.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 189 — Código de três endereços (página 189 do PDF; origem: slide 8 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o compilador precisa criar nomes para temporários, que correspondem a nós internos da árvore sintática. O código de três endereços não determina onde eles serão alocados: em geral vão para registradores, mas também podem ficar na memória ou ser eliminados por otimizações. A forma binária apresentada não basta para todas as características de uma linguagem; operadores unários, como a negação, exigem uma variação com apenas dois endereços, exemplificada por `t2 = -t1`.

**Explicação didática:** temporários são nomes de valores intermediários, mas sua localização física fica para a geração do código-alvo. A instrução de negação tem um único operando de entrada e um destino, por isso não ocupa a forma `x = y op z` com dois operandos.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 190 — Código de três endereços (página 190 do PDF; origem: slide 9 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide compara um programa em TINY com sua tradução para código de três endereços. O programa lê `x`, testa se `x` é positivo, inicializa `fact`, repete a multiplicação por `x` e a redução de `x` até `x = 0`, escreve `fact` e termina.

```text
read x;
if 0 < x then
  fact := 1;
  repeat
    fact := fact * x;
    x:=x-1
  until x = 0;
  write fact
end
```

A tradução apresentada é:

```text
read x
t1 = x > 0
if_false t1 goto L1
fact = 1
label L2
t2 = fact * x
fact = t2
t3 = x – 1
x = t3
t4 = x == 0
if_false t4 goto L2
write fact
label L1
halt
```

**Explicação didática:** o teste inicial vira uma condição e um salto para `L1` quando falso. O corpo do laço começa em `L2`; o teste de término é convertido em `if_false ... goto L2`, que volta ao corpo enquanto `x == 0` ainda não for verdadeiro. `L1` marca o ponto após o `if` e `halt` encerra o programa.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** duas colunas coloridas mostram o programa TINY à esquerda e as instruções geradas à direita. Setas vermelhas conectam o teste `if` ao salto para `L1` e ao fim do bloco; setas verdes conectam `repeat` ao rótulo `L2` e o teste `until` ao salto de retorno.

**Interpretação didática:** as cores e setas relacionam os limites dos comandos de controle na linguagem-fonte aos rótulos e saltos do código intermediário.

![Tradução do programa TINY e correspondência dos saltos](imagens_06/slide_09_traducao-tiny.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 191 — Estruturas de dados para a implementação do código de três endereços (página 191 do PDF; origem: slide 10 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide introduz a seção sobre estruturas de dados para implementar código de três endereços.

**Explicação didática:** funciona como transição entre a forma textual das instruções e as estruturas que podem armazená-las internamente.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 192 — Estruturas de dados para a implementação do código de três endereços (página 192 do PDF; origem: slide 11 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o código de três endereços normalmente não é implementado como texto. Cada instrução é armazenada como um registro com vários campos; a sequência de instruções pode ser uma matriz ou uma lista ligada, guardada na memória ou gravada e lida de arquivos temporários.

**Explicação didática:** a escrita textual facilita a leitura do exemplo, enquanto a representação por registros permite que o compilador acesse operação e operandos como campos estruturados. A sequência pode ser mantida em memória ou externalizada em arquivo.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 193 — Estruturas de dados para a implementação do código de três endereços (página 193 do PDF)

### Conteúdo em palavras

**Informação explícita:** para implementação do código de três endereços são necessários quatro campos, conhecidos como **quádrupla**: um para a operação e três para os endereços. Exemplo de quádruplas, com o código de três endereços correspondente impresso ao lado, linha a linha:

| Quádrupla | Código de três endereços ao lado |
|---|---|
| `(rd,x,_,_)` | `read x` |
| `(gt,x,0,t1)` | `t1 = x > 0` |
| `(if_f,t1,L1,_)` | `if_false t1 goto L1` |
| `(asn,1,fact,_)` | `fact = 1` |
| `(lab,L2,_,_)` | `label L2` |
| `(mul,fact,x,t2)` | `t2 = fact * x` |
| `(asn,t2,fact,_)` | `fact = t2` |
| `(sub,x,1,t3)` | `t3 = x – 1` |
| `(asn,t3,x,_)` | `x = t3` |
| `(eq,x,0,t4)` | `t4 = x == 0` |
| `(if_f,t4,L2,_)` | `if_false t4 goto L2` |
| `(wri,fact,_,_)` | `write fact` |
| `(lab,L1,_,_)` | `label L1` |
| `(halt,_,_,_)` | `halt` |

**Explicação didática:** cada quádrupla reserva sempre os mesmos lugares, mesmo quando a operação não usa todos os operandos; o caractere `_` marca o campo que não recebe valor nessa instrução, e rótulos também aparecem como operações (`lab`). A coluna da direita é o mesmo código de três endereços do programa de fatorial do slide 190, o que permite ler cada quádrupla ao lado da instrução que ela representa.

### Elemento visual

**Classificação:** relevância visual incerta para as cores.

**Descrição observável:** a coluna da direita é colorida por grupos: `read x` em azul; `t1 = x > 0` e `if_false t1 goto L1` em vermelho; `fact = 1` em verde-oliva; `label L2` em verde; `t2 = fact * x` e `fact = t2` em amarelo; `t3 = x – 1` e `x = t3` em roxo; `t4 = x == 0` e `if_false t4 goto L2` em verde; `write fact` em azul-claro; `label L1` em vermelho; `halt` em preto.

**Interpretação didática:** as cores parecem agrupar instruções ligadas entre si (por exemplo, o teste e o salto condicional que o usa), mas o slide não explica o critério; a leitura fica como hipótese.

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 194 — Estruturas de dados para a implementação do código de três endereços (página 194 do PDF; origem: slide 13 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide mostra uma implementação em C das quádruplas. `OpKind` enumera operações como `rd`, `gt`, `if_f`, `asn`, `lab`, `mul`, `sub`, `eq`, `wri` e `halt`. `AddrKind` diferencia `Empty`, `IntConst` e `String`. `Address` guarda o tipo e, por união, um inteiro ou um ponteiro para nome. `Quad` contém a operação e três endereços.

```c
typedef enum {
  rd,gt,if_f,asn,lab,mul,sub,eq,wri,halt,. . .
} OpKind;
typedef enum {
  Empty,IntConst,String
} AddrKind;
typedef struct {
  AddrKind kind;
  union {
    int val;
    char *name;
  } contents;
} Address;
typedef struct {
  OpKind op;
  Address addr1, addr2, addr3;
} Quad;
```

**Explicação didática:** a união permite que um endereço armazene representações de tipos diferentes, escolhidas pelo campo `kind`. O registro `Quad` mantém a operação separada dos três operandos.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 195 — Técnicas básicas para geração de código (página 195 do PDF; origem: slide 14 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide apresenta o título “Técnicas básicas para geração de código”, sem desenvolver uma técnica nesta página.

**Explicação didática:** é uma transição para os exemplos de geração de código tratados como atributos e, depois, como uma passada sobre código intermediário.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 196 — Código intermediário ou código-alvo como atributo sintetizado (página 196 do PDF; origem: slide 15 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide introduz o tema “Código intermediário ou código-alvo como atributo sintetizado”.

**Explicação didática:** prepara a apresentação de uma gramática em que os nós recebem atributos com nomes e trechos de código calculados a partir dos filhos.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 197 — Código intermediário ou código-alvo como atributo sintetizado (página 197 do PDF; origem: slide 16 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** a geração de código intermediário pode ser vista como computação de atributos. O exemplo usa uma gramática para um subconjunto de expressões com soma (`+`) e atribuição (`=`):

```text
exp → id = exp | aexp
aexp → aexp + fator | fator
fator → ( exp ) | num | id
```

**Explicação didática:** a gramática reconhece atribuições, somas, subexpressões entre parênteses, números e identificadores. A próxima etapa associa a cada parte atributos usados para formar o nome temporário do resultado e o texto de código correspondente.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 198 — Código intermediário ou código-alvo como atributo sintetizado (página 198 do PDF; origem: slide 17 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** a tabela associa produções gramaticais a regras semânticas. `tacode` é o atributo de código; `++` concatena cadeias inserindo uma quebra de linha; `||` concatena cadeias com espaços; `name` guarda o nome temporário do cálculo; `newtemp()` cria um novo nome temporário.

| Regra gramatical | Regras semânticas |
|---|---|
| `exp1 → id = exp2` | `exp1.name = exp2.name`<br>`exp1.tacode = exp2.tacode ++ id.strval \|\| "=" \|\| exp2.name` |
| `exp → aexp` | `exp.name = aexp.name`<br>`exp.tacode = aexp.tacode` |
| `aexp1 → aexp2 + fator` | `aexp1.name = newtemp()`<br>`aexp1.tacode = aexp2.tacode ++ fator.tacode ++ aexp1.name \|\| "=" \|\| aexp2.name \|\| "+" \|\| fator.name` |
| `aexp → fator` | `aexp.name = fator.name`<br>`aexp.tacode = fator.tacode` |
| `fator → ( exp )` | `fator.name = exp.name`<br>`fator.tacode = exp.tacode` |
| `fator → num` | `fator.name = num.strval`<br>`fator.tacode = ""` |
| `fator → id` | `fator.name = id.strval`<br>`fator.tacode = ""` |

O exemplo a resolver é `(x=x+3)+4`.

**Explicação didática:** para uma soma, a regra cria um temporário e concatena primeiro os códigos já produzidos pelos operandos; em seguida acrescenta a instrução que calcula a soma. Parênteses e produções unitárias apenas propagam os atributos do filho.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** tabela em duas colunas, “Regra Gramatical” e “Regras Semânticas”, com sete produções e suas fórmulas de atributos.

**Interpretação didática:** a tabela explicita como a estrutura gramatical conduz a construção incremental de nomes de resultado e do código associado.

![Tabela de regras semânticas do slide](imagens_06/slide_17_regras-semanticas.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 199 — Código intermediário ou código-alvo como atributo sintetizado (página 199 do PDF; origem: slide 18 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** para `(x=x+3)+4`, o código resultante é:

```text
T1 = x + 3
x = T1
T2 = T1 + 4
```

**Explicação didática:** o nó interno `x+3` recebe o temporário `T1`; a atribuição usa esse resultado em `x = T1`; por fim, a soma externa combina `T1` com `4` e cria `T2`. O diagrama também mostra atributos `name` e `tacode` sendo sintetizados ao longo da árvore.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** árvore com raiz `+`; seu ramo esquerdo é a atribuição `=` de `x` ao resultado de `x+3`, e o ramo direito é `4`. Anotações verdes junto aos nós mostram `name` e `tacode`; à direita aparece a tabela semântica do slide anterior.

**Interpretação didática:** a árvore permite acompanhar de baixo para cima como os nomes e os trechos de código dos filhos são combinados até chegar ao resultado completo.

```mermaid
flowchart TD
  root["+"] --> assign["="]
  root --> four["4"]
  assign --> lhs["x"]
  assign --> add["+"]
  add --> rhsx["x"]
  add --> three["3"]
```

![Árvore e anotações de atributos do slide](imagens_06/slide_18_arvore-atributos.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 200 — Código intermediário ou código-alvo como atributo sintetizado (página 200 do PDF; origem: slide 19 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** gerar código como um único atributo de cadeia sintetizado é útil como modelo, mas pouco prático porque copia muitas cadeias e desperdiça memória. Em geral, é melhor gerar pequenos trechos conforme o processamento avança e gravá-los em arquivo ou estrutura de dados. A geração também depende bastante de atributos herdados, o que torna as gramáticas de atributos mais complicadas. O material então considera técnicas mais diretas.

**Explicação didática:** a tabela anterior serve para ilustrar a relação entre gramática e código, mas acumular o programa inteiro em cadeias sucessivamente copiadas pode ser ineficiente. O slide aponta a emissão incremental como alternativa.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 201 — Geração de código-alvo a partir de código intermediário (página 201 do PDF; origem: slide 20 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide introduz a seção sobre gerar código-alvo a partir de código intermediário.

**Explicação didática:** a próxima etapa considera a passada final que transforma a representação intermediária em instruções da máquina escolhida.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 202 — Geração de código-alvo a partir de código intermediário (página 202 do PDF; origem: slide 21 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** se o compilador gerar código intermediário durante a análise sintática ou a partir de uma árvore sintática, deve haver uma passada adicional sobre esse código para produzir o código-alvo final. A passada final determina localizações de variáveis e temporários e inclui o código necessário para manter o ambiente de execução. A alocação de registradores e o acompanhamento do uso deles são questões importantes.

**Explicação didática:** produzir a IR não encerra o trabalho do gerador. Ainda é preciso decidir onde valores vivem na máquina e preservar as estruturas necessárias à execução.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 203 — Geração de código-alvo a partir de código intermediário (página 203 do PDF; origem: slide 22 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** gerar código-alvo a partir de código intermediário normalmente requer uma ou ambas destas técnicas:

- **Expansão de macros:** substituir cada tipo de instrução intermediária por uma sequência equivalente de instruções-alvo.
- **Simulação estática:** simular diretamente os efeitos do código intermediário e gerar o código-alvo que corresponde a esses efeitos.

**Explicação didática:** a expansão associa cada operação intermediária a uma sequência predefinida; a simulação percorre o efeito da representação e emite instruções que o realizam.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 204 — Geração de código para referências e estruturas de dados (página 204 do PDF; origem: slide 23 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide introduz a seção “Geração de código para referências e estruturas de dados”.

**Explicação didática:** a seção passa de expressões simples para cálculos de endereços usados por matrizes, registros e ponteiros.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 205 — Cálculos de endereços (página 205 do PDF; origem: slide 24 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** a página apresenta apenas o título “Cálculos de endereços”.

**Explicação didática:** é uma transição para a discussão de como nomes e índices de variáveis são convertidos em endereços efetivos.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 206 — Cálculos de endereços (página 206 do PDF; origem: slide 25 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** os exemplos anteriores geravam código intermediário a partir de expressões aritméticas simples e atribuições, em que os valores eram constantes ou variáveis simples identificadas pelo nome. Para produzir código-alvo, esses nomes precisam ser substituídos por endereços efetivos, que podem ser registradores, endereços absolutos de memória para globais ou deslocamentos em registros de ativação para locais.

**Explicação didática:** o nome de uma variável basta em uma IR legível, mas a máquina precisa de uma localização concreta. O tipo de localização depende de onde a variável é mantida no programa executável.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 207 — Cálculos de endereços (página 207 do PDF)

### Conteúdo em palavras

**Informação explícita:** há situações que exigem cálculos para localizar o endereço. Esses cálculos devem ser expressos diretamente e ocorrem na indexação de matrizes, nos campos de registros e nas referências de ponteiros. No código de três endereços não existe tanta necessidade de novas operações: as operações aritméticas usuais podem ser usadas para computar endereços. “Mas novas operações podem ser úteis para indicar os modos de endereçamento ‘endereço de’ e ‘indireto’.” O slide usa a notação equivalente da linguagem C, `&` e `*`, para indicar esses modos de endereçamento.

**Explicação didática:** além de carregar ou armazenar um valor pelo nome, a representação intermediária precisa conseguir formar um endereço (`&`, “endereço de”) e acessar o conteúdo apontado por esse endereço (`*`, “indireto”).

### Fonte indicada no material

Atribuição incerta: o slide não aponta uma obra específica, e este deck não tem slide de bibliografia.

---

## Slide 208 — Cálculos de endereços (página 208 do PDF; origem: slide 27 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** para guardar a constante `2` no endereço da variável `x` mais 10 bytes, o exemplo usa:

```text
t1 = &x + 10
*t1 = 2
```

A estrutura de dados da IR precisa representar os novos modos de endereçamento. A quádrupla pode ser estendida com um campo enumerado `AddrMode`, cujos valores possíveis são `None`, `Address` e `Indirect`.

**Explicação didática:** `&x` forma o endereço de `x`; `+ 10` calcula outro endereço; `*t1` acessa indiretamente a posição apontada por `t1` para armazenar `2`.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 209 — Referências de matrizes (página 209 do PDF; origem: slide 28 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide introduz a seção “Referências de matrizes”.

**Explicação didática:** a próxima sequência desenvolve como índices são convertidos em endereços de elementos.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 210 — Referências de matrizes (página 210 do PDF; origem: slide 29 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o exemplo declara `int a[SIZE], i, j;` e usa:

```c
a[i+1] = a[j*2] + 3;
```

Indexar `a` por `i+1` produz o endereço que receberá o valor da atribuição; indexar `a` por `j*2` recupera o valor armazenado no endereço calculado, considerando elementos do tipo `int`. Como os elementos ficam em sequência na memória, cada endereço é calculado a partir do endereço-base de `a` e de um deslocamento linear no índice.

**Explicação didática:** a expressão à esquerda precisa localizar uma posição gravável; a expressão à direita precisa ler um elemento. Nos dois casos, o índice contribui para calcular o deslocamento a partir da base.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** um quadro de código mostra a declaração da matriz e a atribuição `a[i+1] = a[j*2] + 3;`.

**Interpretação didática:** o exemplo coloca lado a lado um acesso usado como destino e outro usado como valor de entrada, que serão traduzidos em operações de endereço.

![Exemplo de referência a elementos de matriz](imagens_06/slide_29_referencia-matriz.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 211 — Referências de matrizes (página 211 do PDF; origem: slide 30 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** para calcular o deslocamento do elemento, o slide apresenta três passos: ajustar o índice se o intervalo não começa em zero; multiplicar o índice ajustado pelo tamanho de cada elemento na memória; somar o deslocamento ao endereço-base. Para `a[i+1]` em C, o endereço indicado é:

```text
&a + (i+1) * sizeof(int)
```

Para um elemento `a[t]` em qualquer linguagem, a fórmula é:

```text
endereço_base(a) + (t – limite_inferior(a)) * tamanho_elemento(a)
```

**Explicação didática:** o índice não é necessariamente um deslocamento em bytes. O limite inferior transforma o índice em uma posição relativa à matriz, e o tamanho do elemento converte essa posição em deslocamento de memória.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 212 — Referências de matrizes (página 212 do PDF; origem: slide 31 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o código de três endereços pode introduzir duas operações: uma para ler o valor de um elemento (`t2 = a[t1]`) e outra para atribuir valor ao elemento (`a[t2] = t1`). Para:

```c
a[i+1] = a[j*2] + 3;
```

o slide apresenta:

```text
t1 = j * 2
t2 = a[t1]
t3 = t2 + 3
t4 = i+1
a[t4] = t3
```

**Explicação didática:** primeiro calcula-se o índice do elemento lido, depois seu valor e a soma com `3`; em seguida calcula-se o índice de destino e armazena-se o resultado nesse elemento.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** o exemplo em C aparece à esquerda e a sequência de cinco instruções intermediárias aparece em um quadro separado à direita.

**Interpretação didática:** o arranjo evidencia a decomposição de uma única atribuição com acessos de matriz em operações menores.

![Exemplo de tradução de referência a matriz](imagens_06/slide_31_traducao-matriz.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 213 — Referências de matrizes (página 213 do PDF; origem: slide 32 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** para a leitura `t2 = a[t1]`, o código pode explicitar os cálculos de endereço:

```text
t3 = t1 * elem_size(a)
t4 = &a + t3
t2 = *t4
```

Para armazenar `t1` em `a[t2]`:

```text
t3 = t2 * elem_size(a)
t4 = &a + t3
*t4 = t1
```

O slide acrescenta que ainda são necessários modos de endereçamento que suportem essas operações e que as contas também podem ser escritas diretamente em código de três endereços.

**Explicação didática:** `elem_size(a)` transforma o índice em deslocamento, `&a` fornece a base e `*t4` faz a leitura ou escrita indireta no endereço calculado.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 214 — Referências de matrizes (página 214 do PDF; origem: slide 33 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide expande completamente `a[i+1] = a[j*2] + 3`:

```text
t1 = j * 2
t2 = t1 * elem_size(a)
t3 = &a + t2
t4 = *t3
t5 = t4 + 3
t6 = i + 1
t7 = t6 * elem_size(a)
t8 = &a + t7
*t8 = t5
```

**Explicação didática:** as primeiras quatro instruções calculam o endereço do elemento-fonte e leem seu valor; `t5` soma `3`; as instruções seguintes calculam o endereço do elemento de destino e gravam nele o resultado.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 215 — Referências de matrizes (página 215 do PDF; origem: slide 34 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** matrizes multidimensionais complicam o cálculo de endereços. O acesso pode ser parcial e resultar em uma matriz de menos dimensões. No exemplo `int a[15][10]`, `a[i]` indexa parcialmente `a` e resulta em uma matriz unidimensional de inteiros. O endereço de uma variável do tipo matriz pode ser calculado aplicando recursivamente as técnicas descritas.

**Explicação didática:** selecionar uma dimensão não precisa produzir imediatamente um inteiro; pode produzir uma submatriz. A localização final pode ser decomposta em cálculos por dimensão.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 216 — Estrutura de registros e referências de ponteiros (página 216 do PDF; origem: slide 35 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção “Estrutura de registros e referências de ponteiros”.

**Explicação didática:** a seção trata de localizar campos de registros e usar ponteiros para acessar esses campos.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 217 — Estrutura de registros e referências de ponteiros (página 217 do PDF; origem: slide 36 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** localizar um campo de registro é semelhante a localizar um elemento de matriz: calcula-se o endereço-base da variável de estrutura, encontra-se o deslocamento do campo nomeado (em geral fixo) e somam-se os dois. O exemplo declara:

```c
typedef struct rec {
  int i;
  char c;
  int j;
} Rec;
...
Rec x;
```

**Explicação didática:** o acesso a um campo exige a base da estrutura e um deslocamento do campo em relação a essa base.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** ao lado da declaração, um esquema de memória mostra os campos `x.i`, `x.c` e `x.j` em posições lineares. A indicação de endereço-base de `x` parte do primeiro campo; setas mostram deslocamentos até `x.c` e `x.j`.

**Interpretação didática:** o desenho relaciona a declaração da estrutura à localização relativa de cada campo. Não fornece tamanhos nem valores numéricos dos deslocamentos.

![Esquema de campos de registro na memória](imagens_06/slide_36_memoria-campos.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 218 — Estrutura de registros e referências de ponteiros (página 218 do PDF; origem: slide 37 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** os campos são alocados linearmente; o deslocamento de cada campo é constante; o primeiro campo (`x.i`) tem deslocamento zero; os deslocamentos dependem dos tamanhos dos tipos de dados na máquina-alvo. O slide introduz `field_offset`, com dois parâmetros: o nome da variável e o nome do campo. `field_offset(x,j)` retorna o deslocamento de `x.j`; a tabela de símbolos pode fornecer essa função.

**Explicação didática:** `field_offset` separa a consulta ao leiaute da estrutura do código de acesso. A função pode encontrar o deslocamento conforme o tipo e a organização definidos para o alvo.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** o esquema repete a estrutura de memória de `x`, destacando os campos e as setas de deslocamento em relação ao endereço-base.

**Interpretação didática:** a repetição associa a função `field_offset` às posições relativas dos campos. O desenho não atribui números aos deslocamentos.

![Esquema de campos e deslocamentos](imagens_06/slide_36_memoria-campos.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 219 — Estrutura de registros e referências de ponteiros (página 219 do PDF; origem: slide 38 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** registros podem ser usados com ponteiros e memória dinâmica para implementar estruturas como listas e árvores. Um ponteiro estabelece um nível adicional de referência indireta.

**Explicação didática:** primeiro pode ser necessário seguir o ponteiro até uma estrutura; depois, calcular o deslocamento do campo dentro dela. Cada uma dessas etapas representa uma indireção ou um acesso relativo adicional.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 220 — Estrutura de registros e referências de ponteiros (página 220 do PDF; origem: slide 39 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** a atribuição C `x.j = x.i;` é traduzida como:

```text
t1 = &x + field_offset(x,j)
t2 = &x + field_offset(x,i)
*t1 = *t2
```

**Explicação didática:** o código calcula os endereços dos dois campos com base em `&x`, lê indiretamente o valor de `x.i` e grava esse valor no endereço de `x.j`.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 221 — Estrutura de registros e referências de ponteiros (página 221 do PDF; origem: slide 40 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** supondo `int *x;` e uma variável inteira `i`, o slide mostra que as atribuições:

```c
*x = i;
i = *x;
```

permanecem como instruções de três endereços:

```text
*x = i
i = *x
```

**Explicação didática:** a notação de código de três endereços já admite acesso indireto, então a leitura ou escrita pelo ponteiro pode ser expressa diretamente com `*`.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 222 — Estrutura de registros e referências de ponteiros (página 222 do PDF; origem: slide 41 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o exemplo declara uma estrutura de nó de árvore e um ponteiro:

```c
typedef struct treeNode {
  int val;
  struct treeNode *lchild, *rchild;
} TreeNode;
...
TreeNode *p;
```

Para `p->lchild = p;` e `p = p->rchild;`, a tradução é:

```text
t1 = p + field_offset(*p, lchild)
*t1 = p
t2 = p + field_offset(*p, rchild)
p = *t2
```

**Explicação didática:** o endereço do campo é calculado a partir de `p` e do deslocamento dentro do nó apontado; `*t1` grava o ponteiro no campo esquerdo, enquanto `*t2` lê o campo direito para atualizar `p`.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 223 — Geração de código para declarações de controle e expressões lógicas (página 223 do PDF; origem: slide 42 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide anuncia a seção “Geração de código para declarações de controle e expressões lógicas”.

**Explicação didática:** a próxima parte transforma decisões e repetições em rótulos e saltos.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 224 — Geração de código para declarações de controle e expressões lógicas (página 224 do PDF; origem: slide 43 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** gerar código intermediário para declarações de controle requer rótulos, que indicam os endereços no código-alvo para onde os saltos devem ir.

**Explicação didática:** um rótulo nomeia um ponto do código. Uma instrução condicional ou incondicional pode usar esse nome como destino, ainda que a posição final seja resolvida depois.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 225 — Geração de código para declarações if e while (página 225 do PDF; origem: slide 44 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide apresenta o título “Geração de código para declarações if e while”.

**Explicação didática:** é uma transição para os fluxos e padrões de código dessas duas declarações.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 226 — Geração de código para declarações if e while (página 226 do PDF; origem: slide 45 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide apresenta estas formas:

```text
if-decl → if ( exp ) decl | if ( exp ) decl else decl
while-decl → while ( exp ) decl
```

Compiladores geram código para `if` e `while` em uma forma padrão que permite usar com eficiência um subconjunto dos saltos disponíveis na arquitetura-alvo.

**Explicação didática:** a organização do fluxo pode ser planejada em torno de um salto condicional e, quando necessário, um incondicional. Os dois diagramas detalham o caminho de cada condição.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** dois diagramas de fluxo. No `if`, o teste leva a um salto condicional; `VERD` segue para o código do caso verdadeiro e depois para um salto incondicional, enquanto `FALSO` segue para o código do caso falso; os caminhos convergem no código após o `if`. No `while`, `VERD` leva ao corpo, que segue por um salto de volta ao teste; `FALSO` leva ao código após o laço.

**Interpretação didática:** os diagramas comparam a ramificação única do `if` com o retorno ao teste no `while`.

```mermaid
flowchart TD
  ifBefore["Código antes da declaração if"] --> ifTest["Código para teste if"]
  ifTest --> ifJump["Salto condicional"]
  ifJump -- VERD --> ifTrue["Código para o caso VERD"]
  ifJump -- FALSO --> ifFalse["Código para o caso FALSO"]
  ifTrue --> ifUncond["Salto incondicional"]
  ifUncond --> ifAfter["Código após a declaração if"]
  ifFalse --> ifAfter
```

```mermaid
flowchart TD
  whileBefore["Código antes da declaração while"] --> whileTest["Código para teste while"]
  whileTest --> whileJump["Salto condicional"]
  whileJump -- VERD --> whileBody["Código para o corpo do while"]
  whileBody --> whileBack["Salto incondicional"]
  whileBack --> whileTest
  whileJump -- FALSO --> whileAfter["Código após declaração while"]
```

![Diagrama de fluxo da declaração if](imagens_06/slide_45_fluxo-if.png)

![Diagrama de fluxo da declaração while](imagens_06/slide_45_fluxo-while.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 227 — Geração de código para declarações if e while (página 227 do PDF; origem: slide 46 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** assumindo rótulos `L1`, `L2` etc., para:

```text
if ( E ) S1 else S2
```

o padrão de código é:

```text
<código para avaliar E para t1>
if_false t1 goto L1
<código para S1>
goto L2
label L1
<código para S2>
label L2
```

**Explicação didática:** se o teste for falso, o fluxo salta diretamente para o bloco `S2`; se for verdadeiro, executa `S1` e pula `S2` até `L2`. Os rótulos são gerados em sequência pelo compilador.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** o fluxograma mostra o teste, o ramo `VERD` para `S1`, o salto incondicional para depois do `if`, o ramo `FALSO` para `S2` e os rótulos `L1` e `L2` nos pontos correspondentes.

**Interpretação didática:** o rótulo `L1` identifica a entrada no ramo falso; `L2` identifica o ponto comum após os dois ramos.

![Fluxo e rótulos de if-else](imagens_06/slide_46_fluxo-if.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 228 — Geração de código para declarações if e while (página 228 do PDF; origem: slide 47 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** para `while ( E ) S`, o padrão de código é:

```text
label L1
<código para avaliar E para t1>
if_false t1 goto L2
<código para S>
goto L1
label L2
```

**Explicação didática:** `L1` marca o teste. Se `E` for falso, o salto termina o laço em `L2`; se for verdadeiro, executa `S` e volta ao teste.

### Elemento visual

**Classificação:** didaticamente relevante.

**Descrição observável:** o fluxograma liga o código anterior ao teste do `while`; o ramo verdadeiro entra no corpo e depois retorna por salto incondicional ao teste; o ramo falso segue ao código posterior, marcado por `L2`.

**Interpretação didática:** o diagrama confirma visualmente o ciclo entre teste e corpo e o caminho de saída do laço.

![Fluxo e rótulos de while](imagens_06/slide_47_fluxo-while.png)

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 229 — Geração de rótulos e ajuste retroativo (página 229 do PDF; origem: slide 48 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide introduz a seção “Geração de rótulos e ajuste retroativo”.

**Explicação didática:** a seção seguinte trata de saltos cujo destino ainda não está definido no momento em que a instrução é emitida.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 230 — Geração de rótulos e ajuste retroativo (página 230 do PDF; origem: slide 49 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** às vezes, o salto para um rótulo é gerado antes da definição do próprio rótulo. Uma solução é deixar um espaço reservado no código ou emitir provisoriamente um salto para um endereço fictício. Quando o destino é determinado, o código incompleto é ajustado retroativamente. O slide chama essa técnica de **backpatching (ajuste retroativo)**.

**Explicação didática:** o gerador reserva a posição da instrução ou do destino; quando conhece o endereço correto, volta ao ponto anterior e completa o salto.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 231 — Geração de código de expressões lógicas (página 231 do PDF; origem: slide 50 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide anuncia a seção “Geração de código de expressões lógicas”.

**Explicação didática:** a seção passa a tratar de valores booleanos e da geração de saltos para operações lógicas.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 232 — Geração de código de expressões lógicas (página 232 do PDF; origem: slide 51 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** se o código intermediário tiver tipo booleano e operações como `and` e `or`, o valor de uma expressão booleana pode ser calculado como o de uma expressão aritmética. Ainda assim, o código-alvo costuma representar booleanos aritmeticamente porque a maioria das arquiteturas não tem tipo booleano interno. A forma padrão indicada é `false = 0` e `true = 1`; operadores de bits `and` e `or` podem calcular valores booleanos na maioria das arquiteturas.

**Explicação didática:** a representação booleana da IR pode precisar ser convertida para valores inteiros ou operações de bits no alvo. O slide apresenta uma convenção comum, não uma regra universal para toda arquitetura.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 233 — Geração de código de expressões lógicas (página 233 do PDF; origem: slide 52 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** operações lógicas podem ter curto-circuito, como em C. O segundo operando só é avaliado quando seu valor pode ser necessário para decidir o resultado. Se `a` for falsa, `a and b` já é falsa sem avaliar `b`; se `a` for verdadeira, `a or b` já é verdadeira sem avaliar `b`.

**Explicação didática:** avaliar `b` pode ser evitado quando `a` já determina o resultado. Por isso, gerar código para essas expressões pode exigir saltos condicionais, e não apenas uma instrução aritmética para combinar valores.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 234 — Geração de código de expressões lógicas (página 234 do PDF; origem: slide 53 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o exemplo em C é:

```c
if ((p!=NULL) && (p->val==0)) ...
```

O slide diz que avaliar `p->val` quando `p` é nulo teria comportamento indefinido. Apresenta as equivalências:

```text
a and b ≡ if a then b else false
a or b ≡ if a then true else b
```

Para gerar curto-circuito, são usados saltos da mesma forma que nas declarações `if`.

**Explicação didática:** no primeiro exemplo, a segunda comparação depende de `p` não ser nulo; o curto-circuito evita avaliá-la se a primeira condição já for falsa. As equivalências mostram a avaliação condicional dos operandos.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 235 — Geração de código para chamadas de procedimentos e funções (página 235 do PDF; origem: slide 54 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide abre a seção “Geração de código para chamadas de procedimentos e funções”.

**Explicação didática:** a seção seguinte descreve como representar definições e ativações de funções no código intermediário.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 236 — Geração de código para chamadas de procedimentos e funções (página 236 do PDF; origem: slide 55 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** a descrição de chamadas em código intermediário e código-alvo é complexa porque máquinas-alvo podem usar mecanismos de ativação bem diferentes. As ativações também dependem da organização do ambiente de execução. Por isso, é difícil obter uma representação intermediária suficientemente geral para qualquer arquitetura-alvo ou ambiente de execução.

**Explicação didática:** chamadas de funções envolvem convenções de execução, e essas convenções não são idênticas em todos os alvos. A representação precisa considerar esse contexto para ser implementada corretamente.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 237 — Código intermediário para procedimentos e funções (página 237 do PDF; origem: slide 56 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** o slide introduz o tema “Código intermediário para procedimentos e funções”.

**Explicação didática:** a sequência separa a declaração de uma função da execução de uma chamada.

**Visual decorativo:** faixa azul e filetes horizontais do leiaute; sem relação didática explícita identificável no slide.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 238 — Código intermediário para procedimentos e funções (página 238 do PDF; origem: slide 57 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** há dois mecanismos: a definição de função/procedimento e sua ativação. A definição cria o nome da função, seus parâmetros e seu código, mas não executa a função naquele ponto. Uma ativação cria os valores dos parâmetros (argumentos), salta para o código da função, que é executado, e retorna um valor.

**Explicação didática:** declarar o corpo disponibiliza um ponto de entrada; ativar a função prepara argumentos e transfere a execução para esse código.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 239 — Código intermediário para procedimentos e funções (página 239 do PDF; origem: slide 58 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** uma definição precisa marcar o ponto de entrada, incluir o código do corpo e marcar o ponto de retorno:

```text
Instrução de entrada
<código para o corpo da função>
Instrução de retorno
```

Uma ativação precisa indicar o início do cálculo dos argumentos, conter o código que os calcula e indicar o ponto em que eles foram construídos e a execução pode saltar para a função:

```text
Instrução de argumento de início da computação
<código para computar os argumentos>
Instrução de ativação
```

**Explicação didática:** o primeiro esquema descreve o código armazenado para a função; o segundo descreve as etapas do local que a chama.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 240 — Código intermediário para procedimentos e funções (página 240 do PDF; origem: slide 59 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** a instrução de entrada em código de três endereços dá um nome ao ponto de entrada do procedimento, é semelhante a `label` e se chama `entry`; é uma instrução de um endereço. A instrução de retorno chama-se `return`, também tem um endereço e identifica o valor de retorno, se houver.

**Explicação didática:** `entry` nomeia onde o corpo da função começa; `return` marca a saída e pode indicar qual valor será entregue ao mecanismo de retorno.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 241 — Código intermediário para procedimentos e funções (página 241 do PDF; origem: slide 60 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** a função C:

```c
int f(int x, int y) {
  return x+y+1;
}
```

é traduzida como:

```text
entry f  // Define o ponto de entrada da função
t1 = x + y
t2 = t1 + 1
return t2  // Transfere t2 para o mecanismo de retorno
```

**Explicação didática:** a soma é dividida em duas operações binárias, e a instrução `return` nomeia o temporário que contém o resultado.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 242 — Código intermediário para procedimentos e funções (página 242 do PDF; origem: slide 61 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** para uma ativação, o slide exige três instruções de três endereços: `begin_args` indica o início da computação dos argumentos; `arg` especifica repetidamente o nome de cada valor de argumento; `call` indica a ativação.

**Explicação didática:** os valores dos argumentos são preparados e identificados antes de emitir a chamada da função.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Slide 243 — Código intermediário para procedimentos e funções (página 243 do PDF; origem: slide 62 de Compiladores 06)

### Conteúdo em palavras

**Informação explícita:** para a chamada `f(2+3,4)` da função do slide anterior, o código de três endereços é:

```text
begin_args
t1 = 2 + 3
arg t1
arg 4
call f
```

**Explicação didática:** o primeiro argumento exige um cálculo temporário; `arg` registra os valores dos dois argumentos na ordem mostrada; `call f` ativa a função. O slide não mostra uma variável para receber o valor de retorno nesta chamada.

### Fonte indicada no material

Atribuição incerta: esta página não aponta uma obra específica; a bibliografia geral aparece no slide 91 de Compiladores 06.

---

## Referências citadas no material

Nenhum slide deste deck cita obra, e o deck não tem slide de bibliografia. As entradas abaixo vêm dos slides de bibliografia das aulas de origem (slide 7 de Compiladores 04 e slide 91 de Compiladores 06), citados nas seções copiadas. As obras não foram consultadas nesta transposição.

- AHO, A. V., LAM, M. S., SETHI, R., ULLMAN, J. D. *Compiladores: princípios, técnicas e ferramentas*. 2ª ed. São Paulo: Pearson Addison-Wesley, 2008. Disponível na Biblioteca Virtual Pearson. **Campos ausentes no material:** capítulo ou páginas, ISBN e URL.
- LOUDEN, K. C. *Compiladores: princípios e práticas*. São Paulo: **Centage Learning**, 2004. Disponível na Minha Biblioteca. **Campos ausentes no material:** edição, capítulo ou páginas, ISBN e URL.

## Dúvidas e limites

**Conferência e montagem**

- O PowerPoint recusou salvar este deck em PDF (`SaveAs` e `SaveCopyAs` com o formato PDF falharam, inclusive numa cópia do arquivo; o deck da aula 05 exportou normalmente). O PDF de conferência foi montado com as imagens de cada slide exportadas pelo próprio PowerPoint (`Slide.Export`), uma página por slide. Por isso “página N do PDF” equivale ao slide N.
- Cada slide foi comparado com o da aula pelo texto, pelas mídias embutidas e pela imagem renderizada. O mapa de partida dizia que o slide 1 era igual ao slide 1 de Compiladores 03; não é. O slide 1 deste deck é a capa “Compiladores / Análise Semântica”, igual ao slide 401 de Compiladores 04 (e ao slide 67 de Compiladores 03), e foi copiado do 401.
- Além dos 16 slides da lista de partida, os slides 11 e 13 também foram transpostos do zero: o texto é igual ao da aula, mas cada um ganhou uma tabela que não existia lá.
- Copiados apesar de diferenças só de diagramação (espaçamento, quebra de linha, posição de caixa ou destaque de fonte, com o mesmo texto e as mesmas figuras): slides 8, 45, 55, 83, 86, 88, 102, 114 e 115. Nos slides 125 e 129, os ícones de `symtab.c` e `analyze.c` aparecem menores e o objeto embutido foi reempacotado (no deck A2 o pacote expõe o código-fonte, cujo cabeçalho cita Louden); os nomes e ícones são os mesmos, e esta transposição não abriu nem reproduz esses arquivos.
- Nas seções copiadas, as referências a outros slides foram renumeradas para este deck (por exemplo, “slide 434” da aula 04 virou “slide 34”), para o arquivo se sustentar sozinho. Referências a slides que não estão no deck ganharam o nome da aula (“slide 7 de Compiladores 04”, “slide 91 de Compiladores 06”). Fora o cabeçalho e essa renumeração, o texto copiado é o da aula.

**O que mudou nos slides transpostos do zero, em relação ao slide parecido da aula**

- Slide 2 (parecido com o slide 402 de Compiladores 04): mesmo texto; o deck destaca em azul e negrito “utiliza informações sobre os identificadores, declarações e tipos”, as quatro tarefas e o subitem “Requer a construção de uma tabela de símbolos”.
- Slide 9 (409): novo subitem “Apenas para efeito de exemplo. Essa regra não acontece na prática.”
- Slide 10 (410): índices subscritos (número₁, número₂, que na aula apareciam como número1 e número2) e um quadro com a gramática sem índices.
- Slide 11 (411): a tabela da gramática de atributos para val aparece ao lado da árvore.
- Slide 13 (413): ganhou a tabela da gramática de atributos para dtipo (declarações), que o slide não relaciona com a expressão; marcada como relevância visual incerta.
- Slide 42 (442): “eficiente..” virou “eficiente.”.
- Slide 54 (454): ganhou o quadro com o pseudocódigo AvalTipo do slide 53.
- Slide 57 (457): comentário novo no código (`// se não é num → dígito`); grafos e tabela reposicionados; da tabela só aparece a coluna “Regra gramatical”, porque a imagem está recortada no slide (a imagem salva reproduz esse recorte).
- Slides 63 e 64 (463): o deck dividiu o slide 463; o teorema ficou no 63 e o anúncio do exemplo, no 64.
- Slide 68 (467): “semântica..” virou “semântica.”.
- Slide 84 (483): saiu o subitem “Nessas linguagens uma passada separada para a construção da tabela de símbolos é requerida.”
- Slide 105 (504): novo subitem que define derreferenciação.
- Slide 127 (526): “Compiladores reais podem requerer…” virou “Compiladores de linguagens mais complexas podem requerer…”.
- Slide 150 (slide 21 de Compiladores 05): dois quadros de código (o programa com `f`, `g` e `x` local e global; o programa `gcd`); o texto foi encolhido para a esquerda.
- Slide 152 (slide 23 de Compiladores 05): saiu o texto provisório “Digite a equação aqui.”; o item agora começa em “Exemplo:”.
- Slide 193 (slide 12 de Compiladores 06): ganhou, ao lado das quádruplas, a coluna colorida com o código de três endereços; o critério das cores não é explicado.
- Slide 207 (slide 26 de Compiladores 06): “úteis mas de indicar” virou “úteis para indicar”.

**Pontos herdados das aulas de origem (numeração deste deck)**

- Slide 1: a figura “Planta” (duas cabeças, fábrica e planta) foi marcada como relevância visual incerta; o slide não explica a relação com a análise semântica.
- Slide 40: a correspondência exata entre cada número (1 a 14) e cada atributo do grafo numerado foi descrita só parcialmente; deve ser conferida na imagem `imagens_04/slide_440_img_2.png`.
- Slides 38 e 40: os grafos de 345o não foram convertidos em Mermaid por causa dos muitos cruzamentos; ficam a imagem e a descrição.
- Slide 48: o código C usa `OpKind` tanto como nome do enum de operadores quanto como constante de `ExpKind`, e o operador de subtração aparece como “–” (traço tipográfico). Transcrito como está no slide, sem correção.
- Slide 50: no pseudocódigo Pré-Eval, a chamada `Pré-Eval ( C );` aparece fora do corpo do laço (sem begin/end). Transcrito como impresso.
- Slide 53: a camada de texto quebra a indentação (`decl:` e `T.dtipo := inteiro` sem recuo); a transcrição seguiu a imagem renderizada. O mesmo código reaparece no quadro do slide 54.
- Slide 54: a numeração 1 a 5 nos círculos não é explicada no slide; a leitura como ordem de visita de AvalTipo é interpretação.
- Slide 57: o quadro de código cobre o título e as duas frases do slide; elas foram lidas da camada de texto.
- Slide 61: na tabela, a regra de divisão usa `div` (inteiro) e `/` (ponto flutuante); o slide não define `div` explicitamente.
- Slide 104: o código mostra "unoin" e o texto diz "estrutura de registro", embora o contexto (slides 102 e 103, 8 bytes) seja de união; preservado como está no slide.
- Slide 92: a frase "Está implícito de saudacao é um array de caracteres" tem redação truncada no slide; transcrita e explicada.
- Slide 77: a constante aparece como "α" no texto e como "∝" na fórmula; tratada como a mesma constante.
- Slides 115 e 119: o material usa "coerção" (115) e "coação" (119) para a conversão automática; ambos preservados.
- Slide 127: "As propriedades de a tabela de símbolos" preservado como está.
- Slide 109: o identificador `próximo` tem acento no código do slide; preservado.
- Slide 66: o Mermaid aproxima a figura (setas de dependência entre rótulos dtipo); a seta para id (y) é curva e tracejada na figura, as demais setas de dependência são sólidas.
- Slide 167: o slide usa `f(++x, x)` para ilustrar a importância da ordem de avaliação, sem especificar um resultado para a chamada. A transposição preserva a afirmação do slide sem calcular uma saída.
- Slide 188: o slide imprime `t2 = b – 3` com traço tipográfico (–); a seção copiada da aula 06 traz `-`. Não alterada.
- Slide 239: no segundo esquema, a seção da aula 06 trazia “Instrução de início da computação de argumentos”, mas o slide diz “Instrução de argumento de início da computação”. Corrigido aqui para o texto do slide; o `.md` da aula 06 não foi alterado.
- Slide 193: a instrução `t3 = x – 1` usa traço tipográfico (–) no lugar do sinal de menos, como no slide 190; preservada como está.
- A entrada de Louden imprime “Centage Learning”; o nome correto da editora é “Cengage Learning”. Mantida a forma do material.
