## Desafio | Casos de Teste para Agendamento e Cancelamento (MedAgenda)  | Mentoria QA Heart Developers


### Objetivo
O desafio teve como finalidade aplicar diferentes técnicas de escrita de casos de teste, explorando metodologias adequadas para distintos contextos de negócio. Foram utilizados os formatos BDD e Step-by-Step, além da aplicação de Análise de Valor Limite, Tabela de Decisão e identificação de cenários de borda não explicitados na especificação do sistema MedAgenda.

---

### Estrutura da Entrega

#### 1. Escolha de formato

O **agendamento** foi documentado em **gherkin**, visando acessibilidade e compreensão por stakeholders não técnicos.

O **cancelamento** foi descrito em **Step-by-Step**, permitindo detalhamento preciso de entradas e saídas, adequado às regras específicas de negócio.

---

### 2. Cenários de Agendamento (BDD)
Foram elaborados cinco cenários: um de fluxo principal (agendamento com sucesso) e quatro alternativos (conflito de horários do médico, conflito de horários do paciente, pagamento recusado e agendamento em horário não permitido).

A escrita em Gherkin garantiu clareza e rastreabilidade das regras de negócio.

---

### 3. Casos de Cancelamento (Step-by-Step)
Foram definidos cinco casos de teste, aplicando Análise de Valor Limite em torno da regra das 2 horas.

Os cenários contemplaram cancelamentos com antecedência superior, exatamente igual e inferior ao limite, além de valores extremos (24h e 30 minutos).

Cada caso incluiu ID, título, pré-condições, prioridade, passos e resultado esperado, assegurando padronização e completude.

---

### 4. Tabela de Decisão
A tabela foi construída a partir da combinação de três variáveis: tipo de consulta, forma de pagamento e momento do cancelamento.

Quatro combinações foram destacadas como casos de teste relevantes.

Foram levantados questionamentos sobre prazos de estorno, diferenças entre Pix e cartão de crédito e forma de aplicação da multa, evidenciando ambiguidades não resolvidas pela especificação.

---

### 5. Cenários de borda

Três ambiguidades foram identificadas: indisponibilidade do sistema no momento do agendamento, necessidade de confirmação da consulta após lembrete e falha na plataforma de teleconsulta.

Para cada cenário, foram propostas perguntas direcionadas ao Product Owner e testes correspondentes, reforçando a importância da comunicação para esclarecer pontos críticos.

---

### Aprendizados
A utilização de gherkin demonstrou a eficácia de uma linguagem acessível para alinhar equipes técnicas e não técnicas.

O formato Step-by-Step evidenciou a importância da precisão em regras de negócio sensíveis, como cancelamentos e cobranças.

A Análise de Valor Limite mostrou-se essencial para validar fronteiras críticas, evitando falhas em cenários limítrofes.

A Tabela de Decisão permitiu visualizar combinações não triviais, ampliando a cobertura de testes e revelando ambiguidades.

A identificação de cenários de borda destacou a necessidade de explorar situações não descritas explicitamente, fortalecendo a robustez da especificação.