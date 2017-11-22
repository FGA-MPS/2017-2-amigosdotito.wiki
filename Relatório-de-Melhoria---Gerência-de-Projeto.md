# Introdução
<p align="justify">&emsp;&emsp;Este presente documento tem como objetivo explanar sobre a aplicação da metodologia DMAIC sobre a <i>StartUp</i> Legal Labs, mais precisamente na área de gerenciamento de projeto com base na aplicação do método SCAMPI.</p>

# Definir
<p align="justify">&emsp;&emsp;Essa etapa tem o objetivo principal de definir e tomar nota dos passos que são tomados atualmente pela organização em questão, de forma a conhecer e entender melhor o que pode estar de errado no processo da empresa. Para atingir tal objetivo é comum tentar responder algumas questões, assim como, desenvolver um processo "<i>As-Is</i>".</p>

### Qual o problema?
<p align="justify">&emsp;&emsp;Inexistência de Gerência de Projetos. Como explicitado no <a href="https://github.com/FGA-MPS/2017-2-amigosdotito/wiki/Termo-de-Abertura">Termo de Abertura</a>, os dois maiores problemas encontrados basicamente são a <b>falta de adesão dos processos</b> e <b>falta de planejamento</b>.</p>

### Qual o escopo?
<p align="justify">&emsp;&emsp;Para representar o escopo da atividade de gerência de projeto, foi modelado um mapeamento de processos As-Is.</p>

![Processo As-Is de Gerência de Projeto](img/processo-gerencia-projetos.png)
<center>Fonte: Autoral</center>


* **Levantar necessidades:** O CEO comunica informalmente as necessidades do projeto para a equipe de desenvolvimento. Nenhuma documentação é realizada.   

* **Gerenciar requisitos:**  A partir do que foi identificado pelo CEO, a equipe discute e tenta granularizar as atividades a serem feitas, criando issues no repositório do gitlab.

* **Implementar soluções técnicas:** A equipe separa entre si as atividades a serem feitas e implementa. 

* **Verificar e validar entregas:** A equipe escolhe 2 pessoas que não fizeram parte da implementação do código para revisar e validar se o que foi entregue está de acordo com o previsto. 


### Quais as métricas importantes?
<p align="justify">&emsp;&emsp;As métricas importantes adotadas para a área de gerência de projetos são dos próprios subprocessos que ela engloba.</p>

### Quem são as partes interassadas?

| Interessado  | Descrição  | Expectativa  | Responsabilidades  |
|---|---|---|---|
| Desenvolvedores  | Desenvolvedores da <i>startup Legal Labs.</i>  |  Melhoria na produtividade e na qualidade de desenvolvimento. |  Seguir as melhorias propostas. |
| CEO/Cliente  | Patrocinador _stakeholder_.  |  Melhoria na gerência. |  Melhoria na gerência de processos, qualidade e conformidade do sistema. |  Parte que solicita e valida o _software_ a partir de suas necessidades. |

# Mensurar

### Quais dados estão disponíveis?
<p align="justify">&emsp;&emsp;Como na organização não é feita quaisquer coleta de métricas, não foi possível utilizar dados históricos precisos para ser feita a análise, dessa forma os dados confiáveis utilizados foram coletados pela equipe de melhoria junto a organização, para esta etapa.</p>

<p align="justify">&emsp;&emsp;Para a coleta dos dados e informações foram utilizadas duas técnicas: entrevistas e <i>brainstorming</i>.</p>

### O dado é preciso?
<p align="justify">&emsp;&emsp;Sim, uma vez que foram realizadas com os próprios desenvolvedores da empresa. A entrevista pode ser acessada <a href="https://github.com/FGA-MPS/2017-2-amigosdotito/wiki/Entrevista">aqui</a>.</p>

# Analisar

### Quais são as causas deste problema? 

<p align="justify">&emsp;&emsp;Para encontrar a causa raiz do problema central e ter uma forma que comprove a veracidade desta análise, foram levantadas causas possíveis para o problema em questão, a partir do Diagrama <i>Fishbone</i>, elucidado logo abaixo:</p>

![Diagrama Ishikawa Gerência de Projeto](img/fishbone-gerencia-projetos.png)
<center>Diagrama de Ishikawa/Fishbone para o problema de Gerência de Projeto.</center>

Causa Raiz: **Falta de gerente de projeto**.

### Onde devemos focar nosso esforço?

<p align="justify">&emsp;&emsp;A partir do diagrama de <i>Ishikawa</i>, as áreas mais afetadas e que merecem foco são: Pessoas e Método, uma vez que possuem causas semelhantes frequentes.</p> 


### Quais pistas foram encontradas?
<p align="justify">&emsp;&emsp;Com as causas levantadas para o problema em questão, foi visto que tanto a área de Pessoas, quanto a de Método, necessitam de atenção urgente, Sendo que a causa raiz, "Falta de gerente de projeto" é relativamente simples de se solucionar para esse problema, que apesar de se mostrar ser uma ação que pode prejudicar a StartUp ainda em seus primeiros passos, pode significar um passo para a melhora de seu produto e satisfação de seus clientes, além de influenciar diretamente a área de Método.</p>

# Propor Melhorias


Essa etapa é onde soluções são criadas e testadas utilizando de técnicas validadas.

<p align="justify">&emsp;&emsp;Para os problemas encontrados, criou-se uma tabela onde pôde-se explicitar ações para mitigar as causas identificadas.</p>

|Causa|Ação|
|:---:|:--|
|Falta de gerente de projeto. |Buscar por meio do time se alguém possui contato de um gerente para suprir a necessidade. Caso não exista essa possibilidade abrir uma chamada pública para o cargo de gerente de projetos de software.|
|Equipe submissa.|Diminuir a influência do CEO sobre o time, sendo que as ordens e pedidos sejam filtrados pelo gerente. Criar dinâmicas em que o time tenha que tomar decisões juntamente com a liderança da organização.|
|Equipe sobrecarregada.|Definir responsabilidades entre os membros da equipe dividindo papéis.|
|Falta de adesão ao processo. |Time, juntamente com o gerente, criar medidas de engajamento para motivar o time a aderir ao processo. Entrar em acordo com o CEO/Cliente e gerente para que o time tenha momentos para lidar com mudanças de requisitos e validação de funcionalidades.|
|Sem metodologia definida.|Definir uma metodologia híbrida que se ajuste as necessidades da _StartUp_. Uma sujestão é a utilização do _Lean StartUp_ juntamente com características do _Scrum_ para gerencia.|
| Prazos curtos de entrega. | Melhorar o planejamento do tempo de cada projeto. |
| Pouca verba. | Alocar um membro da equipe para liderar a gerência de riscos, ter uma ou mais pessoas pra gerir as economias da empresa. | 
| Mudança de necessidade do mercado. | Realizar um estudo mais profundo e encontrar os pontos de convergência dentro dos possíveis clientes para minimizar o impacto das mudanças. |


### Temos as soluções corretas?

<p align="justify">&emsp;&emsp;Segundo trabalhos na área <a href="#referencias">[1, 2, 3]</a>, um gerente de projeto é de suma importância para a sobrevência de uma empresa e sua vantagem competitiva no mercado. Para o contexto proposto a importância de um gerente de projeto está mais ligada com em organizar e direcionar a equipe para seguir um processo de desenvolvimento de software a ser proposto, focado mais em dar suporte ao time para solucionar as causas identificadas.</p>

### Como vamos verificar as soluções em ação?

<p align="justify">&emsp;&emsp;Para a verificação das soluções implantadas foi acordado que a equipe de melhoria estaria presente periodicamente para coletar as métricas propostas e acompanhar o desenvolvimento da organização. Para elucidar melhor tal proposta criou-se a tabela abaixo para explicar cada métrica e como será feito o procedimento de coleta e acompanhamento para cada.</p>

|Métrica|Descrição|Indicadores|Periodicidade|
|:-----:|:--------|:----------|:-----------:|
| Alocação de gerente. | Contratação de gerente de projetos com experiência de mercado. | "Bom" para gerente alocado; "Ruim" para gerente não alocado. | Uma semana após a implementação da proposta de melhoria. | 
|Volume de trabalho por hora de cada dev.|Volume baseado no tamanho da issue que cada dev está trabalhando e nas quantidades de diferentes issues que ele trabalha.| Tempo estrapolado calculado pela ferramenta de folha de ponto Jibble. "Bom" se não extrapolar as 25h/semanais; "Médio" entre 1 e 5h a mais. "Ruim" mais que 5h. | A cada semana.|
| Mudança de necessidade de mercado. | Interrupção de um projeto baseado na mudança de foco e/ou prioridades do CEO. | "Bom" para 1 mudança a cada 2 semanas. "Médio" para 1 mudança a cada semana. "Ruim" mais de 1 mudança por semana. | Tempo até a entrega da próxima versão do produto |    


### As soluções foram implantadas?

<p align="justify">&emsp;&emsp;As soluções não foram implantadas devido ao momento crítico que a organização vive hoje. Ela esta enfrentando uma competição no mercado em que deve demonstrar capacidade de desenvolvimento em pouco tempo. Devido a esse fato, ela não se mostrou aberta a modificar, ou implantar soluções em seu atual processo, já que isso poderia causar uma quebra de cultura ou quebra de ritmo do time. Portanto a organização optou por não adotar as soluções de pronto e esperar por um momento mais calma.</p>

# Referências

- [1] Rabechini Junior, Roque, and Marly Monteiro de Carvalho. "Perfil das competências em equipes de projetos." RAE-eletrônica 2.1 (2003).
- [2] Russo, Rosaria de Fatima Segger Macri. Tendência empreendedora do gerente de projeto: importância para o sucesso dos projetos. Diss. Universidade de São Paulo, 2007.
- [3] Robic, André Ricardo, and Roberto Sbragia. "Sucesso em projetos de informatização: critérios de avaliação e fatores condicionantes." Economia & Empresa 2.3 (1995): 4-16.