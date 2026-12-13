# Agente de IA para Análise de Vulnerabilidades: AppSec e Segurança Defensiva

## 1. Sobre o projeto

Este projeto tem como objetivo estudar a aplicação de agentes de inteligência artificial na análise de vulnerabilidades de segurança

A proposta é compreender como um agente de IA pode receber uma especialização por meio de instruções, arquivos de conhecimento e definição de comportamento, permitindo que ele auxilie na identificação, análise e correção de vulnerabilidades.

O estudo utiliza como exemplo uma vulnerabilidade de SQL Injection, explorando conceitos de segurança de aplicações, análise de riscos e desenvolvimento seguro.

Diferentemente de um projeto focado apenas na identificação de falhas, este trabalho prioriza a compreensão do processo de análise e a importância de contextualizar uma vulnerabilidade antes de recomendar uma correção.

### Objetivos

- Compreender o funcionamento de agentes de IA aplicados à cibersegurança.
- Entender a arquitetura de especialização de agentes por meio de skills.
- Conhecer a função dos arquivos de conhecimento e da persona.
- Estudar os conceitos de vulnerabilidade, ameaça e risco.
- Compreender a vulnerabilidade SQL Injection.
- Aprender a avaliar impacto, probabilidade e severidade.
- Conhecer referências como OWASP e MITRE ATT&CK.
- Entender a importância da validação após a correção de uma vulnerabilidade.
- Conhecer aplicações de IA em AppSec e DevSecOps.

### Tecnologias e conceitos relacionados

- Inteligência Artificial
- Agentes de IA
- Hermes
- Python
- SQL
- SQL Injection
- OWASP
- MITRE ATT&CK
- AppSec
- DevSecOps

---

## 2. Introdução: agentes de IA na cibersegurança

A inteligência artificial vem sendo aplicada em diferentes áreas da segurança da informação, auxiliando profissionais em atividades como análise de vulnerabilidades, investigação de incidentes, interpretação de logs e revisão de códigos.

Um agente de IA pode ser entendido como um sistema capaz de receber instruções, interpretar informações, utilizar ferramentas disponíveis e executar determinadas tarefas com base em um objetivo.

Diferentemente de uma interação simples com um chatbot, um agente pode trabalhar com instruções persistentes, arquivos de conhecimento e ferramentas que ampliam suas capacidades.

### Aplicações na segurança da informação

Entre as possíveis aplicações estão:

- Análise de códigos em busca de vulnerabilidades.
- Identificação de configurações inseguras.
- Interpretação de alertas de segurança.
- Apoio à investigação de incidentes.
- Revisão de boas práticas de desenvolvimento.
- Organização de relatórios técnicos.
- Orientação sobre correções de segurança.

É importante destacar que a IA funciona como uma ferramenta de apoio. Suas recomendações precisam ser avaliadas e validadas por profissionais.

---

## 3. Conhecendo o DIO Agent e o Hermes

O desafio utiliza como referência o projeto DIO Agent, disponibilizado publicamente pela Digital Innovation One.

Repositório oficial:

[https://github.com/digitalinnovationone/dio-agent](https://github.com/digitalinnovationone/dio-agent)

O projeto apresenta uma estrutura de agente que pode ser adaptada por meio de instruções e arquivos de configuração.

O Hermes é utilizado como ambiente de execução do agente nas aulas.

### Conceitos importantes

**Agente:** sistema que recebe um objetivo e utiliza instruções e recursos disponíveis para auxiliar na execução de tarefas.

**Harness:** ambiente ou estrutura responsável por organizar a execução do agente, fornecendo contexto, ferramentas e mecanismos de interação.

**Terminal:** interface utilizada para executar comandos e interagir com o ambiente de desenvolvimento.

**Repositório:** estrutura que organiza e armazena os arquivos de um projeto, permitindo acompanhar alterações e manter seu histórico por meio do Git.

### Entendendo a especialização

Um ponto importante apresentado no desafio é que o agente não passa por um novo treinamento de modelo.

Sua especialização ocorre por meio de informações fornecidas em arquivos, como:

- Instruções específicas de uma skill.
- Conhecimento técnico complementar.
- Definição de comportamento por meio de uma persona.
- Orientações sobre quando utilizar determinada habilidade.

Isso significa que o comportamento do agente pode ser direcionado sem modificar os parâmetros internos do modelo de inteligência artificial.

---

## 4. Skills: especialização de agentes

Uma skill é um conjunto organizado de instruções que orienta um agente na execução de determinada atividade.

No contexto do desafio, a proposta é criar uma habilidade chamada `vulnerability-analysis`.

Essa habilidade teria como finalidade orientar o agente durante a análise de vulnerabilidades.

### O que uma skill deve conter?

Uma skill bem estruturada precisa definir:

- Nome e descrição.
- Objetivo da atividade.
- Contexto em que deve ser utilizada.
- Etapas que devem ser seguidas.
- Informações que precisam ser coletadas.
- Critérios de análise.
- Cuidados e limitações.
- Formato esperado para os resultados.

### Por que utilizar uma skill?

Imagine um agente recebendo a seguinte solicitação:

"Analise a segurança deste servidor."

Uma resposta genérica poderia apresentar recomendações sem conhecer o ambiente.

Com uma skill especializada, o agente seria orientado a compreender primeiro o contexto, identificar os ativos envolvidos, avaliar os riscos e somente depois apresentar recomendações.

A principal vantagem é a padronização do processo de análise.

Uma skill não garante que o agente esteja correto. Ela fornece um roteiro que ajuda a organizar seu comportamento.

---

## 5. Arquivos de conhecimento e persona

A especialização do agente também depende de informações complementares.

O desafio apresenta dois elementos importantes: arquivos de conhecimento e persona.

### 5.1 Arquivos de conhecimento

Os arquivos de conhecimento fornecem informações técnicas que podem ser utilizadas pelo agente durante suas análises.

No desafio, é sugerida a criação de:

`agent/knowledge/security-basics.md`

Esse arquivo pode reunir conceitos fundamentais de segurança da informação, como:

- Vulnerabilidade.
- Ameaça.
- Risco.
- Confidencialidade.
- Integridade.
- Disponibilidade.
- Princípio do menor privilégio.
- Segurança por padrão.
- Validação de entradas.

A principal finalidade é fornecer uma referência técnica para reduzir respostas superficiais e melhorar a consistência das análises.

### 5.2 Persona

A persona define características e orientações sobre como o agente deve se comportar.

No desafio, a sugestão é complementar:

`agent/persona.md`

O objetivo é orientar o agente a assumir uma postura de analista de segurança.

Por exemplo, diante de uma possível vulnerabilidade, o agente deve:

1. Compreender o cenário apresentado.
2. Solicitar informações que estejam faltando.
3. Identificar os ativos envolvidos.
4. Analisar os possíveis impactos.
5. Avaliar os riscos.
6. Apresentar recomendações.
7. Explicar como validar a correção.

A persona influencia a forma como o agente conduz a análise, mas não substitui conhecimento técnico ou validação humana.

### 5.3 AGENTS.md

O arquivo `AGENTS.md` funciona como uma referência de instruções para agentes que trabalham no repositório.

No desafio, ele também é utilizado para apresentar a tabela de skills disponíveis.

Isso permite que o agente tenha orientações sobre quais habilidades existem e em quais situações elas devem ser utilizadas.

---

## 6. Fundamentos de segurança: vulnerabilidade, ameaça e risco

Para analisar vulnerabilidades corretamente, é importante compreender três conceitos que frequentemente são confundidos.

### 6.1 Vulnerabilidade

É uma fraqueza existente em um sistema, aplicação, configuração ou processo que pode ser explorada e provocar impactos negativos.

Exemplos:

- Senhas armazenadas sem proteção adequada.
- Aplicações que não validam corretamente entradas.
- Sistemas desatualizados.
- Permissões excessivas.
- Configurações inseguras.

### 6.2 Ameaça

É uma circunstância, evento ou agente capaz de explorar uma vulnerabilidade e causar algum tipo de dano.

Exemplos:

- Atacantes externos.
- Funcionários mal-intencionados.
- Malware.
- Erros humanos.
- Eventos que comprometem a infraestrutura.

### 6.3 Risco

Representa a possibilidade de uma ameaça explorar uma vulnerabilidade e provocar consequências negativas.

O risco depende de fatores como probabilidade de ocorrência e impacto.

**Exemplo:**

Uma aplicação possui uma falha de SQL Injection.

- Vulnerabilidade: construção insegura de consultas SQL.
- Ameaça: agente malicioso tentando explorar a falha.
- Risco: acesso não autorizado a informações armazenadas no banco de dados.

Essa distinção é importante porque encontrar uma vulnerabilidade não significa que todas possuem o mesmo nível de risco.

---

## 7. Tríade CIA: confidencialidade, integridade e disponibilidade

A tríade CIA é um dos fundamentos da segurança da informação.

Ela representa três propriedades essenciais que devem ser protegidas.

### Confidencialidade

Garante que informações sejam acessadas somente por pessoas ou sistemas autorizados.

Exemplo: impedir que usuários sem permissão visualizem dados de clientes.

### Integridade

Garante que as informações permaneçam corretas e não sejam modificadas de maneira não autorizada.

Exemplo: impedir que um usuário altere registros financeiros sem autorização.

### Disponibilidade

Garante que sistemas e informações estejam acessíveis quando necessários.

Exemplo: manter uma aplicação disponível para seus usuários mesmo diante de falhas ou incidentes.

### Relação com vulnerabilidades

Uma mesma vulnerabilidade pode comprometer diferentes propriedades da tríade.

Uma falha de SQL Injection, dependendo de suas características e permissões envolvidas, pode comprometer:

- Confidencialidade: exposição de informações.
- Integridade: alteração indevida de registros.
- Disponibilidade: comprometimento do funcionamento do banco de dados.

Por isso, a análise de segurança precisa considerar mais do que a existência de uma falha.

---

## 8. Estudo de caso: SQL Injection

### 8.1 O que é SQL Injection?

SQL Injection é uma vulnerabilidade de segurança que ocorre quando uma aplicação constrói consultas SQL de maneira insegura, permitindo que entradas fornecidas pelo usuário interfiram na estrutura da consulta.

SQL é uma linguagem utilizada para consultar e manipular bancos de dados relacionais.

Aplicações que recebem informações de usuários e as utilizam para montar consultas precisam tratar essas entradas corretamente.

### 8.2 Como a vulnerabilidade acontece?

Imagine uma aplicação que possui uma tela de login.

O usuário informa:

- Nome de usuário.
- Senha.

A aplicação utiliza essas informações para consultar um banco de dados.

O problema ocorre quando os dados recebidos são concatenados diretamente à instrução SQL, sem utilizar mecanismos apropriados de parametrização.

Nesse cenário, uma entrada pode alterar a interpretação da consulta pelo banco de dados.

### 8.3 Por que isso é perigoso?

Dependendo da implementação, das permissões da aplicação e das condições de exploração, uma falha de SQL Injection pode permitir:

- Acesso indevido a informações.
- Bypass de mecanismos de autenticação.
- Alteração de registros.
- Exclusão de dados.
- Comprometimento de informações armazenadas.

O impacto depende do contexto técnico e das permissões disponíveis.

### 8.4 Classificação e referências

A vulnerabilidade está relacionada a:

**CWE-89 — Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection').**

A CWE fornece uma classificação de fraquezas comuns em software.

Referência:

[https://cwe.mitre.org/data/definitions/89.html](https://cwe.mitre.org/data/definitions/89.html)

Também está relacionada à categoria de Injection do OWASP Top 10.

Referência:

[https://owasp.org/Top10/](https://owasp.org/Top10/)

É importante diferenciar as classificações:

- CWE identifica a fraqueza técnica.
- OWASP organiza e apresenta riscos relevantes para aplicações web.
- MITRE ATT&CK documenta táticas e técnicas utilizadas por adversários.

No MITRE ATT&CK, a técnica T1190 (*Exploit Public-Facing Application*) pode ser pertinente quando um adversário explora uma aplicação exposta publicamente para obter acesso inicial. Isso não significa que toda ocorrência de SQL Injection corresponda automaticamente a essa técnica.

Referência:

[https://attack.mitre.org/techniques/T1190/](https://attack.mitre.org/techniques/T1190/)

---

## 9. Análise de impacto, probabilidade e severidade

Identificar uma vulnerabilidade é apenas uma parte do trabalho.

Um analista de segurança também precisa compreender sua relevância para o ambiente.

### 9.1 Impacto

Representa as consequências que podem ocorrer caso a vulnerabilidade seja explorada.

Exemplo:

Uma aplicação financeira que permite acesso indevido a registros de clientes pode apresentar impacto elevado sobre a confidencialidade e a integridade dos dados.

### 9.2 Probabilidade

Representa a possibilidade de a vulnerabilidade ser explorada, considerando fatores como:

- Exposição do sistema.
- Facilidade de exploração.
- Necessidade de autenticação.
- Complexidade técnica.
- Existência de controles de segurança.
- Presença de ameaças relevantes.

### 9.3 Severidade

Representa o nível de gravidade atribuído à vulnerabilidade, considerando seus impactos e condições de exploração.

Uma forma comum de organizar a avaliação é utilizar categorias:

| Classificação | Interpretação                                                                                      |
| ------------- | -------------------------------------------------------------------------------------------------- |
| Crítica       | Possibilidade de consequências extremamente graves.                                                |
| Alta          | Impacto significativo para o ambiente.                                                             |
| Média         | Risco relevante, mas com impacto ou probabilidade moderados.                                       |
| Baixa         | Consequências limitadas ou baixa possibilidade de exploração.                                      |
| Informativa   | Observação que merece registro, mas não representa necessariamente uma vulnerabilidade explorável. |

A classificação não deve ser atribuída apenas pelo nome da vulnerabilidade.

É necessário considerar o contexto do ativo e a metodologia de avaliação adotada.

Uma referência para padronizar essa avaliação é o CVSS (*Common Vulnerability Scoring System*).

[https://www.first.org/cvss/](https://www.first.org/cvss/)

---

## 10. Correção e validação de vulnerabilidades

Uma análise de segurança não termina quando uma vulnerabilidade é identificada.

É necessário apresentar uma solução adequada e verificar se ela realmente resolveu o problema.

No caso de SQL Injection, uma das principais medidas de prevenção é utilizar consultas parametrizadas (*prepared statements*).

### Consulta insegura

Uma aplicação que concatena diretamente informações fornecidas pelo usuário na instrução SQL pode permitir a manipulação da consulta.

### Consulta parametrizada

A consulta parametrizada separa a estrutura do comando SQL dos valores fornecidos pelo usuário.

Dessa forma, os dados são tratados como parâmetros, evitando que sejam interpretados como parte da estrutura da instrução.

### Processo de validação

Após a correção, é necessário:

1. Revisar a implementação.
2. Confirmar que a consulta utiliza parâmetros adequadamente.
3. Testar entradas legítimas e inválidas em ambiente controlado.
4. Verificar se o comportamento esperado foi mantido.
5. Repetir a análise de segurança.
6. Documentar os resultados.

Uma correção só deve ser considerada validada após a realização de testes adequados.

---

## 11. Metodologia de análise de vulnerabilidades

A partir dos conceitos apresentados, é possível organizar um processo de análise que poderia ser utilizado por um agente especializado em AppSec.

### Etapa 1 — Contextualização

Antes de apresentar recomendações, é necessário compreender:

- Qual aplicação está sendo analisada?
- Qual é sua finalidade?
- Quais informações ela processa?
- Qual banco de dados utiliza?
- Está exposta à internet?
- Quais usuários possuem acesso?

### Etapa 2 — Identificação

Analisar os elementos disponíveis para identificar possíveis fraquezas.

Exemplos:

- Código-fonte.
- Configurações.
- Dependências.
- Consultas ao banco de dados.
- Mecanismos de autenticação.

### Etapa 3 — Avaliação

Identificar:

- Vulnerabilidade encontrada.
- Ativos afetados.
- Possíveis formas de exploração.
- Impacto sobre a tríade CIA.
- Probabilidade de exploração.
- Severidade estimada.

### Etapa 4 — Recomendação

Apresentar uma correção compatível com a tecnologia utilizada e com as características do ambiente.

### Etapa 5 — Validação

Verificar se a correção eliminou a condição vulnerável sem introduzir novos problemas.

### Etapa 6 — Documentação

Registrar os resultados de maneira organizada para permitir revisão, acompanhamento e auditoria.

Essa metodologia também ajuda a evitar que um agente apresente comandos ou soluções antes de compreender o ambiente.

---

## 12. Aplicações em AppSec e DevSecOps

### 12.1 AppSec

AppSec (*Application Security*) é a área dedicada à segurança de aplicações durante seu desenvolvimento, implantação e manutenção.

Seu objetivo é reduzir vulnerabilidades e proteger os dados e funcionalidades das aplicações.

Entre suas atividades estão:

- Revisão de código.
- Análise de vulnerabilidades.
- Testes de segurança.
- Avaliação de dependências.
- Correção de falhas.
- Desenvolvimento seguro.

### 12.2 DevSecOps

DevSecOps integra práticas de segurança ao ciclo de desenvolvimento e operação de software.

Em vez de deixar a segurança apenas para o final do desenvolvimento, ela passa a fazer parte das diferentes etapas do processo.

Exemplos:

- Análise automática de código.
- Verificação de dependências.
- Testes de segurança em pipelines.
- Revisão de configurações.
- Monitoramento de aplicações.

### 12.3 Onde a IA pode ajudar?

Agentes especializados podem auxiliar em:

- Revisão inicial de código.
- Explicação de vulnerabilidades.
- Organização de relatórios.
- Sugestão de correções.
- Identificação de boas práticas ausentes.
- Padronização de análises.

Entretanto, a IA pode produzir falsos positivos, deixar de identificar vulnerabilidades e apresentar correções inadequadas.

Por isso, a validação humana continua sendo essencial.

---

## 13. Limitações e cuidados no uso de agentes de IA

Embora agentes de IA possam auxiliar atividades de segurança, sua utilização apresenta limitações.

### Principais riscos

**Alucinações:** o agente pode apresentar informações incorretas como se fossem verdadeiras.

**Falta de contexto:** sem informações suficientes, pode sugerir soluções inadequadas.

**Falsos positivos:** pode identificar uma condição como vulnerável sem que exista uma falha real.

**Falsos negativos:** pode deixar de identificar uma vulnerabilidade existente.

**Exposição de informações:** o envio de códigos, credenciais e dados internos para ferramentas externas pode representar um risco de confidencialidade.

**Excesso de confiança:** recomendações automatizadas não devem ser consideradas corretas sem validação.

### Boas práticas

- Não compartilhar credenciais ou segredos.
- Utilizar ambientes de laboratório.
- Fornecer contexto suficiente.
- Revisar as recomendações.
- Validar correções.
- Restringir permissões das ferramentas utilizadas pelo agente.
- Registrar as análises e decisões importantes.

---

## 14. Principais aprendizados

| Conceito        | Aprendizado                                               |
| --------------- | --------------------------------------------------------- |
| Agentes de IA   | Sistemas orientados a objetivos e instruções.             |
| Harness         | Ambiente que organiza a execução do agente.               |
| Skills          | Instruções especializadas para determinadas tarefas.      |
| Knowledge       | Informações técnicas utilizadas como referência.          |
| Persona         | Orientações sobre comportamento e atuação do agente.      |
| Vulnerabilidade | Fraqueza em um sistema ou aplicação.                      |
| Ameaça          | Circunstância ou agente capaz de provocar danos.          |
| Risco           | Possibilidade de consequências negativas.                 |
| Tríade CIA      | Confidencialidade, integridade e disponibilidade.         |
| SQL Injection   | Falha relacionada à construção insegura de consultas SQL. |
| CVSS            | Sistema de avaliação da severidade de vulnerabilidades.   |
| AppSec          | Segurança durante o ciclo de vida das aplicações.         |
| DevSecOps       | Integração da segurança ao desenvolvimento e operações.   |

### Reflexão pessoal

Um dos principais aprendizados deste estudo foi compreender que a utilização de inteligência artificial na cibersegurança não depende apenas da capacidade do modelo de responder perguntas.

A qualidade das respostas também está relacionada ao contexto fornecido, às instruções utilizadas e ao conhecimento disponível para o agente.

O estudo das skills demonstrou como instruções organizadas podem direcionar uma IA para executar tarefas específicas de maneira mais estruturada.

Já o estudo de vulnerabilidades mostrou que identificar uma falha não é suficiente. É necessário compreender os ativos envolvidos, avaliar os impactos, considerar a probabilidade de exploração e recomendar uma correção adequada.

O exemplo de SQL Injection também reforçou a importância de práticas seguras de desenvolvimento, especialmente a utilização de consultas parametrizadas.

Outro ponto importante foi perceber que a inteligência artificial pode auxiliar profissionais de segurança, mas não substitui a análise crítica e a validação técnica.

A principal conclusão é que agentes especializados podem se tornar ferramentas úteis para atividades de AppSec, desde que sejam utilizados com contexto, critérios técnicos e supervisão adequada.

---

## 15. Considerações finais

Este projeto representa uma etapa inicial de estudo sobre a utilização de inteligência artificial aplicada à segurança de aplicações.
