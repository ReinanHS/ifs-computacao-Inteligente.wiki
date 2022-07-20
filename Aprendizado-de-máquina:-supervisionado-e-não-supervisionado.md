## Aprendizagem supervisionado 

A aprendizagem supervisionada é um modelo onde é fornecido um conjunto de dados rotulados que já passaram por uma supervisão humana. Desta forma é possível saber qual é a nossa saída correta. Pois os dados já foram validados por um humano e com isso podemos garantir que as informações de saída estejam corretas.

### Tipos de problemas:

- Classificação 
- Regressão (Seria algo como a previsão de um valor)

Este método só funcionará se você tiver um humano para ajudá-lo a configurar o rótulo. Ou seja, na "classificação" deve haver um conjunto de dados previamente configurado com os rótulos já classificados.

## Aprendizagem não Supervisionado

### Definição

O aprendizado não supervisionado possui dados não rotulados que o algoritmo deve tentar entender por conta própria. A máquina agrupa as coisas de acordo com semelhanças, encontrando estruturas e padrões ocultos em dados não rotulados.

### Caraterísticas:

- Agrupamento de padrões.
  - Cores.
  - Tamanhos.
  - Formas e diferenças.
- Não existe caminho certo ou errado.
- Não há resultados, apenas uma análise pura dos dados.
- Não tem a necessidade de uma supervisão humana.

### Principais tipos de algoritmos e técnicas de aprendizado não supervisionado

**Clusterização**: Clusterizar nada mais é do que agrupar. Logo, o objetivo desse tipo de algoritmo é agrupar dados semelhantes. 

Os clusters buscam determinar muito bem onde um agrupamento começa e onde termina. A principal característica é que os conjuntos são diferentes entre si, mas têm elementos com algum aspecto em comum — como a proximidade no gráfico.

![data-science](https://blog.somostera.com/hs-fs/hubfs/Blog_free_images/input-output-data-science.png?width=724&name=input-output-data-science.png)

Fonte da imagem: [Somostera](https://blog.somostera.com/data-science/clusteriza%C3%A7%C3%A3o-de-dados)

### K-means

Uma das técnicas mais famosos de aprendizagem não supervisionado é o K-means. Esse método de clusterização particiona objetos de dados em k-grupos. O agrupamento é feito por meio do cálculo da distância entre os objetos, de forma que cada elemento pertence ao grupo mais próximo da média da sua centroide, ou seja, mais similar a ele.

![image](https://user-images.githubusercontent.com/28494067/179872227-e4477ec0-e818-4a50-a0fa-73d42b0268d1.png)

Por exemplo:

- Fotos que contêm a mesma pessoa, similar ao que ocorre no Google Fotos.
- Consumidores que possuem o mesmo perfil

### Onde pode ser utilizado

1. Detecção de anomalias (petróleo no mar).
1. Segmentação de imagens. (Google imagens)
1. Análise de redes sociais.
1. Segmentação de clientes.

### Vantagens

- Menor complexidade.
- Ocorre em tempo real.
- Muitas vezes, é mais fácil obter dados não rotulados.

### Desvantagens

- Menos precisão dos dados.
- Você não pode ser muito específico.
- Os resultados da análise não podem ser determinados.

## Referencias

- https://www.tibco.com/pt-br/reference-center/what-is-unsupervised-learning
- https://youtu.be/KhrZYz-7uYQ
- https://medium.com/opensanca/aprendizagem-de-maquina-supervisionada-ou-n%C3%A3o-supervisionada-7d01f78cd80a
- https://didatica.tech/aprendizado-supervisionado-ou-nao-supervisionado/
- https://blog.somostera.com/data-science/clusteriza%C3%A7%C3%A3o-de-dados