# Índice

[1. Introdução](#1-introdução)

[2. Metodologia](#2-metodologia)

[3. Processo de Gerência de Riscos](#3-processo-de-gerência-de-riscos)

[4. Categoria de Riscos](#4-categoria-de-riscos)

[4.1 Detalhamento da EAR](#41-detalhamento-da-ear)

>[4.1.1 Interno](#411-interno)

>[4.1.2 Externo](#412-externo)

[5. Análise dos Riscos](#5-análise-dos-riscos)

[6. Matriz de Probabilidade e Impacto](#6-matriz-de-probabilidade-e-impacto)

[7. Controle e Rastreabilidade](#7-controle-e-rastreabilidade)

[8. Referências](#8-referências)

# 1. Introdução

<p align="justify">&emsp;&emsp; Esse documento tem como objetivo identificar e mapear os riscos existentes no processo atual da <i>LegalLabs</i>, para que assim possamos verificar a abordagem necessária e as atitudes a serem todas para redução desses riscos nos projetos. Pois em grande parte de projetos de Desenvolvimento de Software a gerência de riscos é necessária para garantir o sucesso do produto final, minimizando durante o processo a taxa de falhas existentes, muitas vezes gerado por uma gestão falha.</p>

# 2. Metodologia

<p align="justify"> &emsp;&emsp; Os riscos foram levantados atraves de uma conversa informal com alguns dos desenvolvedores da empresa, que também são membros do grupo. Após essa conversa foram listados os princpais riscos que existem no processo da empresa hoje.</p>
<p align="justify">&emsp;&emsp; As definições utilizadas são de um estudo feito por Claúdio Bezerra e Denis[4], onde é listado riscos comuns em projetos de software. Abaixo pode-se visualizar uma tabela, do periódico em questão, que possui os riscos mais casuais em projetos de TI:</p>

![tab](https://cloud.githubusercontent.com/assets/18271197/25181067/a3a8f2a4-24e6-11e7-8681-d6bb53fc5dde.png)

<p align="justify">&emsp;&emsp; Algumas ferramentas serão usadas para auxiliar na gerência, uma delas é o CheckList que "serve para verificar a aplicação — ou não — das medidas recomendadas em processos de análise de risco anteriores"[4]. O CheckList possui a seguinte estrutura: </p>

|Risco|Situação|Resposta|Resultado|
|:-:|:-:|:-:|:-:|
|RN1 - Identificação do risco|Status do risco|A medida as er tomada| A resposta dada surtiu efeito?|

# 3. Processo de Gerência de Riscos
<p align="justify">&emsp;&emsp; O PMBOK define como é feita a gerência de riscos atraves de um processo com etapaas bem definidas. Seus subprocessos podem ser vistos no diagrama abaixo, assim como a descrição dos mesmos:<p>

<p align="justify">![riscosmps](https://user-images.githubusercontent.com/17866549/31319578-53337578-ac3c-11e7-844a-c7a0ea1c75a8.png)</p>

#### Identificar os riscos:
* <p align="justify"><b>Objetivo</b>: determinar quais os riscos são mais prováveis de afetar o projeto e documentar as características de cada um [1].</p>

#### Analisar qualitativamente:
* <p align="justify"><b>Objetivo</b>: o processo de priorização de riscos para análise ou ação posterior através da avaliação e combinação de sua probabilidade de ocorrência e impacto [1].</p>

#### Analisar quantitativamente:
* <p align="justify"><b>Objetivo</b>: avaliar os riscos e suas interações no sentido de avaliar possíveis conseqüências[1].</p>

#### Planejar respostas:
* <p align="justify"><b>Objetivo</b>: definir as melhorias necessárias para o aproveitamento de oportunidades e respostas às ameaças[1].</p>

#### Monitorar:
* <p align="justify"><b>Objetivo</b>: responder às mudanças nos riscos no decorrer do projeto[1].</p>

# 4. Categoria de Riscos

<p align="justify">&emsp;&emsp; Os riscos foram categorizados e definidos de acordo com o trabalho de Claúdio Bezerra e Denis[4]. A maioria se refere a riscos internos, sendo apenas "Mudança de escopo/objetivos" um risco externo.</p>

## 4.1 Detalhamento da EAR

![earmps](https://user-images.githubusercontent.com/17866549/31320103-1480c264-ac45-11e7-9433-665af3fe84b0.png)

# 5. Análise dos Riscos

<p align="justify">&emsp;&emsp; A fim de encontrar maneiras de analisar os riscos encontrados serão definidos alguns atributos, sendo deles: probabilidade (com seu respectivo peso), impacto e prioridade.</p>

<p align="justify"><b>Probabilidade</b>: Se refere as chances do risco ocorrer durante o processo. Dividido em: pouco provável, moderado, provável e muito provável.</p>

|Probabilidade (Pb)|Peso|
|:-:|:-:|
|Pouco provável ( < 25%)| 0.10|
|Moderado ( 25% - 50%)| 0.20|
|Provável (50% - 75%)| 0.40|
|Muito provável (> 75%)| 0.80|


<p align="justify"><b>Impacto</b>: Se refere ao impacto que o risco pode vir a causar, em relação a escopo, custo, qualidade. Dividido em: baixo, moderado e alto.</p>

|Impacto (I)|  Peso |
|:-:|:-:|
|Baixo|0.10|
|Moderado|0.20|
|Alto|0.40|
|Muito alto|0.80|

<p align="justify">&emsp;&emsp; Para definir como qualificar o impacto escolhemos as principais frentes, objetivos, que julgamos ter em um projeto. Seriam eles: custo, tempo, escopo e qualidade. Assim chegamos as seguintes definições:</p>

|Impacto / Frente | Custo | Tempo | Escopo | Qualidade |
|:-:|:-:|:-:|:-:|:-:|
|<b>Baixo</b>| <10% aumento do custo| <5% aumento do tempo| Áreas secundárias do escopo afetadas| Somente aplicações muito exigentes são afetadas|
|<b>Moderado</b>| 10 - 20% aumento do custo| 5 - 10% aumento do tempo| Áreas principais do escopo afetadas| Redução da qualidade requer aprovação do patrocinador|
|<b>Alto</b>| 20 - 40% aumento do custo| 10 - 20% aumento do tempo|Redução do escopo inaceitável para o patrocinador|Redução do escopo inaceitável para o patrocinador|
|<b>Muito alto</b>| >40% aumento do custo| > 20% aumento do tempo| Produto final do projeto é efetivamente inútil|Produto final do projeto é efetivamente inútil|

<p align="justify"><b>Prioridade</b>: Após checar a probabilidade e o impacto do risco temos que priorizar uma ação para solucionar tal situação. Dividido em: prevenir, controlar e mitigar.</p>

# 6. Matriz de Probabilidade e Impacto
<p align="justify">&emsp;&emsp; Para alinhar os riscos e transparecer melhor sobre o impacto e a probabilidade de ocorrência dos mesmos, será mostrado à seguir a matriz de probabilidade e impacto dos riscos.</p>

| Risco | Descrição | Probabilidade | Impacto |
|:-----:|:---------:|:-------------:|:-------:|
| RN01 | Falta de metodologia/processo de desenvolvimento | Alta |Alto |
| RN02 | Controle pobre ou inexistente | Alta | Médio |
| RN03 | Falta de metodologia efetiva de gerenciamento de projetos | Alta | Muito alto |
| RN04 | Prazos e tempo de tarefas mal estimados | Muito alta | Muito alto |
| RN05 | Planejamento inexistente ou inadequado | Muito alta | Muito alto |
| RN06 | Definição imprópria de papéis e responsabilidades | Muito baixa | Muito baixo |
| RN07 | Falta de habilidades/experiência para o gerenciamento do projeto | Média | Alto |
| RN08 | Custos mal estimados | Alta | Alto |
| RN09 | Falta de motivação da equipe | Média | Muito alto |
| RN10 | Ferramentas impróprias para o desenvolvimento | Média | Alto |
| RN11 | Volatilidade da equipe de desenvolvimento | Alta | Alto |
| RN12 | Pessoal envolvido insuficiente/inapropriado | Muito baixa | Muito baixo |
| RN13 | Falta de habilidade interpessoais na liderança do projeto | Média | Muito alto |
| RN14 | Mudança do escopo/objetivos | Muito alta | Muito alto |
| RN15 | Volatilidade dos requisitos | Muito alta | Muito alto |
| RN16 | Requisitos mal entendidos e/ou mal definidos | Muito alta | Muito alto |
| RN17 | Escopo/objetivos pouco claro ou equivocados | Muito alta | Muito alto |
| RN18 | Introdução de nova tecnologia | Alta | Muito baixo |
| RN19 | Falta de conhecimento/habilidades necessárias para o projeto | Alto | Baixo |
| RN20 | Projetos de múltiplos fornecedores | Muito alta | Alto |
| RN21 | Assunto novo ou não familiar | Médio | Médio |
| RN22 | Falta de comprometimento da alta gerência | Alto | Alto |
| RN23 | Falta de obter comprometimento do cliente | Baixo | Alto |
| RN24 | Gerenciamento impróprio de mudanças | Baixo | Alto |
| RN25 | Falta de poderes para o gerenciamento de projeto | Baixo | Médio |
| RN26 | Conflitos entre departamentos do usuário | Baixo | Baixo |
| RN27 | Falta de cooperação dos usuários | Muito Baixo | Alto |
| RN28 | Falta de envolvimento adequado do usuário | Baixo | Alto |
| RN29 | Grande número de unidades organizacionais do cliente | Médio | Alto |
| RN30 | Falha em gerenciar as expectavivas do usuários finais | Médio | Alto |
| RN31 | Mudança na propriedade ou no gerente sênior do projeto | Baixo | Baixo |

# 7. Controle e Rastreabilidade

| Risco | Controle |
|:-----:|:-------:| 
| RN01 | Desenvolver uma metodologia para criação de produto que seja capaz de abranger mecanismos de controle e requisitos, para garantir que a equipe siga a metodologia |
| RN02 | Acompanhar o projeto em todas as fases e etapas |
| RN03 | Definição de uma ou mais metodologias |
| RN04 | Garantir um planejamento coerente do tempo |
| RN05 | Garantir um planejamento adequado às necessidades dos projetos |
| RN06 | Atribuição correta de papeis e responsabilidades bem definidas para todos os membros da equipe |
| RN07 | Treinamentos ou contratação de pessoal especializado na área |
| RN08 | Garantiar um planejamento coerente dos custos |
| RN09 | Criar processos concisos que colabore na organização de toda equipe e maior adesão às metodologias definidas |
| RN10 | Adequar ou utilizar novas ferramentas que atendam as necessidades do projeto/produto |
| RN11 | Manter a equipe sempre motivada |
| RN12 | Contratar pessoal qualificado ou treinar a equipe já envolvida |
| RN13 | Contratar pessoal qualificado ou treinar o líder do projeto |
| RN14 | Criar um plano coerente de gerenciamento e controle à mudanças |
| RN15 |  Planejamento coerente do projeto e adequado às necessidades |
| RN16 |  Criar artefatos completos e sucintos de gerenciamento de requisitos |
| RN17 | Documentação clara e concisa | 
| RN18 |  Treinamento e capacitação da equipe para se adequar à nova tecnologia | 
| RN19 | Treinamento e capacitação da equipe | 
| RN20 | Gestão coerente dos projetos existentes e futuros |
| RN21 | Realizar estudo de caso sobre os novos temas/assuntos |
| RN22 | Reorganizar a equipe, definir metas, manter a equipe motivada |
| RN23 | Atender prazos de entrega, equipe mais compromissada com o projeto |
| RN24 | Criar um plano coerente de gerenciamento e controle à mudanças |
| RN25 | Flexibilidar a equipe atribuindo mais responsabilidades/poderes ou contratar pessoal especializado |
| RN26 | Melhorar a organização da equipe |


# 8. Referências

* [1] PMI (PROJECT MANAGEMENT INSTITUTE). Um Guia do Conhecimento em Gerenciamento de Projetos (Guia PMBOK®) – Quinta Edição. Newtown Square: Project Management Institute, 2009.
* [2] Riscos, <i>EasyBok</i> - Disponível em: <<http://www.easybok.com.br/downloads/categorias/11-riscos/>>.
* [3] Ferramentas de gestão e análise de Riscos, Qualidade Simples - Disponível em: <<http://blog.qualidadesimples.com.br/2016/06/06/6-melhores-ferramentas-de-gestao-e-analise-de -risco/>>.
* [4] Electronic Document Format(ABNT) LEOPOLDINO, Cláudio Bezerra; BORENSTEIN, Denis. Componentes de risco para a gestão de projetos de software. REAd. Rev. eletrôn. adm. (Porto Alegre),  Porto Alegre ,  v. 17, n. 3, p. 636-659,  Dec.  2011 . Available from <http://www.scielo.br/scielo.php?cript=sci_arttext&pid=S1413-23112011000300003&lng=en&nrm=iso>. http://dx.doi.org/10.1590/S1413-23112011000300003.
