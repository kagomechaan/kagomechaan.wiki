[Referência](https://mariofilho.com/rmse-raiz-do-erro-quadratico-medio-em-machine-learning/#diferen%C3%A7a-entre-rmse-e-mse)

# ➡️ RSME 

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

***

# ➡️ MAE

`Erro Médio Absoluto`

Ela mede a média da diferença absoluta entre os valores previstos pelo modelo e os valores observados. Imagine que você tenha um modelo de machine learning que foi treinado para prever o consumo de combustível de uma frota de veículos. Se o modelo prevê que um determinado veículo vai consumir 10 litros de combustível para percorrer 100 quilômetros, mas o consumo real foi de 12 litros, o erro absoluto da previsão seria de 2 litros. Após calcular o erro absoluto para cada previsão, você pode calcular o MAE, que é a média dos erros absolutos. Note que ele não diferencia entre erros positivos e negativos. Se o MAE for de 2 litros, significa que o modelo tende a subestimar ou superestimar o consumo de combustível em 2 litros.

Essa é uma forma intuitiva de interpretar este erro, mas não confunda isso com estabelecer um intervalo de confiança para as previsões. 

Ele é melhor usado em casos em que os erros próximos da mediana são mais importantes do que os erros extremos (outliers).

- O MAE Pode Ser Usado Para Avaliar Modelos De Classificação?

O MAE não é diretamente aplicável a problemas de classificação, pois esses problemas envolvem previsões de categorias e não de valores numéricos mais granulares como nos problemas de regressão. Para a maioria dos praticantes de machine learning, usar essa métrica num caso de classificação é um erro.

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/b8818ed6-8b12-4d61-89ce-0a21e23613b1)

- Entendendo a fórmula:

-> n é o número de amostras;

-> y é o valor observado para cada amostra;

-> p é o valor previsto pelo modelo para cada amostra;

-> | | representa o valor absoluto.

`Quanto menor o resultado, melhor `

- Diferença Entre Erro Absoluto e Relativo

O erro absoluto é a diferença entre o valor previsto pelo modelo de machine learning e o valor observado.

`erro absoluto = |valor observado - valor previsto|`

O erro relativo, por outro lado, é o erro absoluto em relação ao valor observado. O resultado vem em porcentagem.

`erro relativo = |valor observado - valor previsto| / valor observado`

O erro relativo tende a ser mais popular do que o erro absoluto.

***

# ➡️ MAPE 

`Erro Absoluto Percentual Médio `

É uma métrica para avaliar modelos de regressão em machine learning. Ela é bastante utilizada na previsão de séries temporais, como previsão de demanda e precificação de ativos financeiros.

O MAPE é expressado em porcentagem, que é fácil de entender para a maioria das pessoas e ajuda na comunicação de resultados para pessoas que não têm conhecimento técnico em machine learning. Além disso, ela é uma boa métrica para usar quando o desvio absoluto das previsões não significa o mesmo para valores em escalas diferentes (por exemplo, prever demanda para um produto que vende 1000 unidades por dia e outro que vende 10 unidades por dia).

- Como Interpretar o MAPE?

Um valor de MAPE baixo significa que as previsões estão próximas dos valores observados (seu modelo está acertando bem), enquanto um valor alto indica que as previsões estão longe dos valores observados (o modelo precisa ser melhorado). Na prática, é importante estabelecer um valor aceitável para o erro.

Por exemplo, produtos que vendem pouco podem afetar o MAPE desproporcionalmente, pois mesmo pequenos erros nas previsões podem representar uma porcentagem significativa do valor real. Produtos com ciclo de vida curto podem ser difíceis de prever, pois a demanda pode mudar rapidamente, e essa imprevisibilidade pode afetar o MAPE. Ele também começa a falhar quando a série temporal tem muitos valores zero, pois o MAPE não consegue calcular o erro percentual para estes exemplos.

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/86c5012c-e2a2-45f6-b490-60b9baf5c7ef)

- Entendendo a fórmula:

-> n é o número total de amostras;

-> y_i é o valor real para a amostra i;

-> p_i é o valor previsto para amostra i.

- Passos:

 1º Calcular o erro absoluto percentual para cada ponto de dado;

 2º Some todos esses erros;

 3º Divida pelo número total de amostras;

 4º multiplicar este valor por 100, para ter o percentual. 

##  Variações do MAPE

### -> WMAPE

`O WMAPE com pesos uniformes (pesos iguais para todas as amostras) é equivalente ao MAPE.`

É uma variação do MAPE que atribui importâncias diferentes para cada amostra através da ponderação na hora de calcular a média.

Uma das escolhas mais comuns para os pesos é simplesmente o valor absoluto do valor observado da amostra, o que elimina o problema de valores zero já que as amostras com valores zero terão peso zero. Um exemplo onde o WMAPE pode ser mais adequado que o MAPE é na previsão de tráfego em rodovias. Como o tráfego varia de hora em hora, acertar as previsões no horário de pico pode ser mais importante para gerir o fluxo de veículos. Na fórmula isso significa dar pesos maiores às amostras referentes a horários de pico.

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/9c6263b1-6acf-4eb4-8a82-86a53be28726)

- Entendendo a fórmula:

-> w_i é o peso associado à amostra i;

-> y_i é o valor real;

-> p_i é o valor previsto;

-> n é o número total de amostras.

### -> WAPE

É uma variação do MAPE que faz as somas dos erros percentuais e dos valores observados antes da divisão. O WAPE é outra maneira de escapar do problema de valores zero nos dados observados.

Ele é outra alternativa recomendada quando a maioria de seus produtos não vendem em todos os períodos ou são vendidos em pouca quantidade. Quando um produto tem baixo volume de vendas, qualquer erro na previsão tem um impacto significativo na porcentagem de erro calculada pelo MAPE. Mesmo que o erro absoluto seja pequeno, ele será dividido por um valor muito baixo, resultando em uma porcentagem de erro elevada. Isso pode dar a impressão que a previsão é muito pior do que realmente é.

Já no caso do WAPE, como a divisão é feita pela soma de todos os valores reais absolutos de uma vez, esse efeito é menor.

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/9b50541c-4223-4c43-a2e9-4d204b44e804)

- Entendendo a fórmula:

-> y_i é o valor real para o período ou amostra i;

-> p_i é o valor previsto para o período ou amostra i;

-> n é o número de períodos ou amostras no conjunto de dados.

### -> SMAPE

`Já que temos as outras alternativas, que são mais simples e resolvem os problemas do MAPE original, não vejo vantagem em usar o SMAPE.`

É uma variação do MAPE que procura dar a mesma importância a erros positivos e negativos entre valores reais e previstos, já que o MAPE dá mais importância aos erros em que o valor real é menor que o valor previsto.

Apesar de ser uma métrica de erro que já foi utilizada até mesmo em competições de machine learning, ela não é unanimidade entre os especialistas. Diferente das outras alternativas, ela não resolve o problema de valores zero nos dados observados e previstos.Além disso você encontrará várias definições diferentes da fórmula, o que gera confusão na hora de implementar e apresentar.


![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/e477c2fe-304e-41c8-997f-e70dcaf81b9f)

- Entendendo a fórmula:

-> y_i é o valor real para o período ou amostra i;

-> p_i é o valor previsto para o período ou amostra i;

-> n é o número de períodos ou amostras no conjunto de dados.


***

