# Atividade Avaliativa – Testes de Sistema e Testes de Aceitação

**Disciplina:** Qualidade de Software (QA)  
**Tema:** Criação, diferenciação e análise de casos de teste de Sistema e de Aceitação.

---

# Objetivo

Praticar a criação, diferenciação e análise de casos de teste de sistema e de aceitação, utilizando uma estrutura padronizada e justificando tecnicamente cada escolha.

---

# Etapa 1 – Compreensão do Cenário

## Cenário

Um sistema bancário permite que usuários realizem login, acessem sua conta e visualizem seu saldo atual.

---

## Funcionalidades Envolvidas

- Login do usuário
- Validação de credenciais
- Acesso à conta bancária
- Consulta de saldo
- Exibição do saldo em tela

---

## Fluxo Principal

1. Usuário acessa a tela de login.
2. Informa usuário e senha válidos.
3. Sistema autentica o usuário.
4. Sistema abre a tela principal da conta.
5. Usuário acessa a opção "Consultar Saldo".
6. Sistema apresenta o saldo disponível.

---

## Variações de Fluxo

- Usuário informa senha incorreta.
- Usuário informa login inexistente.
- Usuário tenta acessar o saldo sem realizar login.
- Sistema apresenta mensagem de erro de autenticação.

---

# Etapa 2 – Testes de Sistema

## Teste de Sistema 01

| Campo | Descrição |
|--------|-----------|
| **ID** | TS-001 |
| **Título** | Login com credenciais válidas |
| **Pré-condições** | Usuário cadastrado no sistema |
| **Passos** | 1. Abrir sistema.<br>2. Informar usuário válido.<br>3. Informar senha válida.<br>4. Clicar em Entrar. |
| **Resultado Esperado** | Sistema autentica o usuário e exibe a tela principal da conta. |

---

## Teste de Sistema 02

| Campo | Descrição |
|--------|-----------|
| **ID** | TS-002 |
| **Título** | Visualizar saldo após login |
| **Pré-condições** | Usuário autenticado |
| **Passos** | 1. Realizar login.<br>2. Selecionar "Consultar Saldo". |
| **Resultado Esperado** | Sistema apresenta corretamente o saldo disponível da conta. |

---

## Teste de Sistema 03 (Fluxo Alternativo)

| Campo | Descrição |
|--------|-----------|
| **ID** | TS-003 |
| **Título** | Login com senha incorreta |
| **Pré-condições** | Usuário cadastrado |
| **Passos** | 1. Informar usuário válido.<br>2. Informar senha incorreta.<br>3. Clicar em Entrar. |
| **Resultado Esperado** | Sistema impede o acesso e apresenta mensagem de erro. |

---

## Teste de Sistema 04 (Fluxo Alternativo)

| Campo | Descrição |
|--------|-----------|
| **ID** | TS-004 |
| **Título** | Acesso ao saldo sem autenticação |
| **Pré-condições** | Usuário não autenticado |
| **Passos** | 1. Tentar acessar a tela de saldo diretamente. |
| **Resultado Esperado** | Sistema bloqueia o acesso e redireciona para a tela de login. |

---

# Etapa 3 – Testes de Aceitação

## Teste de Aceitação 01

| Campo | Descrição |
|--------|-----------|
| **ID** | TA-001 |
| **Título** | Cliente acessa sua conta com sucesso |
| **Pré-condições** | Cliente possui cadastro ativo |
| **Passos** | 1. Informar login.<br>2. Informar senha válida.<br>3. Entrar no sistema. |
| **Resultado Esperado** | Cliente consegue acessar sua conta de forma segura e rápida. |

---

## Teste de Aceitação 02

| Campo | Descrição |
|--------|-----------|
| **ID** | TA-002 |
| **Título** | Cliente consulta saldo |
| **Pré-condições** | Cliente autenticado |
| **Passos** | 1. Acessar menu "Saldo". |
| **Resultado Esperado** | Cliente visualiza o saldo atualizado da conta, atendendo à necessidade de consulta financeira. |

---

## Teste de Aceitação 03 (Fluxo Alternativo)

| Campo | Descrição |
|--------|-----------|
| **ID** | TA-003 |
| **Título** | Cliente informa senha inválida |
| **Pré-condições** | Cliente cadastrado |
| **Passos** | 1. Informar senha incorreta.<br>2. Tentar acessar. |
| **Resultado Esperado** | Cliente recebe mensagem clara informando que as credenciais são inválidas, preservando a segurança da conta. |

---

## Teste de Aceitação 04 (Fluxo Alternativo)

| Campo | Descrição |
|--------|-----------|
| **ID** | TA-004 |
| **Título** | Cliente tenta acessar saldo sem login |
| **Pré-condições** | Cliente não autenticado |
| **Passos** | 1. Acessar diretamente a página de saldo. |
| **Resultado Esperado** | Sistema solicita autenticação antes de permitir o acesso às informações da conta. |

---

# Etapa 4 – Justificativa e Classificação

## TS-001

### Por que é um teste de sistema?

Valida o funcionamento integrado entre a tela de login, autenticação e abertura da conta.

### Objetivo

Garantir que o sistema execute corretamente o fluxo de autenticação.

### Ponto de Vista

Técnico.

### Tipo de Validação

Funcionamento integrado do sistema.

---

## TS-002

### Por que é um teste de sistema?

Verifica a integração entre autenticação e consulta de saldo.

### Objetivo

Garantir que o saldo seja exibido corretamente.

### Ponto de Vista

Técnico.

### Tipo de Validação

Integração entre funcionalidades.

---

## TS-003

### Por que é um teste de sistema?

Valida como o sistema responde a uma autenticação inválida.

### Objetivo

Garantir tratamento adequado de erro.

### Ponto de Vista

Técnico.

### Tipo de Validação

Fluxo alternativo.

---

## TS-004

### Por que é um teste de sistema?

Confirma que o sistema protege funcionalidades restritas.

### Objetivo

Garantir controle de acesso.

### Ponto de Vista

Técnico.

### Tipo de Validação

Segurança de navegação.

---

## TA-001

### Por que é um teste de aceitação?

Valida que o usuário consegue acessar sua conta conforme esperado pelo negócio.

### Objetivo

Confirmar que a funcionalidade atende ao cliente.

### Ponto de Vista

Usuário final.

### Tipo de Validação

Valor entregue ao cliente.

---

## TA-002

### Por que é um teste de aceitação?

Verifica que o cliente consegue consultar seu saldo de forma simples.

### Objetivo

Garantir que a funcionalidade cumpra seu propósito.

### Ponto de Vista

Negócio.

### Tipo de Validação

Experiência do usuário.

---

## TA-003

### Por que é um teste de aceitação?

Confirma que o cliente recebe uma mensagem clara quando ocorre erro de autenticação.

### Objetivo

Garantir segurança e boa experiência.

### Ponto de Vista

Usuário.

### Tipo de Validação

Critério de aceitação.

---

## TA-004

### Por que é um teste de aceitação?

Garante que informações bancárias permaneçam protegidas.

### Objetivo

Validar requisito de segurança do negócio.

### Ponto de Vista

Usuário e negócio.

### Tipo de Validação

Critério funcional de aceitação.

---

# Etapa 5 – Revisão por Pares

## Itens Avaliados

| Critério | Avaliação |
|----------|-----------|
| Clareza dos casos de teste | ✔ Atendido |
| Estrutura padronizada | ✔ Atendido |
| Coerência entre objetivo e tipo de teste | ✔ Atendido |
| Resultado esperado bem definido | ✔ Atendido |
| Diferença entre teste de sistema e aceitação | ✔ Atendido |

---

# Conclusão

Nesta atividade foram elaborados casos de teste de Sistema e de Aceitação para um sistema bancário, diferenciando claramente os objetivos de cada tipo de teste.

Os testes de Sistema validam o funcionamento técnico e a integração entre funcionalidades, enquanto os testes de Aceitação verificam se as funcionalidades entregam valor ao usuário e atendem às necessidades do negócio.

Com isso, foi possível compreender a importância da correta classificação dos testes dentro do processo de garantia da qualidade de software.

---

## Autor

**José Mario Farias da Silva Junior**

Curso de Análise e Desenvolvimento de Sistemas

QA – Testes de Software
