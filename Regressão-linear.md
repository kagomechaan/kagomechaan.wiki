❇️ O que é?

Regressão linear é uma equação para se estimar a condicional de uma variável y, dados os valores de algumas outras variáveis x. A regressão, em geral, tem como objetivo tratar de um valor que não se consegue estimar inicialmente. A regressão linear é baseada na hipótese de que existe uma relação linear entre as variáveis dependentes e independentes. Isso significa que o aumento ou a diminuição de uma variável independente leva a um aumento ou a uma diminuição proporcional na variável dependente.

* Passos para calcular:

     1º Correlação;

     2º Inclinação;

     3º Interceptação;

     4º Previsão.

❇️ Condições para regressão linear

-> `Correlação:` É necessário que as variáveis dependentes e independentes sejam de moderadas a forte. Uma relação fraca, indica que não existe uma relação entre as duas variáveis, então você não vai ter um bom modelo para fazer previsões.

-> `Coeficiente de determinação R²:` de 0 a 03 = Ruim, não seria recomendado a criação de um modelo com isso, acima de 07 = Ótimo coeficiente de determinação, então é o melhor cenário para a criação de um modelo, entre eles = deve-se avaliar.

-> `Residuais padronizados:` Espera-se que eles sejam próximos a uma distribuição normal e que eles não sejam correlacionados. Para avaliar a gente pode analisar o histograma, diagrama de normalidade ou teste de Shapiro-wilk, dentre outros métodos, esses são os básicos.

❇️ Regressão linear simples: (Y -> x)

`Uma única variável explanatória para prever uma variável dependente.`

Exemplo: Prever o custo de um plano de saúde, verificando a idade, uma variável dependente explicada por uma variável explanatória. Y = custo (variável dependente), x = idade (variável explanatória). 

❇️ Regressão linear múltipla: (Y -> x1, x2, x3)

`Duas ou mais variáveis explanatórias, para prever uma dependente.`

Exemplo: Para prever o custo de um plano de saúde, verificando além da idade outros fatores, como histórico de doenças, se ele fuma ou bebe, e cada um desses fatores altera o valor do plano de saúde. Nem sempre ter mais variáveis explanatórias resulta em um modelo melhor. 

-> É necessário que analisemos cada variável independente com a variável dependente individualmente.

-> Buscar redundâncias, ver as variáveis que tem os mesmos de x sobre y, que vão explicar y da mesma forma. Buscando variáveis independentes que estão altamente correlacionadas.

-> Gerar gráficos de dispersão individuais.

-> Observar o coeficiente de determinação R², quando coloca mais variáveis no modelo, existe uma tendencia que coeficiente de determinação aumente, sem que isso aumente a precisão do modelo. Por isso é necessário que use, nas ferramentas, um modelo com o coeficiente de determinação ajustado, que ajusta a variação do modelo de acordo com o número de variáveis independentes que são incluídas no modelo. O coeficiente de determinação ajustado será sempre maior que o normal/ padrão.

-> `Colinearidade e parcimônia` = Colinearidade: quando tem duas variáveis independentes que são relacionadas entre si, isso prejudica o modelo e cria relações não confiáveis, você não deve colocar variáveis independentes correlacionadas no modelo. Parcimônia: é não colocar variáveis que não melhoram o modelo em nada, nem sempre é bom colocar muitas variáveis em um modelo, tem que ver a correlação entre as variáveis independentes.

-> `Resíduos:` próximos a distribuição normal, variância constante em relação a linha de tendencia e que sejam independentes, não tenham um padrão.

***

# ➡️ Correlação

❇️ O que é?

É a relação entre os dados, sendo entre 1 e -1. Quanto mais próxima de 0 a relação vai ficando mais fraca. Quanto mais próxima de 1 e -1, ela vai ficando mais forte. As relações positivas significam que quanto mais o dado A aumenta o dado B vai aumentar também, de acordo com o dado A. Agora quando a correlação entre esses dois dados for diferente, quanto mais o dado A aumenta, mais o dado B diminui, ou o contrário, significa que a correlação será negativa. O fato de a correlação ser forte ou fraca não tem a ver com o sinal, mas unicamente com a proximidade que tem com o 0.

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/42ba8094-3124-456e-a2f1-2dad5625901b)

No gráfico, quando os dados estão mais juntinhos, já dá para analisar que a correlação entre eles é mais forte. Quando os dados estão mais espalhados, a gente pode analisar que a correlação entre eles é mais fraca, que não existe uma relação matemática forte entre as variáveis que estão expostas no gráfico. 

Exemplo:

> Positivo: Conforme a idade do cliente aumenta, o custo do plano de saúde aumenta também. Pela inclinação, que vai para cima, a gente já sabe que a correlação vai ser positiva. As duas variáveis crescem de forma linear.

> Negativo: Quanto mais baixa a temperatura, mais uma loja vende casacos. Quanto mais a variável x -> temperatura diminui, mais a variável y -> casaco aumenta. A inclinação desse gráfico vai para baixo.

`Covariância:` Mede o grau de dependência, ou relação matemática entre duas variáveis numéricas.

:red_circle: Correlação não é causa, nem sempre a correlação entre variáveis indica que uma causa ou influencia a outra. A causa pode ser elemento do acaso ou é um elemento oculto, que não é mostrado nos dados estudados.

Exemplo: Pessoas mais simpáticas ganham mais votos, ou as pessoas que ganham mais votos se tornam mais simpáticas?

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/94a09f2c-b37c-4637-ad7d-4d87b45aff19)

> Exemplo de aplicação da correlação 👆

***

# ➡️ Coeficiente de determinação  R²

Mostra o quanto o modelo consegue explicar os valores, quanto maior, mais explicativo ele é. Varia de 0 até 1, sempre positivo.

* Só calcular a correlação e elevar ao quadrado.

Exemplo: O custo do plano de saúde de acordo com a idade do paciente. 

-> Correlação: 0,93

-> R²: 0,86

Significa que 86% do custo do plano de saúde pode ser explicado de acordo com a idade dos pacientes. Quer dizer que a variável dependente consegue ser explicada pelas variáveis explanatórias presentes no modelo.
 

***

# ➡️ Previsão

`Linha de tendencia / melhor ajuste:`É uma linha de representação gráfica para indicar o sentido e a direção de dados no gráfico que auxilia a entender seu movimento. Quando o valor de R² = 1, significa que a linha se encaixa perfeitamente nos dados. O valor de R² determina a confiabilidade da linha de tendencia, dizendo se a linha está próxima ou de acordo com os dados do gráfico.

* Como prever: 

> Intersecção + (inclinação * valor a prever)

* Definições:

-> `Resíduos:` Mede-se diminuindo os valores do eixo y até a linha de tendencia, diferença entre o valor da variável real e a reta. Se o resíduo estiver abaixo da reta, seu valor será negativo, acima positivo e em cima = 0.

-> `Valor ajustado:` É o valor no ponto na linha de tendencia.

-> `Outliers:` Eles podem causar problemas no modelo, como diminuição no valor da correlação dos dados. Ai precisa ver se vale a pena, se é necessário para gerar informações precisas, a inclusão desses outliers ou não. Depende do caso.

-> `Estrapolação:` É quando a previsão que a gente quer fazer não está dentro do conjunto de dados que você possui. O algoritmo que fizemos para previsão, vai supor que a linearidade da regressão continua, antes e depois dos dados, quando na verdade a gente não sabe se os dados vão se comportar dessa forma. Ele também depende da avaliação do negócio que estamos lidando.


## Tipos de linhas de tendencia

### Linear

Uma linha de tendência linear é uma linha reta de melhor ajuste que é usada com conjuntos de dados lineares simples. Seus dados serão lineares se o padrão em seus pontos de dados se parecer com uma linha. Uma linha de tendência linear geralmente mostra que algo está aumentando ou diminuindo a uma taxa constante.

No exemplo a seguir, uma linha de tendência linear mostra claramente que as vendas de frigorífico aumentaram consistentemente em um período de 13 anos. Observe que o valor R-quadrado é 0,9036, que é um bom ajuste da linha para os dados.

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/f7bf1267-0f2c-4593-8f49-b3ae6fc66658)



### Logarítmica

Uma linha de tendência logarítmica é uma linha curva de melhor ajuste que é mais útil quando a taxa de alteração nos dados aumenta ou diminui rapidamente e, em seguida, diminui. Uma linha de tendência logarítmica pode usar valores negativos e/ou positivos.

O exemplo a seguir usa uma linha de tendência logarítmica para ilustrar o crescimento de população previsto de animais em uma área de espaço fixo, onde a população foi rebaixada como espaço para os animais diminuiu. Observe que o valor R-quadrado é 0,9407, que é um ajuste relativamente bom da linha para os dados.

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/4066310c-e521-431f-94ad-60c9d3349d58)

### Polinômio

Uma linha de tendência polinomial é uma linha curva usada quando os dados flutuam. É útil, por exemplo, para analisar ganhos e perdas em um conjunto de dados grande. A ordem do polinomial pode ser determinada pelo número de flutuações nos dados ou por quantas curvas (vales e vales) aparecem na curva. Uma linha de tendência polinomial ordem 2 geralmente tem apenas um monte ou vale. A ordem 3 geralmente tem uma ou duas colinas ou vales. A ordem 4 geralmente tem até três.

O exemplo a seguir mostra uma linha de tendência polinomial da Ordem 2 (uma colina) para ilustrar a relação entre a velocidade e o consumo de gasolina. Observe que o valor R-quadrado é 0,9474, que é um bom ajuste da linha para os dados.

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/02b55b8c-0313-4d7b-9384-250893050ec0)

### Energia

Uma linha de tendência de energia é uma linha curva que é melhor usada com conjuntos de dados que comparam medidas que aumentam em uma taxa específica , por exemplo, a aceleração de um carro de corrida em intervalos de um segundo. Você não poderá criar uma linha de tendência de potência se os seus dados contiverem valores nulos ou negativos.

No exemplo a seguir, os dados de aceleração são mostrados plotando a distância em metros por segundos. A linha de tendência de potência demonstra claramente o aumento de aceleração. Observe que o valor R ao quadrado é 0,9923, que é um ajuste quase perfeito da linha para os dados.

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/aa347a82-60f5-4e6a-a8d1-3963241f2af6)

### Exponencial

Uma linha de tendência exponencial é uma linha curva que é mais útil quando os valores de dados sobem ou caem em taxas cada vez mais altas. Você não poderá criar uma linha de tendência exponencial se os seus dados contiverem valores nulos ou negativos.

No exemplo a seguir, uma linha de tendência exponencial é usada para ilustrar a quantidade decrescente de carbono 14 em um objeto à medida que ele idade. Observe que o valor R ao quadrado é 1, o que significa que a linha se encaixa perfeitamente nos dados.

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/72b44937-bb2c-493b-bebd-6c4aa70657eb)

### Média móvel

Uma linha de tendência média móvel suaviza flutuações nos dados para mostrar um padrão ou uma tendência mais claramente. Uma linha de tendência de média móvel usa um número específico de pontos de dados (definidos pela opção Período), as médias e usa o valor médio como um ponto na linha de tendência. Se Period for definido como 2, por exemplo, a média dos dois primeiros pontos de dados será usada como o primeiro ponto na linha de tendência média móvel. A média do segundo e terceiro pontos de dados é usada como o segundo ponto na linha de tendência e assim por diante.

No exemplo a seguir, uma linha de tendência média móvel mostra um padrão no número de casas vendidas em um período de 26 semanas.

![image](https://github.com/kagomechaan/kagomechaan/assets/111253954/64a022f4-ca7a-4819-b71a-98e2dd694cf8)
