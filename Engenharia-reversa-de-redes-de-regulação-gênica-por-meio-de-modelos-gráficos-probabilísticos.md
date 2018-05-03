Este repositório possui uma extensão da biblioteca _pgmpy_ implementada em python. Pgmpy é uma biblioteca que implementa modelos gráficos probabilísticos, em especial o modelo de redes Bayesianas proposto por Koller & Friedman em _Probabilistic Graphical Models: principles and techniques, 2009_. 

A biblioteca foi modificada de modo a permitir algumas funcionalidades extras, entre elas:
1. Implementação do modelo de redes Bayesianas dinâmicas;
1. Alteração do modelo de redes Bayesianas estático a fim de lidar com dados temporais, onde a variável alvo altera seu comportamento no tempo _t_ em decorrência do comportamento de seus pais no tempo $t-1$.
1. Permitir que o usuário adicione um arquivo contendo relações conhecidas entre duas variáveis, e uma pontuação variando de 0 a 1, que indica o quanto estas variáveis estão relacionadas na rede a ser inferida. Esta pontuação contribuirá no processo de inferência de redes, durante o cálculo da melhor estrutura de rede que representa o comportamento dos dados de entrada.
