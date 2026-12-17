---
layout: archive
title: "Otimização 1"
permalink: /otimizacao1/
author_profile: true
---

<!--## Horários das aulas

- Segundas-feiras de 16:00 as 18:00 (Sala 07 Eixo 3, LABMAT)
- Terças-feiras de 12:00 as 14:00 (Sala 09 Eixo 3, LABMAT)-->


## [Ementa e programa](http://www.matematicaaplicada.saomateus.ufes.br/sites/matematicaaplicada.saomateus.ufes.br/files/field/anexo/Otimiza%C3%A7%C3%A3o%20I%20-%20DMA11995.pdf)


## Objetivos da disciplina

- Estudar conceitos básicos em programação não linear
- Estudar os fundamentos dos métodos de resolução clássicos para programação não linear, sobretudo sem restrições
- Analisar aspectos teóricos e numéricos dos métodos
- Implementar algoritmos em computador e testá-los em problemas da literatura


## Textos de referência

- Friedlander, A. Elementos de Programação Não-Linear
  [[link 1](https://www.ime.unicamp.br/~friedlan/livro.pdf)] [[link 2 (versão reformulada em inglês)](https://www.pmf.uns.ac.rs/studije/epublikacije/matinf/friedlander_krejic_krklecjerinkic_lectures_fundamentals_numerical_optimization.pdf)]
- Ribeiro, A. A; Karas, E. W. Otimização contínua. Cengage, 2014
  [[link 1](https://www.cengage.com.br/livro/otimizacao-continua/)] [[link 2 (versão alternativa similar)](https://www.ime.unicamp.br/~sandra/MS629/handouts/livro28jul.pdf)]


## Textos complementares

- Luenberguer; Ye. Linear and Nonlinear Programming. Springer, 2008
  [[link 1](https://link.springer.com/book/10.1007/978-0-387-74503-9)] [[link 2](https://grapr.wordpress.com/wp-content/uploads/2011/09/luenberger-linear-and-nonlinear-programming-3e-springer-2008.pdf)]
- Martínez, J. M.; Santos, S. A. Métodos computacionais de otimização
  [[link](https://www.ime.unicamp.br/~sandra/MT601/handouts/MCDO_set2020.pdf)]
- Nocedal, J.; Wright, S. J. Numerical optimization. Springer, 2006
  [[link 1](https://link.springer.com/book/10.1007/978-0-387-40065-5)] [[link 2](https://www.math.kent.edu/~reichel/courses/optimization/Numerical_Optimization.pdf)]
- Izmailov, A.; Solodov, M. Otimização vol 1. SBM


## Canais de acesso

- E-mail do professor: leonardo.secchin@ufes.br
- Sala do professor: prédio do Departamento de Matemática Aplicada, sala 08


## Formas de avaliação

- testes ou provas escritas, listas de exercícios, trabalhos computacionais ou apresentações orais.


<!-- ## Avaliações -->

<!--### Avaliação 1

  - Conteúdo: conceitos básicos, condições de otimalidade para otimização irrestrita, métodos de descida gerais (gradiente, Newton, quase-Newton, método do gradiente espectral)
  - Valor: 10,0 pontos
  - **Data limite: 25/05/26**-->

<!--A avaliação consiste no seguinte:
  - para estudantes de **matemática**: entrega de lista de exercícios **OU** estudo de artigo selecionado.
  - para estudantes de **ciência da computação**: entrega de lista de exercícios **OU** trabalho computacional **OU** estudo de artigo selecionado.

No caso de trabalho computacional e artigo, o(a) estudante será arguido pelo professor individualmente. No caso de artigo, o(a) estudante deverá reproduzir os testes do artigo na medida do possível. Testes adicionais são sempre bem vindos. No caso de artigo, caso a qualidade do trabalho realizado seja excepcional, o(a) estudante poderá ser dispensado de novas avaliações. **Não é preciso estudar/reproduzir os teoremas de convergência**.

- **Lista de exercícios**
  - exercícios 2.5, 2.10, 2.12, 2.17, 4.2, 4.8, 6.4, 6.9 do [livro de Ana Friedlander](https://www.ime.unicamp.br/~friedlan/livro.pdf)
  - exercícios 3, 4, 6, 16, 19 da Lista 1
  - exercícios 3, 5, 9(b-e) da Lista 3

- **Trabalhos computacionais**
  1. Método do gradiente espectral: [descrição](https://drive.google.com/file/d/1peXtd38yV7RDbVAqRp0NFCEu06RCLoJI/view?usp=sharing); [código base](/files/otim1/gradiente_newton.zip)
  1. Método dos gradientes conjugados: [descrição](https://drive.google.com/file/d/1MnXOSK4mQs5rVvqPdjBzfA6tTMYreLOq/view?usp=sharing); [código base](/files/otim1/gc.jl)

- **Artigos selecionados** (caso não consiga baixar, envie email para secchinleo@gmail.com solicitando o PDF)
  1. [Liang, Xu, Bao, Quan, Ji. Barzilai–Borwein-based adaptive learning rate for deep learning. Pattern Recognition Letters 128:197-203, 2019](https://doi.org/10.1016/j.patrec.2019.08.029)  
  Este artigo apresenta um método tipo gradiente espectral (também chamado de Barzilai-Borwein na literatura) para treinamento de redes neurais no contexto do aprendizado de máquina supervisionado. Caso use o Julia, *datasets* para aprendizado de máquina podem ser obtidos via os pacotes [`MLDatasets.jl`](https://github.com/JuliaML/MLDatasets.jl) ou [`OpenML.jl`](https://github.com/JuliaAI/OpenML.jl).

  1. [Luengo, Raydan. Gradient method with dynamical retards for large-scale optimization problems. Eletronic Transactions on Numerical Analysis 16:186-193, 2003](https://etna.ricam.oeaw.ac.at/volumes/2001-2010/vol16/abstract.php?pages=186-193)  
  Este artigo apresenta um método tipo gradiente com passos de retardo ao estilo do gradiente espectral. Os problemas da Tabela 4.1 do artigo estão disponíveis no Julia via pacote [`NLSProblems.jl`](https://github.com/JuliaSmoothOptimizers/NLSProblems.jl). A correspondência entre esses problemas e os códigos do pacote pode ser consultada [neste link](https://jso.dev/NLSProblems.jl/stable/reference/) (busque pelo nome do problema).

  1. [Dai, Yuan, Yuan. Modified Two-Point Stepsize Gradient Methods for Unconstrained Optimization. Computational Optimization and Applications 22:103-109, 2002](https://doi.org/10.1023/A:1014838419611)  
  Este artigo descreve a interpolação quadrática como vista em aula e propõe ainda uma interpolação cúbica para cálculo do tamanho do passo no método do gradiente. Essas técnicas são combinadas em uma busca linear não monótona usando o máximo. Os problemas da Tabela 1 do artigo estão disponíveis no Julia via pacote [`NLSProblems.jl`](https://github.com/JuliaSmoothOptimizers/NLSProblems.jl). A correspondência entre esses problemas e os códigos do pacote pode ser consultada [neste link](https://jso.dev/NLSProblems.jl/stable/reference/) (busque pelo nome do problema).

  1. [Martínez, Pilotta, Raydan. Spectral Gradient Methods for Linearly Constrained Optimization. Journal of Optimization Theory and Applications 125:629–651, 2005](https://doi.org/10.1007/s10957-005-2093-3)  
  Este artigo apresenta um método gradiente espectral para minimização de funções sujeitas à restrições lineares. O problema usado nos testes pode ser implementado usando o pacote de modelagem [`JuMP.jl`](https://github.com/jump-dev/JuMP.jl), e convertido para a estrutura [`NLPModels.jl`](https://github.com/JuliaSmoothOptimizers/NLPModels.jl) através do pacote [`NLPModelsJuMP.jl`](https://github.com/JuliaSmoothOptimizers/NLPModelsJuMP.jl) como feito no curso (veja [tutorial](https://github.com/leonardosecchin/tutorial_Julia)). Desta forma, derivadas são calculadas automaticamente.

  1. [Luengo, Raydan, Glunt, Hayden. Preconditioned spectral gradient method. Numerical Algorithms 30:241–258, 2002](https://doi.org/10.1023/A:1020181927999)  
  Neste artigo é proposto uma modificação do método do gradiente espectral em que a direção do gradiente é "corrigida" por uma aproximação da Hessiana da função objetivo. É obrigatório reproduzir **apenas** os testes da seção 4.1, cujos problemas estão disponíveis no Julia via pacote [`NLSProblems.jl`](https://github.com/JuliaSmoothOptimizers/NLSProblems.jl). A correspondência entre os problemas da Tabela 1 do artigo e os códigos do pacote pode ser consultada [neste link](https://jso.dev/NLSProblems.jl/stable/reference/) (busque pelo nome do problema).-->

<!--### Avaliação 2

  - Conteúdo: verificação de conceitos sobre otimização com e sem restrições
  - Valor: 10,0 pontos
  - **Data: 14/07/26**-->

<!--- **Avaliação 1**
  - **Lista de exercícios**
  - Conteúdo: conceitos básicos, condições de otimalidade para otimização irrestrita
  - **TAREFAS A SEREM ENTREGUES:**
    - exercícios 2.5, 2.10, 2.12 do livro de Ana Friedlander
    - exercícios 2, 3, 4, 5, 6, 8, 16, 19 da Lista 1
  - Valor: 10,0 pontos
  - **Data limite: 10/05/24**

- **Avaliação 2**
  - **Lista de exercícios**
  - Conteúdo: métodos de descida gerais (gradiente, Newton, quase-Newton, método do gradiente espectral)
  - **TAREFAS A SEREM ENTREGUES:**
    - exercícios 4.2, 4.8, 6.4, 6.9 do livro de Ana Friedlander
    - exercícios 2, 3, 5, 8(e), 9, 10, 14(e,f,g) da Lista 3
  - Valor: 10,0 pontos
  - **Data limite: 07/06/24**

- **Avaliação 3**
  - **Lista de exercícios e trabalho computacional**
  - Conteúdo: convexidade, método do gradiente espectral, otimização restrita
  - Valor: 10,0 pontos
  - **TAREFAS A SEREM ENTREGUES:**
    - exercícios 2, 5, 10 da Lista 2
    - exercícios 13.6, 13.13 do livro de Ana Friedlander
    - exercícios 2, 3, 5 da Lista 4
    - faça o trabalho computacional referente ao método do gradiente espectral: [descrição](https://drive.google.com/file/d/1peXtd38yV7RDbVAqRp0NFCEu06RCLoJI/view?usp=sharing); [código base](/files/otim1/gradiente_newton.zip)
  - **Data limite: 23/08/24**-->

<!-- - **Avaliação 4** -->
<!--   - **Lista de exercícios** -->
<!--   - Conteúdo: otimização com restrições; método de restrições ativas -->
<!--   - Valor: 10,0 pontos -->
<!--   - **TAREFAS A SEREM ENTREGUES:** -->
<!--     - exercícios 13.1, 13.6, 13.13 (livro de Ana Friedlander) -->
<!--     - exercícios 2, 3, 8 ([Lista 4](https://drive.google.com/file/d/1OD83-5-rjmD8pVqrVnYFY_MPuUpoD6e6/view?usp=sharing)) -->
<!--   - **Data: --** -->
<!--   - *Entregar resolução por escrito* -->

<!--- **PROVA FINAL**
  - **Prova escrita**
  - Conteúdo: toda a matéria
  - Valor: 10,0 pontos
  - **Data: --**-->


## Critérios para aprovação

- Faltas acima de 25% da carga horária –> reprovado(a) por falta
- Média parcial >= 7,0 —> aprovado(a) (desde que não reprovado(a) por falta)
- Média parcial < 7,0 —> Avaliação final (desde que não reprovado(a) por falta). Neste caso, média final >= 5,0 —> aprovado(a).


## Listas de exercícios

- [LISTA 1 – Conceitos básicos, otimização irrestrita](https://drive.google.com/file/d/1yV6DClaPT3zCmB1JkfnVq_j4g77-8EJU/view?usp=sharing)
- [LISTA 2 – Convexidade](https://drive.google.com/file/d/1dtHGGeXg4Sn4qz-3PeWBFdQvG9C5mucq/view?usp=sharing)
- [LISTA 3 – Métodos para otimização sem restrições](https://drive.google.com/file/d/1_SjC-bMI8S4rQViRZ5LZe1Ef4oad1jwv/view?usp=sharing)
- [LISTA 4 – Otimização com restrições](https://drive.google.com/file/d/1OD83-5-rjmD8pVqrVnYFY_MPuUpoD6e6/view?usp=sharing)


## Trabalhos computacionais

- Método dos gradientes conjugados: [descrição](https://drive.google.com/file/d/1MnXOSK4mQs5rVvqPdjBzfA6tTMYreLOq/view?usp=sharing); [código base](/files/otim1/gc.jl)
- Método do gradiente espectral: [descrição](https://drive.google.com/file/d/1peXtd38yV7RDbVAqRp0NFCEu06RCLoJI/view?usp=sharing); [código base](/files/otim1/gradiente_newton.zip)
<!-- - Quase-Newton (BFGS) globalizado: [descrição](https://drive.google.com/file/d/1v6_Ka1Tj5MJs2qiwNSsZ7ICzbAXA0fMz/view?usp=sharing); [código base](/files/otim1/gradiente_newton.zip) -->


## Material

<details>
<summary markdown="span">
**Conceitos básicos**
</summary>

*Referência principal:* [Friedlander, A. Elementos de Programação Não-Linear](https://www.ime.unicamp.br/~friedlan/livro.pdf) **(capítulo 1)**

- [**ANOTAÇÕES** - Conceitos básicos](/files/otim1/1.Conceitos_basicos.pdf)
- [VÍDEO: Uma visão geral da otimização - fala do prof. Jose Mario Martinez (Unicamp)](https://www.facebook.com/IMECCUnicampBR/videos/1925349244449867/)

</details>


<details>
<summary markdown="span">
**Otimização sem restrições**
</summary>

*Referência principal:* [Friedlander, A. Elementos de Programação Não-Linear](https://www.ime.unicamp.br/~friedlan/livro.pdf) **(capítulo 2)**
*Referência complementar:* [Ribeiro, A. A; Karas, E. W. Otimização contínua. Cengage, 2014](https://www.ime.unicamp.br/~sandra/MS629/handouts/livro28jul.pdf) **(capítulo 2)**

- [**ANOTAÇÕES** - Otimização sem restrições](/files/otim1/2.Otimizacao_sem_restricoes.pdf)

</details>


<details>
<summary markdown="span">
**Convexidade**
</summary>

*Referência principal:* [Friedlander, A. Elementos de Programação Não-Linear](https://www.ime.unicamp.br/~friedlan/livro.pdf) **(capítulo 3)**
*Referência complementar:* [Ribeiro, A. A; Karas, E. W. Otimização contínua. Cengage, 2014](https://www.ime.unicamp.br/~sandra/MS629/handouts/livro28jul.pdf) **(capítulo 3)**

- [**ANOTAÇÕES** - Convexidade](/files/otim1/3.Convexidade.pdf)

</details>


<details>
<summary markdown="span">
**A linguagem de programação Julia**
</summary>

Julia é uma linguagem de programação de alto nível criada em 2012 que implementa várias ferramentas para uso geral em matemática aplicada. Em particular, Julia possui várias ferramentas para otimização. É muito parecida com o Matlab, portanto os códigos são fáceis de entender. Os trabalhos computacionais desta disciplina serão feitos em Julia.

**Para uma introdução ao Julia e seu uso em otimização, acesse [este link](/julia/).**

</details>

<!-- ## Métodos para otimização sem restrições -->


<details>
<summary markdown="span">
**Métodos de descida gerais**
</summary>

   *Referência principal:* [Friedlander, A. Elementos de Programação Não-Linear](https://www.ime.unicamp.br/~friedlan/livro.pdf) **(seção 6.1)**
   *Referência complementar:* [Martínez, J. M.; Santos, S. A. Métodos computacionais de otimização](https://www.ime.unicamp.br/~sandra/MT601/handouts/MCDO_set2020.pdf) **(seção 6.1)**

   - [**ANOTAÇÕES** - Métodos de descida gerais](/files/otim1/4.1.Metodos_descida_gerais.pdf)
   - [**ANOTAÇÕES** - Convergência dos métodos de descida](/files/otim1/4.3.Convergencia_metodos_descida.pdf) (baseado no Teorema 6.1.6 da referência complementar)
   - *Código do método do gradiente com busca linear inexata - veja seção "Códigos em Julia"*

</details>


<details>
<summary markdown="span">
**Método de Newton**
</summary>

   *Referência principal:* [Friedlander, A. Elementos de Programação Não-Linear](https://www.ime.unicamp.br/~friedlan/livro.pdf) **(capítulo 5, seção 6.2)**
   *Referência complementar:* [Martínez, J. M.; Santos, S. A. Métodos computacionais de otimização](https://www.ime.unicamp.br/~sandra/MT601/handouts/MCDO_set2020.pdf) **(seção 6.1)**

   - [**ANOTAÇÕES** - Método de Newton](/files/otim1/4.2.Metodo_de_Newton.pdf)
     - Leitura interessante: [Artigo sobre o desenvolvimento da ideia Newtoniana ao longo dos anos (download acessando pela Universidade)](https://doi.org/10.1007/978-3-319-94015-1_9)
   - [**ANOTAÇÕES** - Convergência global vs local](/files/otim1/4.4.Convergencia_global_vs_local.pdf)
   - [**ANOTAÇÕES** - Convergência dos métodos de Newton e Newton globalizado](/files/otim1/4.5.Convergencia_Newton.pdf)
   - *Código dos métodos de Newton e Newton globalizado - veja seção "Códigos em Julia"*

</details>


<details>
<summary markdown="span">
**Métodos quase-Newton**
</summary>

   *Referência principal:* [Martínez, J. M.; Santos, S. A. Métodos computacionais de otimização](https://www.ime.unicamp.br/~sandra/MT601/handouts/MCDO_set2020.pdf) **(seção 6.3)**
   *Referência complementar 1:* [Friedlander, A. Elementos de Programação Não-Linear](https://www.ime.unicamp.br/~friedlan/livro.pdf) **(seção 6.1)**
   *Referência complementar 2:* Ribeiro, A. A; Karas, E. W. Otimização contínua. Cengage, 2014 **(seção 5.4 do livro publicado pela Cengage)**

   - [**ANOTAÇÕES** - Métodos quase-Newton tipo secante](/files/otim1/4.7.Quase-Newton.pdf)

</details>


<details>
<summary markdown="span">
**Método do gradiente espectral**
</summary>

   *Referência principal:* [TCC de Elivandro Oliveira Grippa](/files/ic-tcc/TCC_Elivandro_Grippa.pdf) **(seção 3.4)**

   - [**ANOTAÇÕES** - Método do gradiente espectral](/files/otim1/4.8.Gradiente_espectral.pdf)

</details>


<details>
<summary markdown="span">
**Método dos gradientes conjugados para minimização de quadráticas**
</summary>

   *Referência principal:* Ribeiro, A. A; Karas, E. W. Otimização contínua. Cengage, 2014 **(seção 5.3 do livro publicado pela Cengage)**

   - [**ANOTAÇÕES** - Método dos gradientes conjugados](/files/otim1/4.6.Gradientes_conjugados.pdf)

</details>


<details>
<summary markdown="span">
**Otimização com restrições**
</summary>

*Referência principal:* [Friedlander, A. Elementos de Programação Não-Linear](https://www.ime.unicamp.br/~friedlan/livro.pdf) **(seções 13.1 e 13.2)**

- [**ANOTAÇÕES** - Otimização com restrições; condições de Karush-Kuhn-Tucker (KKT)](/files/otim1/5.Otimizacao_com_restricoes-KKT.pdf)

</details>


<details>
<summary markdown="span">
**Métodos para otimização com restrições lineares**
</summary>

*Referência principal:* [Friedlander, A. Elementos de Programação Não-Linear](https://www.ime.unicamp.br/~friedlan/livro.pdf)

- [**ANOTAÇÕES** - Minimização com restrições lineares de igualdade (método do gradiente projetado para restrições lineares)](/files/otim1/6.1.Min_restricoes_lineares_igualdade.pdf)
- [**ANOTAÇÕES** - Minimização com restrições lineares de desigualdade; método das restrições ativas](/files/otim1/6.2.Min_restricoes_lineares_desig-restricoes_ativas.pdf)

</details>


<details>
<summary markdown="span">
**Métodos para otimização com restrições gerais**
</summary>

*Referência principal 1:* [Friedlander, A. Elementos de Programação Não-Linear](https://www.ime.unicamp.br/~friedlan/livro.pdf)
*Referência principal 2:* [Martínez, J. M. Otimização prática usando o Lagrangiano aumentado](http://www.ime.unicamp.br/~martinez/lagraum.pdf) **(capítulo 2)**
*Referência complementar:* [Martínez, J. M.; Santos, S. A. Métodos computacionais de otimização](https://www.ime.unicamp.br/~sandra/MT601/handouts/MCDO_set2020.pdf)

- [**ANOTAÇÕES** - Penalização externa](/files/otim1/6.3.Penalizacao_externa.pdf)
- [**ANOTAÇÕES** - Penalização interna](/files/otim1/6.5.Penalizacao_interna.pdf)
- [**ANOTAÇÕES** - Programação Quadrática Sequencial (SQP, do inglês) - algoritmo básico](/files/otim1/6.6.SQP.pdf)
- [**ANOTAÇÕES** - Pontos interiores para problemas com restrições lineares](/files/otim1/6.7.Pontos_interiores_para_PL.pdf)
- [**ANOTAÇÕES** - SQP para restrições não lineares de igualdade e desigualdade](/files/otim1/6.8.SQP_subprob_IP.pdf)

</details>


## Tópicos extras

<details>
<summary markdown="span">
**Introdução à complexidade de algoritmos**
</summary>

- [**ANOTAÇÕES** - Método do gradiente com passo constante e sua análise de complexidade](/files/otim1/4.9.Gradiente_passo_cte.pdf)

</details>


<details>
<summary markdown="span">
**Breve introdução à otimização aplicada ao aprendizado de máquina supervisionado**
</summary>

1. [Introdução](/files/topicospo/ML_1-intro.pdf)
1. [Método do gradiente incremental](/files/topicospo/ML_2-incremental.pdf)
1. [Um pouco de probabilidade](/files/topicospo/ML_3-prob.pdf)
1. [Método do gradiente estocástico (SG) e variantes](/files/topicospo/ML_4-sg.pdf)
1. [Convergência do método do gradiente estocástico para funções convexas](/files/topicospo/ML_5-convergencia_sg.pdf)
1. [Treinamento de redes neurais multicamadas tipo *feedfoward*, *backpropagation*](/files/topicospo/ML_6-treinamento.pdf)
1. Experimentos numéricos
   - [Método do gradiente clássico, incremental e estocástico](/files/topicospo/ML_ionosphere.zip)
   - Um pacote para aprendizado de máquina em Julia: [Flux.jl](https://fluxml.ai/)
   - [Código exemplo de uso do **Flux** no *dataset* MNIST](/files/topicospo/ex_flux.jl)
   - Sobre o *dataset* MNIST: [wikipedia](https://en.wikipedia.org/wiki/MNIST_database)
1. [EXERCÍCIOS](https://drive.google.com/file/d/1HxhG4-H8jXr-VpQzZl2LigfqgvXko5IR/view?usp=sharing)
1. Referências:
   - Bottou, L; Curtis, F. E.; Nocedal, J. Optimization Methods for Large-Scale Machine Learning. SIAM Rev., 60(2), 223-311 (2018). [artigo revista](https://doi.org/10.1137/16M1080173); [PDF acesso livre](https://arxiv.org/abs/1606.04838)
   - *(introdução gradiente incremental -- seção 2.1.5)* Bertsekas, D. P. Convex Optimization Algorithms. Athena Scientific, 2015.
   - *(gradiente incremental/estocástico e convergência -- seções 8.3, 8.4)* Beck, A. First-Order Methods in Optimization. MOS-SIAM Series on Optimization, SIAM, 2017.
   - [Livro on-line "Neural Networks and Deep Learning"](http://neuralnetworksanddeeplearning.com/)

Para mais informações, veja o Tópico 5 [deste link](/topicospo).

</details>


<details>
<summary markdown="span">
**Método do gradiente projetado para restrições convexas quaisquer**
</summary>

- [**ANOTAÇÕES** - Método do gradiente projetado para restrições convexas quaisquer](/files/otim1/6.9.Gradiente_projetado.pdf)

</details>


<details>
<summary markdown="span">
**Comparação do desempenho de diferentes algoritmos**
</summary>

*Referência 1:* Ribeiro, A. A; Karas, E. W. Otimização contínua. Cengage, 2014 **(seção 6.3 do livro publicado pela Cengage)**
*Referência 2:* Dolan, Elizabeth D.; Moré, Jorge J. Benchmarking optimization software with performance profiles. Math. Program., Ser. A 91: 201-213 (2002). [artigo revista](https://doi.org/10.1007/s101070100263); [PDF acesso aberto](https://arxiv.org/abs/cs/0102001)

- [**ANOTAÇÕES**](/files/topicospo/performance_profiles.pdf) - Perfis de desempenho segundo Dolan e Moré e comentários sobre contagem de tempo de execução
  - [BenchmarkProfiles.jl](https://github.com/JuliaSmoothOptimizers/BenchmarkProfiles.jl) - gerando perfis de desempenho com o Julia
- [EXERCÍCIOS](https://drive.google.com/file/d/1VyF2i9UsLfe_OXj2JdBOaRiyYVvvEHH-/view?usp=sharing)

</details>


## Códigos em Julia

*Obs: Em novas versões de um pacote, comandos antigos podem deixar de funcionar. Logo, caso algum código apresente erro, pode ser devido à comandos obsoletos. Avise-me para que eu atualize os códigos.*

- [Métodos do gradiente, Newton e Newton globalizado, com funções para testes](/files/otim1/gradiente_newton.zip)
- ["Pré-implementação" do método de gradientes conjugados para quadráticas, com função para testes](/files/otim1/gc.jl)
- [Ilustra a necessidade da condição do ângulo no método geral de descida](/files/otim1/condicao_angulo.jl)
- [Gráfico que ilustra as diferentes ordens de convergência](/files/otim1/ordem_conv.jl)


<!--## Vídeos sobre Otimização

- [IMECC Unicamp no facebook](https://www.facebook.com/IMECCUnicampBR/videos/1925349244449867/)
- [Grupo de Otimização IMECC Unicamp](http://www.ime.unicamp.br/~martinez/seminarios.html)-->
