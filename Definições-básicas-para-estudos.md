# ➡️ Média

A média é calculada com todos os valores e dividida pela quantidade total da amostra. Porém, é necessário analisar os valores outliers. 

Exemplo: Se quisermos ver a média de salário em um setor da empresa. 10 funcionarios recebem 5000, 10 estagiarios: 1000, porém, nesse setor temos dois diretores que ganham 50000 cada. Se calcularmos a média, incluindo esses dois diretores, a média será maior que a realidade da maioria dos funcionários.

***

# ➡️ Mediana

A mediana te mostra a o valor que esta no meio exato da amostra. Podendo ser uma boa alternativa para a média, caso a amostra tenha muitos outliers.

***
# ➡️ Valor mínimo

É o menor valor da amostra.

***

# ➡️ Valor máximo

É o maior valor da amostra.

***
# ➡️ Variância

A variância é uma medida estatística que indica a dispersão ou a variabilidade dos dados em relação à média. Ela mede o quanto os valores individuais de um conjunto de dados se afastam da média.

1º Calcule a média dos valores do conjunto de dados.

2º Subtraia a média de cada valor individual e eleve ao quadrado.

3º Some os quadrados obtidos.

4º Divida a soma pelo número total de observações.

O resultado é a variância, que é expressa em unidades quadradas (unidades dos dados ao quadrado).

A variância é uma medida útil para avaliar a dispersão dos dados e entender a variabilidade em torno da média. Quanto maior a variância, maior é a dispersão dos dados em relação à média, indicando uma maior variabilidade. Por outro lado, uma variância menor indica que os valores estão mais próximos da média e há uma menor dispersão.

No entanto, a variância é uma medida que é difícil de interpretar diretamente, pois está na unidade dos dados ao quadrado. Por esse motivo, é comum utilizar a raiz quadrada da variância, chamada de desvio padrão, que possui as mesmas unidades dos dados originais e é mais intuitiva de ser compreendida. O desvio padrão é a medida mais comumente utilizada para avaliar a dispersão dos dados em relação à média.

***

# ➡️ Desvio padrão

O desvio padrão é uma medida estatística que indica a dispersão ou a variabilidade dos dados em relação à média. Ele representa o quanto os valores individuais de um conjunto de dados tendem a se afastar da média.

O desvio padrão é útil para entender a variabilidade de um conjunto de dados. Quanto maior o desvio padrão, maior é a dispersão dos dados em relação à média. Por outro lado, um desvio padrão menor indica que os valores estão mais próximos da média.

O desvio padrão é amplamente utilizado em estatística para comparar a variabilidade entre diferentes conjuntos de dados, para avaliar a consistência dos dados e para realizar inferências estatísticas.

***

# ➡️ Assimetria

A assimetria, também conhecida como coeficiente de assimetria, é uma medida estatística que indica a forma ou a simetria da distribuição dos dados. Ela mede a falta de simetria em relação à média de um conjunto de dados.

Em uma distribuição simétrica, os valores estão igualmente distribuídos em ambos os lados da média, resultando em uma forma aproximadamente espelhada. Porém, em uma distribuição assimétrica, os valores podem estar deslocados para um lado ou apresentar uma cauda mais longa em um dos lados.

A medida de assimetria calcula o grau de assimetria da distribuição e pode ser positiva, negativa ou zero, indicando diferentes tipos de assimetria:

❇️ Assimetria positiva: Também chamada de assimetria para a direita ou assimetria à direita, ocorre quando a cauda da distribuição se estende mais para a direita, resultando em valores mais altos do que a média. Nesse caso, o valor do coeficiente de assimetria é positivo.

❇️ Assimetria negativa: Também conhecida como assimetria para a esquerda ou assimetria à esquerda, ocorre quando a cauda da distribuição se estende mais para a esquerda, resultando em valores mais baixos do que a média. Nesse caso, o valor do coeficiente de assimetria é negativo.

❇️ Assimetria zero: Indica uma distribuição perfeitamente simétrica, em que os valores estão igualmente distribuídos em ambos os lados da média. Nesse caso, o valor do coeficiente de assimetria é zero.

O coeficiente de assimetria mais comumente utilizado é o coeficiente de assimetria de Pearson, também conhecido como coeficiente de momento de Pearson. Ele é calculado como a média dos cubos das diferenças entre cada valor e a média, dividido pelo cubo do desvio padrão.

A assimetria é uma medida importante, pois fornece informações sobre a forma da distribuição dos dados e ajuda a compreender o comportamento dos dados além da média e da variância.

***

# ➡️ Curtose

A curtose é uma medida estatística que descreve a forma da distribuição dos dados em relação à sua concentração na região central e ao formato das caudas. Ela avalia a presença de valores extremos (outliers) e a tendência dos dados em apresentar valores próximos à média.

Existem 3 tipos principais de curtose:

❇️ Curtose mesocúrtica: Também conhecida como curtose normal, refere-se a uma distribuição que possui uma forma relativamente balanceada e semelhante a uma distribuição normal. Nesse caso, a curtose é igual a zero. Essa distribuição possui caudas moderadas e uma concentração típica de valores em torno da média.

❇️ Curtose leptocúrtica: Refere-se a uma distribuição que apresenta caudas mais pesadas e mais valores extremos do que uma distribuição normal. Nesse caso, a curtose é maior que zero. Uma distribuição leptocúrtica indica uma maior concentração de valores próximos à média e uma tendência a ter valores extremos mais frequentes.

❇️ Curtose platicúrtica: Refere-se a uma distribuição que possui caudas mais leves e menos valores extremos do que uma distribuição normal. Nesse caso, a curtose é menor que zero. Uma distribuição platicúrtica indica uma menor concentração de valores próximos à média e uma menor probabilidade de ocorrerem valores extremos.

A medida de curtose mais comumente utilizada é a curtose de Fisher, que é calculada como a média dos valores padronizados ao quadrado, menos 3. Essa fórmula subtrai 3 para fornecer uma referência em relação à curtose normal (mesocúrtica).

A curtose é uma medida importante para entender a forma da distribuição dos dados, especialmente em relação à presença de valores extremos e a sua concentração em torno da média. No entanto, vale ressaltar que a curtose não é uma medida muito sensível e pode não ser adequada para todas as situações, especialmente quando há valores extremos influenciando a análise estatística.

***

# ➡️ Quartis

Os quartis são medidas estatísticas que dividem um conjunto de dados ordenados em quatro partes iguais. Eles são utilizados para entender a distribuição e a dispersão dos dados, especialmente em relação à mediana.

Existem três quartis principais: Q1, Q2 (mediana) e Q3.

❇️ Primeiro Quartil (Q1): O primeiro quartil, também conhecido como quartil inferior, é o valor que divide os dados em 25% abaixo e 75% acima. Para calculá-lo, os dados são ordenados em ordem crescente e o valor que ocupa a posição (n+1)/4, onde n é o número total de dados, é considerado o primeiro quartil.

❇️ Mediana (Q2): A mediana divide os dados em duas partes iguais, ou seja, 50% dos valores estão abaixo e 50% estão acima dela. Para calcular a mediana, os dados são ordenados em ordem crescente e o valor do meio é considerado a mediana. Se houver um número ímpar de dados, a mediana é o valor central. Se houver um número par de dados, a mediana é a média dos dois valores centrais.

❇️ Terceiro Quartil (Q3): O terceiro quartil, também conhecido como quartil superior, é o valor que divide os dados em 75% abaixo e 25% acima. Para calculá-lo, os dados são ordenados em ordem crescente e o valor que ocupa a posição (3n+1)/4, onde n é o número total de dados, é considerado o terceiro quartil.

> Os quartis são úteis para avaliar a dispersão dos dados e identificar possíveis valores atípicos (outliers). Além disso, eles são utilizados para construir o boxplot, um gráfico estatístico que exibe visualmente os quartis, a mediana e os possíveis outliers de um conjunto de dados.




