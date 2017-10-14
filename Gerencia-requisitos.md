# Gerência Interna de Requisitos

##  Índice

[1. Introdução](#1-introdução)

[2. Atributos dos Requisitos](#2-atributos-dos-requisitos)

[3. Identificador](#2-identificador)

[4. Prioridade](#4-prioridade)

[5. Rastreabilidade](#5-rastreabilidade)

[6. Backlogs](#6-backlogs)

----

## 1. Introdução

<p align="justify"> &emsp;&emsp; Gerenciar um projeto de software é essencial para o sucesso do mesmo, visto que a Métodologia Ágil prega que a adaptação às mudanças é essencial.</p>

<p align="justify"> &emsp;&emsp; Apesar de não ter um processo bem definido de Engenharia de Requisitos, a equipe do Legal Labs organiza os mesmos utilizando alguns atributos para facilitar na hora do desenvolvimento.</p>

## 2. Atributos dos Requisitos
<p align="justify"> &emsp;&emsp; Atributos de requisito são características de um requisito que se dá a partir de um dado padrão. Para identificar os requisitos em todos os níveis serão utilizados os atributos descritos abaixo.</p>

- Identificador
- Prioridade
- Estado

<p align="justify"> &emsp;&emsp; Dois dos atributos essenciais dos requisitos nos principios ágeis não são utilizados pela empresa, que são <b>Estabilidade</b> e <b>Risco</b>.</p>

## 3. Identificador
	
<p align="justify"> &emsp;&emsp; Este atributo define qual é o nível de abstração do requisito e qual seu identificadorúnico, o que permite identifica-lo e destingui-lo dos demais requisitos.</p>

- Ex: EP 1, FT 5, US 153.

## 4. Prioridade
	
<p align="justify"> &emsp;&emsp; Este atributo é utilizado para determinar a importância de um requisito, levandoem conta o funcionamento ideal do sistema, e determinar sua prioridade na execução.Para esse atributo existe as possíveis opções:</p>

- **Essencial:** Indica um requisito o qual o sistema não funciona sem sua implementação, portanto é um requisito critico para o projeto. Esses requisitos são de implementação imprescindível.
- **Importante:** Essa categoria é voltada para os requisitos que tem uma importância alta, mas não são essenciais para o funcionamento do sistema, porém sem sua implementação o sistema não responderá de forma satisfatória.
- **Desejável:** Requisitos desejáveis são os requisitos que o sistema pode funcionarde forma satisfatória sem eles, onde eles não se classificam como funcionalidades básicas do sistema. Tais requisitos podem ser postergados para versões futuras sem nenhuma perda para o funcionamento do programa.

## 5. Estado
	
<p align="justify"> &emsp;&emsp; Este atributo define o andamento da implementação do requisito no sistema. Paraeste atributo existem os possíveis campos, que seguem em fluxo:</p>

- **Aberto:** Indica que um requisito foi criado, porém pode estar em fase de validação ou apenas em um estado de inércia dentro do projeto, esperando para ser planejado.
- **Planejado:** Este valor é dado para requisitos que foram criados e já estão separados para serem implementados em futuras iterações, com uma data planejada.
- **Em progresso:** Indica que a implementação do requisito está em andamento, porém ainda não foi concluído, independente da porcentagem da conclusão.
- **Em teste:** Indica que um requisito foi completo e está em fase de testes, onde é verificado se a implementação do requisito atende todas as necessidades e características descritas a priori, nos critérios de aceitação de tal requisito.
- **Completo:** Este valor é dado apenas para os requisitos que foram implementadose sua implementação foi aceita nos testes.

## 5. Rastreabilidade

<p align="justify"> &emsp;&emsp; Mesmo que de forma simples, a estratégia de rastreabilidade da Legal Labs é feita utilizando <b>Rastreabilidade Vertical</b> e <b>Rastreabilidade Horizontal</b>. As imagens abaixo explanão como é feita essa organização.</p>

<div style="text-align:center">
  <img src="./img/rastreamento_vertical.jpg">
</div>
<p align="center" style="margin-bottom: 50px;">Figura 1 - Exemplificação da estratégia de rastreabilidade vertical</p>

<div style="text-align:center">
  <img src="./img/rastreamento_ambos.jpg">
</div>

<p align="center">Figura 2 - Exemplificação da estratégia de rastreabilidade vertical e horizontal.</p>

## 6. Backlogs

<p align="justify"> &emsp;&emsp; Backlogs de um projeto são coleções de tarefas que precisam ser realizadas. No caso da Legal Labs, que utiliza o Scrum, são utilizados <b>Backlogs de Produto</b> e <b>Backlog da Sprint</b>.</p>


