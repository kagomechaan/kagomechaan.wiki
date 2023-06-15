# ➡️ Simples

A amostragem simples é um método de seleção de amostras utilizado na estatística, no qual cada indivíduo da população tem uma chance igual de ser selecionado para fazer parte da amostra. É um dos métodos mais básicos e fundamentais de amostragem.

Na amostragem simples, cada elemento da população tem a mesma probabilidade de ser escolhido como parte da amostra. Isso significa que não há nenhum critério específico para a seleção, e cada indivíduo tem uma chance igual de ser incluído.

Aqui estão os principais princípios da amostragem simples:

❇️ Igualdade de chances: Cada elemento da população tem a mesma probabilidade de ser selecionado para a amostra. Isso é alcançado, por exemplo, usando um método de seleção aleatória, como sorteios ou geradores de números aleatórios.

❇️ Seleção independente: A seleção de um indivíduo para a amostra não afeta a seleção de outros indivíduos. Cada seleção é feita independentemente, sem considerar as características dos outros elementos.

❇️ Reproducibilidade: O processo de seleção pode ser repetido várias vezes, e cada vez que é realizado, uma amostra diferente pode ser obtida, mas seguindo as mesmas regras de seleção aleatória.

A amostragem simples é frequentemente usada em pesquisas estatísticas, pois é fácil de implementar, não requer informações adicionais sobre a população e tem uma base teórica sólida. No entanto, em algumas situações, pode não ser a melhor opção, especialmente quando a população é muito grande ou quando há subgrupos com características distintas. Nesses casos, outros métodos de amostragem, como a amostragem estratificada ou a amostragem por conglomerados, podem ser mais apropriados.

* Exemplo:

Aqui temos: 150 amostras, de 0 a 1, com reposição, probabilidades equivalentes, onde:

> O primeiro parâmetro: a = espaço amostral, vamos gerar uma amostra de 0 e 1;

> O segundo parâmetro: p = probabilidade, significa que o primeiro elemento tem 70% chances de vir e o segundo 30.

Este é um evento indepedente, a cada rodada, tem 70% de chance de vir um e 30% de vir outro.

`amostra = nump.random.choice(a = [0,1], size = 150, replace = True, p = [0.7, 0.3])`

***

# ➡️ Estratificada 

É um método no qual a população é dividida em subgrupos chamados estratos. Em seguida, uma amostra é selecionada aleatoriamente de cada estrato, de forma proporcional à sua representatividade na população.

Esse método é usado quando a população pode ser dividida em subgrupos homogêneos chamados estratos, nos quais os indivíduos dentro de cada estrato compartilham características semelhantes. A amostragem estratificada busca garantir que a amostra final seja representativa de cada estrato, levando em consideração suas proporções na população.

Aqui estão os passos básicos envolvidos na amostragem estratificada:

1º Identificação dos estratos: Analise a população e identifique os subgrupos ou estratos que são homogêneos em relação às características relevantes para a pesquisa.

2º Determinação do tamanho da amostra: Defina o tamanho total da amostra desejada, levando em consideração o tamanho de cada estrato e sua representatividade na população.

3º Seleção das amostras de cada estrato: Determine o tamanho da amostra a ser selecionada de cada estrato, proporcionalmente ao tamanho do estrato em relação à população total. Utilize um método aleatório, como a seleção aleatória simples, para escolher as amostras dentro de cada estrato.

4º Coleta de dados: Realize a coleta de dados da amostra selecionada em cada estrato, conforme planejado. Certifique-se de que as amostras coletadas de cada estrato sejam combinadas corretamente para formar a amostra final.

A amostragem estratificada é um método útil para garantir que todas as partes da população sejam representadas de forma adequada na amostra, especialmente quando existem subgrupos com características distintas. Isso ajuda a reduzir a variabilidade e o viés potencial na amostra, permitindo generalizações mais precisas para toda a população.

* Exemplo:

Leitura do pacote:

`iris = panda.read_csv('iris.csv')`

Contando a ocorrencia da coluna 'Class', queremos fazer com que cada elemento da espécie seja representado de forma proporcional, mas com aleatoriedade. Queremos que cada registro seja apresentado de acordo com a proporcionalidade.

`iris['class'].value_counts()`

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/442e292d-db8b-4d80-95c8-d36b39ea966e)

Aqui a gente vai verificar o tamanho das pétalas (colunas 0:4) de acordo com a espécie da planta (coluna 4 = Class). Assim sendo, vamos usar apenas: X (variável previsora) e Y (variável dependente) para receber o resultado da busca.

* test_size = dividir em 50%

* stratify = eh aqui que dizemos que queremos gerar uma amostra estratificada, baseada na coluna 4


`x, _, y, _ = train_test_split(iris.iloc[:,0:4], iris.iloc[:, 4],
                              test_size = 0.5, stratify = iris.iloc[:,4])`

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/8a8de953-ba76-4b76-9a74-a57c9913004f)

***

# ➡️ Sistemática

A amostragem sistemática é um método no qual os elementos da população são escolhidos em um padrão sistemático, seguindo uma regra predeterminada. É uma forma de seleção não aleatória que oferece uma abordagem mais eficiente do que a amostragem aleatória simples quando aplicável.

Aqui estão os principais princípios da amostragem sistemática:

❇️ Definição do tamanho da amostra: Determine o tamanho da amostra desejada a partir do tamanho da população e da proporção desejada da amostra em relação à população.

❇️ Estabelecimento do intervalo: Calcule o intervalo de seleção, que é o número de elementos entre cada seleção da amostra. O intervalo é determinado dividindo o tamanho da população pelo tamanho da amostra desejada.

❇️ Seleção do elemento inicial: Escolha aleatoriamente um número entre 1 e o intervalo definido. Esse número determinará o elemento inicial para a seleção da amostra.

❇️ Seleção sistemática: Selecione o elemento inicial e, em seguida, selecione os próximos elementos a cada intervalo fixo até atingir o tamanho da amostra desejada.

A amostragem sistemática é uma abordagem útil quando há uma ordem lógica ou uma sequência nos elementos da população. Por exemplo, em uma linha de produção, uma amostragem sistemática pode ser usada para selecionar produtos a cada determinado número de unidades produzidas.

No entanto, é importante ter cuidado para garantir que não haja um padrão sistemático nos dados que possa afetar a representatividade da amostra. Se houver um padrão cíclico ou uma tendência nos dados, a amostragem sistemática pode levar a uma amostra enviesada. Portanto, é necessário garantir que a sequência dos elementos não seja influenciada por fatores que possam introduzir um viés na amostra.

A amostragem sistemática é uma alternativa eficiente à amostragem aleatória simples, pois requer menos esforço de seleção, especialmente em populações grandes. No entanto, é importante considerar suas limitações e aplicá-la com cuidado, levando em conta as características da população e os objetivos da pesquisa.

* Exemplo:

ceil = pegar o maior valor do resultado de uma divisao de um numero real

`populacao = 150`

`amostra = 15`

`k = ceil(populacao / amostra)`

> definição de valor randomico, para inicializar a amostra, indo de k ate k+1 (r = 5)

`r = nump.random.randint(low = 1, high = k+1, size = 1)`

> Criamos um for para somar os proximos valores, baseado no primeiro valor de r
 
    `acumulador = r[0]

    sorteados = []

    for i in range(amostra):

    sorteados.append(acumulador)

    acumulador += k`