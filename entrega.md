## 1. Escolha de formato

**Agendamento**: nesse caso será escolhido o formato de teste em BDD, pois envolve demais pessoas da empresa que não são tão técnicas e esse método de escrita possibilita o fácil entendimento de todos, além de ser fácil de manter.

**Cancelamento**: nessa funcionalidade há regras muito específicas, e os casos de teste devem envolver técnicas como partição de equivalência e análise de valor limite, então o ideal é utilizar a escrita Step by Step, com passos e entradas bem definidas.

---

## 2. Cenários de Agendamento de Consulta (formato BDD)

**Funcionalidade:** Agendamento de consulta

    Cenário: Agendamento de consulta com sucesso
        Dado que eu sou um paciente
        E entro no sistema com minhas credenciais válidas
        E existe um médico com horário disponível na agenda
        Quando eu acesso a plataforma e seleciono um horário disponível
        E realizo o pagamento com sucesso
        Então a consulta é salva com sucesso
        E recebo um e-mail de confirmação
---
    Cenário: Conflito de horários do médico
        Dado que eu sou um paciente
        E entro no sistema com minhas credenciais válidas
        E existe um médico que já possui uma consulta agendada em um horário
        Quando eu acesso a plataforma e seleciono um horário já agendado
        Então a consulta não deve ser registrada
        E o sistema deve exibir uma mensagem de erro
---
    Cenário: Conflito de horários do paciente
        Dado que eu sou um paciente
        E entro no sistema com minhas credenciais válidas
        E já tenho uma consulta agendada em um horário
        Quando eu tento agendar outra consulta nesse mesmo horário
        Então o agendamento não deve ser registrado
        E o sistema deve exibir uma mensagem de erro
---
    Cenário: Pagamento recusado
        Dado que eu sou um paciente
        E entro no sistema com minhas credenciais válidas
        E existe um médico com horário disponível na agenda
        Quando eu acesso a plataforma e seleciono um horário disponível
        E o pagamento da consulta é recusado
        Então a consulta não deve ser registrada
        E o sistema deve exibir uma mensagem de erro
---
    Cenário: Agendamento de consulta em horário não permitido
        Dado que eu sou um paciente
        E entro no sistema com minhas credenciais válidas
        E existe um médico com horário disponível na agenda
        Quando eu acesso a plataforma e seleciono um horário fora do horário de atendimento do médico
        Então a consulta não deve ser registrada
        E o sistema deve exibir uma mensagem de erro

---

## 3. Casos de Cancelamento de Consulta (formato Step-by-Step)

ID: TC-001
Título: Cancelamento com 2h de antecedência
Pré-condições: Usuário logado na plataforma, com uma consulta agendada
Prioridade: Alta

Passos:
1. Acessar a tela de agendamentos
2. Clicar no botão "Cancelar"
3. Confirmar o cancelamento quando o sistema solicitar a confirmação.

Resultado esperado:
A consulta é cancelada com sucesso.
Deve haver cobrança de multa de 0% do valor da consulta (sem multa).
O pagamento deverá ser estornado conforme os prazos já informados ao cliente.

---

ID: TC-002
Título: Cancelamento com 2:01h de antecedência
Pré-condições: Usuário logado na plataforma, com uma consulta agendada
Prioridade: Alta

Passos:
1. Acessar a tela de agendamentos
2. Clicar no botão "Cancelar"
3. Confirmar o cancelamento quando o sistema solicitar a confirmação.

Resultado esperado:
A consulta é cancelada com sucesso.
Deve haver cobrança de multa de 0% do valor da consulta (sem multa).
O pagamento deverá ser estornado conforme os prazos já informados ao cliente.

--- 

ID: TC-003
Título: Cancelamento com 24h de antecedência
Pré-condições: Usuário logado na plataforma, com uma consulta agendada
Prioridade: Alta

Passos:
1. Acessar a tela de agendamentos
2. Clicar no botão "Cancelar"
3. Confirmar o cancelamento quando o sistema solicitar a confirmação.

Resultado esperado:
A consulta é cancelada com sucesso.
Deve haver cobrança de multa de 0% do valor da consulta (sem multa).
O pagamento deverá ser estornado conforme os prazos já informados ao cliente.

---

ID: TC-004
Título: Cancelamento com 1:59h de antecedência
Pré-condições: Usuário logado na plataforma, com uma consulta agendada
Prioridade: Alta

Passos:
1. Acessar a tela de agendamentos
2. Clicar no botão "Cancelar"
3. Confirmar o cancelamento quando o sistema solicitar a confirmação.

Resultado esperado:
A consulta é cancelada com sucesso.
Deve ser cobrada uma multa no valor de 30% da consulta.
O pagamento deverá ser estornado conforme os prazos já informados ao cliente.

---
ID: TC-005
Título: Cancelamento com 30 minutos de antecedência
Pré-condições: Usuário logado na plataforma, com uma consulta agendada
Prioridade: Alta

Passos:
1. Acessar a tela de agendamentos
2. Clicar no botão "Cancelar"
3. Confirmar o cancelamento quando o sistema solicitar a confirmação.

Resultado esperado:
A consulta é cancelada com sucesso.
Deve ser cobrada uma multa no valor de 30% da consulta.
O pagamento deverá ser estornado conforme os prazos já informados ao cliente.

---

## 4. Tabela de Decisão

| Tipo de Consulta  | Forma de Pagamento | Momento do cancelamento | Gera multa de cancelamento? |
|----------|----------|----------|---------|
| Presencial  | Cartão de Crédito  | Mais de 2h | Sem multa |
| Teleconsulta | Pix | Menos de 2h  | Com multa |
| Presencial | Pix | Menos de 2h | Com multa    |
| Teleconsulta | Cartão de Crédito | Mais de 2h | Sem multa |


1. Questionamentos após realizar a tabela de decisão:

- Como funcionam os prazos de estorno dos meios de pagamento?

- Pix e cartão de crédito são estornados com o mesmo prazo?

- Em caso de multa de cancelamento, o cliente recebe o estorno referente ao valor da consulta menos a multa, ou deve ser uma transação separada? 

2. Em relação aos casos, de testes, todas as 4 combinações geradas pela tabela de decisão serão consideradas em futuros testes. O questionamento acerca dos meios de pagamento também irá gerar casos de testes.
---

## 5. Cenários de borda que a regra de negócio não deixa claro

#### 1. Indisponibilidade do sistema no momento do agendamento

- **Pergunta:** Se o sistema estiver fora do ar, a consulta é registrada depois ou o paciente precisa refazer o processo?

- **Teste:** simular indisponibilidade durante o agendamento e verificar se há fila de processamento ou perda da solicitação.
---

2. #### Confirmação da consulta pelo paciente após o lembrete

- **Pergunta:** O paciente precisa confirmar a consulta quando recebe o lembrete? Se sim, o que acontece se não responder?

- **Teste:** agendar uma consulta, enviar lembrete e não confirmar para observar se o sistema cancela automaticamente ou mantém a consulta.
---
3. #### Indisponibilidade do sistema de teleconsulta

- **Pergunta:** Se o sistema de teleconsulta ficar indisponível, a consulta é cancelada automaticamente ou remarcada?

- **Teste:** simular falha na plataforma de teleconsulta e verificar se o sistema gera cancelamento, reagendamento ou outra ação.

---
