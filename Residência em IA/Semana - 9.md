# Resumo

Durante a primeira semana fiz a leitura dos temas de publicação dentro das conferências passadas, procurando por temas importantes, relevantes e interessantes, diante disso, percebi que grande parte da minha curiosidade vem do entendimento sobre como redes neurais funcionam. Chegando o tema de Explicabilidade de Redes Neurais. Porque, eu gostaria de entender quando uma rede neural está aprendendo em cima dos dados de treinamento e o que faz ela tomar certas decisões de escolha, que culminam na sua resposta, e com isso, conseguir identificar e corrigir as partes da arquitetura que fazem com que a rede tenha uma performance ruim.

Depois de definido o tema, comecei o estudo pelos fundamentos, de Aprendizado por Reforço, lendo sobre artigos fundacionais e passando por algotimos e técnicas de RL. Que permitem realizar tarefas e resolver problemas atuais.

Depois de realizar esse estudo, eu fiz um outro estudo, agora sobre Redes Neurais, em que pesquisei duas coisas principais, Fundamentos e Arquiteturas, em que entendi sobre como se deu a ideia das MLPs, assim como algumas arquiteturas que evoluíram em cima das redes que existiam antigamente.

Explorei um pouco sobre o tema de Generalização em modelos treinados com RL, no entanto, percebi que somente medindo a capacidade do meu modelo de generalizar para dados que não foram vistos não me dá o poder para conseguir identificar porque esse modelo está falhando.

Por isso, parti para Explicabilidade de Redes Neurais (ainda tenho que verificar exatamente como justificar a inclusão do RL), mas gostaria de melhorar a análise do modelo para a escolha das suas ações, permitindo que um engenheiro de IA por meio dessa explicabilidade consiga melhorar o modelo desenvolvido.

Percebi que Explicabilidade tem algumas diferenças com relação a Interpretabilidade e que meu tema se encaixa um pouco melhor na Explicabilidade de modelos, porque, o primeiro se refere a explicação de resultados de um modelo local ou globalmente,  
O segundo se refere ao entendimento do funcionamento da arquitetura dos modelos, como o motivo da rede conseguir classificar um dígito.

Durante a semana atual foquei no estudo do repositório e funcionamento da solução para interpretar modelos que recebem imagem como input, no artigo de referência escolhido pela ICLR (International Conference of Learning Representations), chamado de CODEC_ICLR. Para ajudar no meu estudo durante a semana fiz a leitura dos artigos que fundamentam o que o artigo base implementa, todos focados em análises de Interpretabilidade de modelos **Post_hoc**

# Planejamento

## Geral

- [ ] Procurar como eu poderia representar de forma visual o conhecimento que um neurônio representa (Visualizing Gradientes, DNN Playground)
- [ ] Encontrar um trabalho que pretendo me basear principalmente para isso.
- [x] Criar um repositório para Residência em IA e utilizar repositórios que vou utilizar como submodulos desse repo (Se precisar)
- [x] Organizar em um único script de execução da análise de Contribuição dos neurônios
- [x] Criar um script base em que vou armazenar os algoritmos para cada metódo de treinamento (SL, NSL e RL).
- [x] Criar um script padrão de treinamento para cada tipo de aprendizado.
- [ ] Pesquisar alguma forma de conseguir unir o treinamento com a análise de contribuição e a representação do conhecimento do neurônio dentro de uma visualização. (Manim, Seaborn...)
- [x] Estudar sobre SAE, Artigos que elenquei como base para Contribuição de Neurônios.

## Residencia_Explicabilidade

- [x] Separar os chats pelo tipo, como model, fixed.
    
- [x] Verificar se a acuracia foi testada e executada corretamente, imagino que o que está errado seja a execução dentro do wandb que está prejudicando a visualização.
    
- [x] Melhorar a formatação e logging do tdqm. Testandos os steps e verificando outras maneiras de fazer.
    
- [x] Alterar o teste para que rode depois de cada train.
    
- [x] Permitir com que o modelo, criterion e otimizador sejam configuráveis como parâmetros passados pelo main, além disso, passar os parâmetros iniciais no config fixos no começo.
    

# Repositório

Foi criado um repositório para adicionar os códigos referentes ao tema da residência **[Residencia_Explicabilidade]()**

## Setup

Criação de funções padrão para o carregamento do **Dataset**, **Modelo**, **Loss**, **Otimizador**, **Wandb**

**Dataset** - **Mnist** **Modelo** - **CNN** e **MLP** **Loss** - **CrossEntropy** **Otimizador** - **Adam** e **SGD**

# Treinamento

**Aprendizado Supervisionado**

Criação de um código que realiza o treinamento de um modelo especificado de forma Supervisionada e teste desse modelo, em cima do dataset **Mnist**, realizando o log das métricas dentro do wandb

## Contribuições de neurônios

Implementação do código do artigo **Causal Interpretation of Neural Networks Computations with Contribution Decomposition** chamado de Codec_ICLR, no qual:

1. Utilizamos **Integrated Gradients** (técnica do artigo **Axiomatic Attribution for Deep Networks**) para encontrar os neurônios de uma câmada que mais contribuíram para classificar uma classe considerando a sua imagem de input.
2. Utilizamos **Sparse Autoencoders** (SAE) com o objetivo de reconstruir as contribuições encontradas pelo **IG** em uma dimensão maior. Fazendo isso conseguimos treinar o modelo para aprender os modos que a rede análisada utiliza para conseguir classificar as imagens (modos representam conjuntos de neurônios).
3. Com isso conseguimos reconstruir os pixels que os neurônios de determinado modo utilizam para realizar a sua classificação e verificamos onde a rede mais presta atenção, com esses **Mapas de contribuição**.

## Funcionamento - anotações importantes

O wandb troca a organização autômaticamente pela entidade passada dentro do init, por isso que funciona desse jeito.

Para conseguir monitorar o progresso do treinamento pelo terminal, utilizamos a biblioteca tqdm, que significa progresso em Arabe.

Lembrar de alterar o estilo do matplotlib: plt.style.use('Solarize_Light2')

Testei o funcionamento dos otimizadores **Adam** e **Stocastic Gradient Descent*** o adam otimizou extremamente mais rápido.

Fiz uma limpeza do código e formatação do repositório com a funcionalidade de análise de contribuições funcionando corretamente para modelos de **MLP**, e **CNN** treinados com aprendizado supervisionado e verificando a correlação entre eles utilizando autoencoders esparsos.

Checkbox adicionada com cntl + L

## Dúvidas do desenvolvimento

Teste com variações com **watch -n 1 nvidia-smi**, o valor de Custo computacional na GPU ficou variando de 2% a 8%.

# Artigos Lidos

## Reducing the Dimensionality of Data with Neural Networks - (G. Hinton et al. 2006)

## Axiomatic Attribution for Deep Networks (Sundararajan et al. 2017)

## Towards Automated Circuit Discovery for Mechanistic Interpretability (Conmy et al. 2023)