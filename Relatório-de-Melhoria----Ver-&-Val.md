# Introdução
<p align="justify">&emsp;&emsp;Este presente documento tem como objetivo explanar sobre a aplicação da metodologia DMAIC sobre a _StartUp_ Legal Labs, mais precisamente na área interna de verificação e validação de _software_.</p>

# Definir
<p align="justify">&emsp;&emsp;Essa etapa tem o objetivo principal de definir e tomar nota dos passos que são tomados atualmente pela organização em questão, de forma a conhecer e entender melhor o que pode estar de errado no processo da empresa [[1, 2]](#referencias). Para atingir tal objetivo é comum tentar responder algumas questões, assim como, desenvolver um processo "_As-Is_".</p>

### Qual o problema?
Como foi apresentado no [Termo de Abertura](https://github.com/FGA-MPS/2017-2-amigosdotito/wiki/Termo-de-Abertura), o problema geral da organização, na área de verificação e validação, é a **falta de planejamento de qualidade e testes em geral**.

### Qual o escopo?
Para responder tal questão foi modelado junto a empresa um mapeamento do processo "_As-Is_", onde alguns pontos problemáticos foram encontrados.

![Processo As-Is de Ver&Val](img/verival-asis.png)
<center>Fonte: Autoral</center>

Tal processo se inicia quando um desenvolvedor responsável pela funcionalidade sendo implementada a julga como finalizada. Então sua primeira tarefa é encerrar sua _"issue"_ e abrir um _"merge request"_, para que então a funcionalidade seja verificada em pares pelos demais desenvolvedores. Uma vez verificada pelo método de pares, é dado uma decisão sobre o encontro de erros ou não, caso seja positiva a funcionalidade deve ser retomada e corrigida, iniciando novamente o processo. Caso contrário, a funcionalidade entregue é validada juntamente com o cliente, que então decide se a funcionalidade está em conformidade com o esperado em um primeiro momento. Uma vez aceita a funcionalidade ela é integrada ao código, caso contrário deve ser retomada a correção e o início do processo.

Esse processo tem dois pontos interessantes a serem anotados: ele demanda muito da presença constante do cliente para entregas, assim como demanda muito tempo para correção de erros encontrados na validação. Outro ponto é a falta de testes automatizados antes de integrar a nova funcionalidade ao projeto, já que a verificação em pares é apenas humana, sem interferência de ferramentas. Ambos os pontos se encaixam na definição do problema encontrado [anteriormente](#qual-o-problema).

### Quais métricas são importantes?
As métricas importantes adotadas para esta área foram duas:
1. O número de defeitos no sistema;
  - Visto que a verificação de uma nova funcionalidade é feita apenas por revisão, assim como a validação com o Cliente.
2. Tempo de integração de uma funcionalidade, a partir do momento de dada como encerrada.
  - Dado que, a revisão é feita por qualquer outro desenvolvedor que não tenha produzido a funcionalidade e que muitas das funcionalidades feitas são de tamanho consideravel, muitas vezes o tempo de integração de uma nova funcionalidade se torna um impecilho para o cliente.

### Quem são as partes interassadas?

| Interessado  | Descrição  | Expectativa  | Responsabilidades  |
|---|---|---|---|
| Desenvolvedores  | Desenvolvedores da <i>startup Legal Labs.</i>  |  Melhoria na produtividade e na qualidade de desenvolvimento. |  Seguir as melhorias propostas. |
| Cliente  | Parte que valida o _software_ a partir de suas necessidades.  |  Melhoria na qualidade e conformidade do sistema. |  Seguir as melhorias propostas. |


# Mensurar
Nessa fase tem como objetivo coletar dados e fatos sobre o escopo do problema [[2]](#referencias).

### Quais dados estão disponíveis?
Como na organização não é feita quaisquer coleta de métricas, não foi possível utilizar dados históricos precisos para ser feita a análise, dessa forma os dados confiáveis utilizados foram coletados pela equipe de melhoria junto a organização, para esta etapa.

Para a coleta dos dados sobre o tempo de integração foram analisados os registros de abertura de _merge requests_, atos de intergração e contabilizada a sua diferença. A planilha de coleta pode ser verificada [aqui](https://docs.google.com/spreadsheets/d/1iw8ngP17SlFqgO3IVwbVu1SH_fjlz0l6Azl9DRetRRw/edit?usp=sharing).

Para a coleta de defeitos no sistema cogitou-se a possibilidade de retomar pontos no sistema onde se teve cada acréscimo de funcionalidade e reavaliar o sistema junto ao cliente. Porém essa estratégia tomaria muito tempo, recurso que o cliente não possuia. Dessa forma, a técnica utilizada para a coleta dessa métrica foi escolher 3 funcionalidades críticas para realizar uma reavaliação com o cliente, após o ponto de integração dessas funcionalidades.


### O dado é preciso?
Apenas os dados coletados pela equipe de melhoria podem ser ditos confiáveis, já que não há controle ou coleta de métricas por parte da organização. Porém, mesmo com essa afirmação não podemos garantir que todas as coletas sobre números de defeitos foram suficientes para expor todas as ocorrencias, já que a coleta foi feita de forma informal e rápida com a organização, uma vez que ela não dispunha de muito tempo livre.

### Que gráficos podemos fazer?

![Tempo de integração](img/tempo_integracao.png)
<center>Tempo de integração coletado para 81 funcionalidades integradas.</center>



# Analisar
<p align="justify">&emsp;&emsp;Nessa fase é onde são verificadas e analisadas as principais causas dos problemas levantados e todos os dados de projetos obtidos até o momento, dando então, suporte para a geração de uma prospota de melhoria.</p>

### Qual é a causa raiz do problema ? Ela foi verificada ?
<p align="justify">&emsp;&emsp;Para encontrar a causa raiz do problema central e ter uma forma que comprove a veracidade desta análise, primeiro levantamos todas as possíveis causas que influenciaram para originar o problema, para tal atividade utilizamos como ferramenta de análise o Diagrama Fishbone, elucidado logo abaixo:</p>

IMAGEM DO DIAGRAMA

Causa Raiz: ()

<p align="justify">&emsp;&emsp;O diagrama pôde ser elaborada partir de um pequeno _brainstorming_, onde foram definidas todas as áreas que estavam mais cotadas a influenciarem a área de Ver & Val. Cada causa levantada dentro de cada vertente do diagrama foi destrinchada utilizando-se do método 5 Why's. Felizmente cada causa teve no máximo 2 níveis, sendo assim, houve maior facilidade na busca de uma causa raiz.</p>;

- Where should we focus our efforts?
- What clues have we uncovered?

# Propor Melhorias
- Do we have the right solutions?
- How will we verify the solutions work?
- Have the solutions been piloted?
- Have we reduced variation?







# Referências

- [1] P. Dandurand, "Applying the DMAIC Steps to Process Improvement Projects – The IIL Blog", Blog.iil.com, 2016. [Online]. Available: [https://blog.iil.com/applying-the-dmaic-steps-to-process-improvement-projects/](https://blog.iil.com/applying-the-dmaic-steps-to-process-improvement-projects/). [Accessed: 18- Nov- 2017].
- [2] R. Chandel and S. Kumar, "Productivity Enhancement Using DMAIC Approach: A Case Study", International Journal of Enhanced Research in Science, Technology & Engineering, vol. 5, no. 1, pp. 112-116, 2016.
