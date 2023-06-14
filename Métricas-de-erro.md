### ➡️ RSME 

`Raiz do erro quadrático médio`

`É uma métrica de avaliação para medir o desempenho de modelos de regressão.`

  > Medida de erro absoluto. 

  > Não depende da escala.

Em geral, o RMSE é mais comumente utilizado na avaliação do modelo em dados fora da amostra, pois ele fornece uma medida mais intuitiva, já que os resultados são expressos nas unidades de medida originais dos dados observados. Ele é mais sensível às observações com erros muito grandes, 'outliers'.
Considere um conjunto de dados com 10 observações, onde 9 dessas observações têm um erro bruto de 1 e uma observação tem um erro bruto de 100.
Se você estiver usando o RMSE como métrica de avaliação, o erro bruto de 100 será elevado ao quadrado e terá uma influência muito maior no resultado final do que os erros de 1.

- Como o RMSE é Afetado Por Outliers?

Outliers são valores extremos que estão fora da faixa normal de um conjunto de dados. Eles podem ter um impacto significativo no modelo, pois podem distorcer a média e, consequentemente, afetar o valor do RMSE. Por exemplo, imagine novamente que temos um conjunto de dados de preço de casas em uma cidade. Se tivermos 4 casas com valor de R$ 100.000 e uma casa com valor de R$ 2.000.000, esta última pode ter uma influência muito maior no RMSE. Nem sempre é correto excluir os outliers, então recomendo que você avalie seu modelo com mais métricas além do RMSE para ter uma perspectiva melhor de como ele está atuando em várias áreas dos seus dados (por exemplo, valores extremos vs valores médios).

- O RMSE Pode Ser Usado Para Avaliar Modelos De Classificação?

Eu não recomendo que você use RMSE para avaliar modelos de classificação, já que ele foi criado pensando em rótulos puramente numéricos em vez de categorias ou classes.
 
![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/d70decf8-9ff6-4140-ad1e-cb604513860d)

- Entendendo a fórmula:

-> `n` é o número de amostras;

-> `y_i` é o valor observado para a amostra i;

-> `p_i` é o valor previsto pelo modelo para a amostra i.

- Passos:

 1º Você faz a diferença entre o valor previsto e o realizado de uma amostra;

 2º Eleva ao quadrado;

 3º Divide pela quantidade total da amostra;

 4º Então faz a raiz quadrada no final. 

 `Quanto menor o resultado, melhor.`

### ➡️ MAE

`Erro Médio Absoluto`

Ela mede a média da diferença absoluta entre os valores previstos pelo modelo e os valores observados. Imagine que você tenha um modelo de machine learning que foi treinado para prever o consumo de combustível de uma frota de veículos. Se o modelo prevê que um determinado veículo vai consumir 10 litros de combustível para percorrer 100 quilômetros, mas o consumo real foi de 12 litros, o erro absoluto da previsão seria de 2 litros. Após calcular o erro absoluto para cada previsão, você pode calcular o MAE, que é a média dos erros absolutos. Note que ele não diferencia entre erros positivos e negativos. Se o MAE for de 2 litros, significa que o modelo tende a subestimar ou superestimar o consumo de combustível em 2 litros.

Essa é uma forma intuitiva de interpretar este erro, mas não confunda isso com estabelecer um intervalo de confiança para as previsões. 

Ele é melhor usado em casos em que os erros próximos da mediana são mais importantes do que os erros extremos (outliers).

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/b8818ed6-8b12-4d61-89ce-0a21e23613b1)

- Entendendo a fórmula:

-> n é o número de amostras;

-> y é o valor observado para cada amostra;

-> p é o valor previsto pelo modelo para cada amostra;

-> | | representa o valor absoluto.

`Quanto menor o resultado, melhor `

- Diferença Entre Erro Absoluto e Relativo

`O erro absoluto é a diferença entre o valor previsto pelo modelo de machine learning e o valor observado.`

`O erro relativo, por outro lado, é o erro absoluto em relação ao valor observado.`
