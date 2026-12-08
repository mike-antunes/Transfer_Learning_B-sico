# Transfer_Learning_Basico

Aqui estar o *[Projeto básico em Transfer Learning](https://github.com/mike-antunes/Transfer_Learning_B-sico/blob/main/transfer_learning_C%C3%A3es_e_Gatos.ipynb)*

A distribuição do treinamento, validação e teste ficou da seguinte maneira abaixo:
<img src="https://github.com/mike-antunes/Transfer_Learning_B-sico/blob/main/img/1.png" />

  
Depois da distribuição, o objetivo foi criar um modelo construído do zero e comparar com um modelo já desenvolvido e pronto como o VGG16 e observar qual teria o maior desempenho. Sem utilizar hiperparâmetros de aprimoramento nos modelos, utilizamos apenas a base dos modelos sem modificações para obter melhores resultados. Foi utilizado como base o meu dataset contendo cães e gatos, os dois modelos fizeram o processo para identificar entre erros e acertos qual das imagens é um cão ou gato.  

  
Observe abaixo a comparação entre os dois modelos utilizados:
<img src="https://github.com/mike-antunes/Transfer_Learning_B-sico/blob/main/img/2.png" />


  Veja a comparação dos indicadores dos dois modelos:
  <img src="https://github.com/mike-antunes/Transfer_Learning_B-sico/blob/main/img/3.png" />

  Podemos observar que o VGG16 por ser um modelo já treinado e mais robusto obteve menos erros e mais acertos para identificação das imagens entre cão e gato. A técnica de Transfer Learning justamente otimiza um modelo que foi treinado por bancos de dados robustos e vastos para aplicar o conhecimento adquirido em nosso dataset, sendo assim, nos ajudando na praticidade de atingir bons números sem a necessidade de criar um modelo do zero passando por diversos treinamentos com milahres de imagens.


Esse modelo base tem muito espaço para modificar hiperparâmetros com o intuito de obter melhores resultados nos acertos e números menores nos erros.
