# Planejamento

- [x] Com base nas contribuições geradas, entender como são construídos os mapas de contribuição e se podemos confiar na sua visualização.
- [x] Replicar as métricas geradas pelo artigo, treinando a Resnet, no dataset do imageNet.
- [x] Verificação das contribuições geradas com patching de neurônios (Pruning).
- [x] Buscar sobre representação de conhecimento nos neurônios (Amostragem, DNN Playground).
- [x] Expandir para Aprendizado por Reforço e Aprendizado não Supervisionado.
- [ ] Expandir para diferentes arquiteturas de redes (Principais: MLP, CNN, RNN, Actor-Critic, Transformers, Autoencoders).
    - [x] Verificar Fluxo com **Mnist - MLP**
    - [x] Verificar Fluxo com **ImageNet - ResNet50**
    - [x] Verificar Fluxo com **Dados Tabulares - MLP**
    - [x] Verificar Fluxo com **CartPole - DQN**
    - [ ] Verificar Fluxo com **CartPole - PPO**
    - [x] Verificar Fluxo com **Clusterização - Autoencoders**
    - [ ] Verificar Fluxo com **Texto - Transformers**

# Testes

1 - Treinar uma rede overfitada e undefitada para verificar como a análise do SAE se comporta dados esses resultados, verificando se podemos usar como base para melhorar a rede.

2 - Conseguir passar o nome do experimento como parâmetro para rodar os testes, criar configs padronizados para adicionar cada tipo de carregamento e somente passar como parâmetro o caminho da config.

3- Testar o funcionamento da análise em cima dos pesos do modelo de uma política treinada para a Synkar e ver se tem os resultados esperados.

4 -

# Reeleitura Causal Interpretation of Neural Networks Computations with Contribution Decomposition

# Passo a passo da implementação

**A partir de train.py**

Passamos os seguintes hyperparâmetros para o metódo **setup.py** abaixo que irá instanciar todas as funções necessárias para inicializar esses parâmetros

1. Parâmetros passados como input no main
    1. learning_type - Se o treinamento do modelo passado será feito de maneira supervisionada, não supervisionada ou por reforço.
    2. checkpoints - checkpoint do modelo treinado a ser salvo no treino.
    3. dataset - Dataset utilizado para treinamento e teste do modelo.
    4. model - Modelo utilizado para o treinamento
    5. loss_type - Tipo de loss utilizada para o treinamento do modelo
    6. optimizer_type - Otimizador utilizado para o treinamento do modelo.
    7. learning_rate - Valor da taxa de aprendizado no treinamento do modelo
    8. n_epochs - número de epochs no treinamento do modelo.
    9. layer_names - nome das câmadas utilizadas no treinamento do modelo
    10. reduction - Redução feita quando aplicamos o IG dentro do modelo e dados de teste.
    11. classes - Classes passadas para o visualizador para demonstrar os efeitos do código
    12. labels - Classes passadas para o visualizador utilizado para o Mnist
    13. ig_batch_size - batch size utilizado no ig é necessário pois o treino com Resnet estourou ele.
2. Inicializamos esses parâmetros dentro de **setup.py**
3. A partir do parâmetro **learning_type** é escolhido o tipo de treinamento, supervizionado, não supervizionado e por reforço.

## Setup.py

Classe de configuração dos parâmetros essenciais tanto para treino quanto visualização.

1. Configuração do **device** como cuda.
2. Configuração do **dataloader** carregando os dados
    1. Normaliza as entradas das imagens e faz um Resize, CenterCrop e RandomResizedCrop para Imagenet.
3. Cria uma classe de nomes, acessa o nome das classes do **Imagenet** e atribuí a variável class_names com elas, ou com as classes passadas por **classes** no construtor.
4. Instância o modelo, podendo ser (**CNN**, **MLP**, **ResNet50**, **Autoencoders** e **DQN**)
5. Instância a Loss (**CrossEntropy**, **SmoothL1**, **MSE**)
6. Instância o Optimizador (**Adam**, **SGD**, **AdamW** )
7. Configura os layers que serão análisados pelo **IG** e **SAE**, além de configurar o modo de redução do **IG**.

## Train

### Supervized_learning.py

1. **Setup** caso não tenha sido feito anteriormente.
2. Acessa o datetime e realiza **wandb_init** com base nele.
3. Treinamento e Teste do modelo em cima do dataset.
    1. Criação da barra de progresso do tqdm com o nome do modelo.
    2. Separação dos dados de treino em **X** e **Y**.
    3. Inferência ao **Modelo**.
    4. Calculo da **loss** e **backpropagation**.
    5. Log das métricas de treino **epochs**, **global_step**, **lr** e **loss**.
    6. Verificação de teste do modelo por **Epoch**.
    7. Inferência no modelo durante o teste.
    8. Calculo da loss multiplicada pelas imagens de teste.
    9. Soma do total predito.
    10. Corretos representam as predições com relação a todos os valores.
    11. Acurácia representa quantidade de números corretos dividido pelo total.
    12. Log de Acurácia e loss de teste.
4. **Finalização do Wandb**
5. Salvamento do modelo no **checkpoint** e criação do diretório

#### **Dúvidas**:

Porque a Entropia Cruzada recebe diretamente os logits e não um vetor depois da **Softmax**?

Resposta: Porque a própria formula da entropia cruzada depende da softmax que é calculada, depois disso tiramos o log desse valor e subtraímos pelo **Logit** associado com o label esperado. Porque se somarmos o valor dos logits em probabilidade e subtraímos do valor original, em um caso ideal o valor da loss é 0

Porque multiplicamos o número de valores corretos por 100 para calcular a **acurácia**?

Resposta: Porque a acurácia é melhor se medida de 0 - 100, antes da multiplicação sua escala era de 0 - 1.