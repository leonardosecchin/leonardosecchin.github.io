---
layout: archive
title: "Pesquisa Operacional 1"
permalink: /po1/
author_profile: true
---

<!-- ## Horários das aulas -->

<!-- - Terças-feiras de 16:00 as 18:00 (Sala 16 Eixo 3, LABMAT) -->
<!-- - Quintas-feiras de 16:00 as 18:00 (LABMAT) -->


## [Ementa e programa](https://matematicaaplicada.saomateus.ufes.br/sites/matematicaaplicada.saomateus.ufes.br/files/field/anexo/Pesquisa%20Operacional%20I%20-%20DMA11996.pdf)


## Objetivos da disciplina

- Iniciar o/a estudante no estudo dos problemas rotineiros em pesquisa operacional
- Apresentar o método simplex
- Iniciar o/a estudante no uso de pacotes computacionais de resolução de problemas de programação linear

## Textos de referência

- Bazaraa, M. S.; Jarvis, J. J.; Sherali, H. D. Linear Programming and Network Flows. Wiley, 4ed, 2010  
  [[link 1](https://onlinelibrary.wiley.com/doi/book/10.1002/9780471703778)] [[link 2 (1ed de 1977)](https://civil.colorado.edu/~balajir/CVEN5393/lectures/Bazaraa-n-Jarvis.pdf)]
- Goldbarg, M. C.; Luna, H. P. L. Otimização combinatória e programação linear: modelos e algoritmos. Elsevier, 2ed, 2005  
  [[link](https://web.ist.utl.pt/luis.tarrataca/classes/linear_programming/OtimizacaoCombinatoriaeProgramacaoLinear.pdf)]

## Textos complementares

- Luenberguer; Ye. Linear and Nonlinear Programming. Springer, 2008  
  [[link 1](https://link.springer.com/book/10.1007/978-0-387-74503-9)] [[link 2](https://grapr.wordpress.com/wp-content/uploads/2011/09/luenberger-linear-and-nonlinear-programming-3e-springer-2008.pdf)]
- Hillier, F. S.; Lieberman, G. J. Introdução à Pesquisa Operacional. McGraw-Hill, 8ed, 2006
- Maculan, N.; Fampa, M. H. C. Otimização linear. Editora UnB, 2006  
  [[link versão alternativa](http://profs.ic.uff.br/~yuri/pl/Maculan.pdf)]


## Canais de acesso

- E-mail do professor: leonardo.secchin@ufes.br
- Sala do professor: prédio do Departamento de Matemática Aplicada, sala 08


## Formas de avaliação

- testes ou provas escritas, listas de exercícios, trabalhos computacionais ou apresentações orais.


<!--## Avaliações

- **Prova 1**
  - Conteúdo: Manipulação de problemas. Formas padrão e canônica. Resolução geométrica de PLs. Pontos extremos, soluções básicas viáveis. Método simplex. Método simplex em formato de quadro.
  - Valor: 10,0 pontos
  - **Data e local: 30/04 (quinta-feira) no laboratório de matemática computacional (LABMAT)**

- **Prova 2**
  - Conteúdo: Método do grande M, método de 2 fases, ciclagem/degeneração
  - Valor: 10,0 pontos
  - **Data e local: 11/06 (quinta-feira) no laboratório de matemática computacional (LABMAT)**

- **Prova 3**
  - Conteúdo: verificação de conceitos: simplex dual, análise de sensibilidade
  - Valor: 10,0 pontos
  - **Data: 16/07/26 (quinta-feira) no laboratório de matemática computacional (LABMAT)**

- **PROVA FINAL**
  - Conteúdo: toda a matéria
  - Valor: 10,0 pontos
  - **Data: 21/07/26**-->

<!--- **Trabalho**
  - Veja a [descrição dos trabalhos](https://drive.google.com/file/d/1dU8AoopY72hxBZwnUw0L8GtP0EvA1KNw/view?usp=sharing)
  - Valor: 10,0 pontos
  - **Data limite: 10/12/23**
  - Trabalhos por estudante:
    - Trabalho A: João Pedro. [Baixar ZIP](https://drive.google.com/file/d/1d1JNmtltMY1HiTOCGrD1hJ7Rb5-cz3wF/view?usp=sharing)
    - Trabalho B: Kely. [Baixar ZIP](https://drive.google.com/file/d/1_dA2vaVaTaQGKPFU4ZjBo9Z3ptIZ75yc/view?usp=sharing)
    - Trabalho C: Douglas. [Baixar ZIP](https://drive.google.com/file/d/1X_s-8cko_92egBOd5zlYMQ6mC1Flskpj/view?usp=sharing)-->

<!--- **Avaliação 2**
  - FORMA DE AVALIAÇÃO
  - Conteúdo: ----
  - Tarefas: 
  - Valor: 10,0 pontos
  - **Data: ----**-->


## Critérios para aprovação

- Média parcial >= 7,0 —–> aprovado(a) (desde que não reprovado(a) por falta)
- Média parcial < 7,0 —–> Avaliação final (desde que não reprovado(a) por falta). Neste caso, média final >= 5,0 —–> aprovado(a)


## Listas de exercícios

- [LISTA 1 - Método Simplex](https://drive.google.com/file/d/1Q-S_cJb2UAjsDgz6vafGCtqcyGYCfZ4h/view?usp=sharing)
- [LISTA 2 - Métodos do grande M e de duas fases](https://drive.google.com/file/d/1vNDW57C07-qizLZFFIvbpgz0yYlPQ60F/view?usp=sharing)

## Conteúdo

A **referência** para a maioria dos tópicos a seguir é *Bazaraa, M. S.; Jarvis, J. J.; Sherali, H. D. Linear Programming and Network Flows. Wiley, 4ed, 2010*.

**ATENÇÃO:** As seções referem-se à 4a edição, cujo sumário pode ser acessado [neste link](https://drive.google.com/file/d/1KTfWBY58CiISByyr_VypXB2nozzYleb2/view?usp=sharing). **Caso tenha outra edição, confira os títulos.**

<details>
<summary markdown="span">
**Modelos de Programação Linear**
</summary>

1. Exemplos
   1. [Problema de alocação](https://en.wikipedia.org/wiki/Generalized_assignment_problem)
   1. [Problemas de localização de facilidades](https://en.wikipedia.org/wiki/Optimal_facility_location)
   1. [Problems de empacotamento](https://en.wikipedia.org/wiki/Bin_packing_problem)
   1. [Problemas de corte de estoque](https://en.wikipedia.org/wiki/Cutting_stock_problem)
   1. [Problemas de dimensionamento de lotes](https://www.ime.unicamp.br/~mac/db/2011-2S-083552.pdf)
   1. [Problemas de roteamento de veículos](https://en.wikipedia.org/wiki/Vehicle_routing_problem)
   1. [Problemas de controle de estoque](https://en.wikipedia.org/wiki/Inventory_theory)
1. *(seção 1.1)* Manipulação de problemas, formas padrão e canônica
1. *(seção 1.3)* Resolução geométrica

</details>


<details>
<summary markdown="span">
**O Método Simplex**
</summary>

1. *(seção 3.1)* Pontos extremos e otimalidade
1. *(seção 3.2)* Soluções básicas viáveis
1. *(seções 3.3 a 3.6)* Otimalidade e ilimitabilidade
1. *(seção 3.7)* O método Simplex
1. *(seção 3.8)* Método Simplex em formato de quadro

</details>


<details>
<summary markdown="span">
**Solução básica inicial, degeneração e ciclagem**
</summary>

1. *(seção 4.1)* Solução básica inicial
1. *(seção 4.3)* Método do grande M (big-M)
1. *(seção 4.2)* Método de duas fases
1. *(seção 4.6)* Degeneração e ciclagem no método Simplex

</details>


<details>
<summary markdown="span">
**Simplex revisado**
</summary>

1. *(seção 5.1)* O método Simplex revisado

</details>


<details>
<summary markdown="span">
**Dualidade**
</summary>

1. *(seção 6.1)* O problema dual
1. *(seção 6.2)* Relações entre os problemas primal e dual
1. *(seção 6.4)* O método Simplex dual

</details>


<details>
<summary markdown="span">
**Análise de Pós-Otimização**
</summary>

1. *(seção 6.7)* Análise de sensibilidade
   1. Alterando o vetor de custos
   1. Alterando o lado direito das restrições
   1. Alterando a matriz de restrições
   1. Adicionando uma nova variável
   1. Adicionando uma nova restrição. Aplicação na resolução de problemas com variáveis inteiras
1. *(seção 6.8)* Análise paramétrica
   1. Perturbando o vetor de custos
   1. Perturbando o lado direito das restrições

</details>


<details>
<summary markdown="span">
**Aplicações**
</summary>

1. *(seções 10.1 a 10.6)* O Problema do Transporte: propriedades e resolução via método Simplex
1. Uso de pacotes para resolução de problemas da literatura
   1. [Códigos de exemplo do uso do pacote GPLK no Julia](/files/po1/glpk.zip)

</details>

