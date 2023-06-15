# ➡️ Estratificada 

É um método no qual a população é dividida em subgrupos chamados estratos. Em seguida, uma amostra é selecionada aleatoriamente de cada estrato, de forma proporcional à sua representatividade na população.

Esse método é usado quando a população pode ser dividida em subgrupos homogêneos chamados estratos, nos quais os indivíduos dentro de cada estrato compartilham características semelhantes. A amostragem estratificada busca garantir que a amostra final seja representativa de cada estrato, levando em consideração suas proporções na população.

Aqui estão os passos básicos envolvidos na amostragem estratificada:

1º Identificação dos estratos: Analise a população e identifique os subgrupos ou estratos que são homogêneos em relação às características relevantes para a pesquisa.

2º Determinação do tamanho da amostra: Defina o tamanho total da amostra desejada, levando em consideração o tamanho de cada estrato e sua representatividade na população.

3º Seleção das amostras de cada estrato: Determine o tamanho da amostra a ser selecionada de cada estrato, proporcionalmente ao tamanho do estrato em relação à população total. Utilize um método aleatório, como a seleção aleatória simples, para escolher as amostras dentro de cada estrato.

4º Coleta de dados: Realize a coleta de dados da amostra selecionada em cada estrato, conforme planejado. Certifique-se de que as amostras coletadas de cada estrato sejam combinadas corretamente para formar a amostra final.

A amostragem estratificada é um método útil para garantir que todas as partes da população sejam representadas de forma adequada na amostra, especialmente quando existem subgrupos com características distintas. Isso ajuda a reduzir a variabilidade e o viés potencial na amostra, permitindo generalizações mais precisas para toda a população.

❇️ Exemplo:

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
