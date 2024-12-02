# Relatório de testes

## Introdução

Este documento apresenta o relatório de testes do Sistema de Judocas. O objetivo principal deste relatório é documentar os testes realizados no sistema, incluindo os casos de teste, resultados obtidos e possíveis problemas identificados.

## Casos de Teste

### CT001 - Verificação da adição de um Aluno

**Objetivo:** Verificar se é possível adicionar um novo Aluno ao sistema

**Procedimentos:**
1. Selecione a opção "Novo Aluno"
2. Preencha os campos com as informações do Aluno
3. Selecione o botão "Cadastrar"

**Tabela de Decisão:**

| Condições                   | R1 | R2 | R3 | R4 |
|-----------------------------|----|----|----|----|
| Todos os campos preenchidos | S  | S  | N  | N  |
| Dados válidos               | S  | N  | S  | N  |
| Ações                       |    |    |    |    |
| Cadastrar aluno             | X  |    |    |    |
| Exibir mensagem de erro     |    | X  | X  | X  |

**Testes:**

#### Cenário de teste 1: Inserir dados válidos

**Descrição:** Inserir dados válidos ao adicionar um Aluno

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

#### Cenário de teste 2: Inserir dados inválidos

**Descrição:** Inserir dados inválidos ao adicionar um Aluno

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

#### Cenário de teste 3: Campos obrigatórios em branco

**Descrição:** Tentar cadastrar um Aluno deixando campos obrigatórios em branco

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

### CT002 - Verificação da adição de um Professor

**Objetivo:** Verificar se é possível adicionar um novo Professor ao sistema

**Procedimentos:**
1. Selecione a opção "Novo Professor"
2. Preencha os campos com as informações do Professor
3. Selecione o botão "Cadastrar"

**Tabela de Decisão:**

| Condições                   | R1 | R2 | R3 | R4 |
|-----------------------------|----|----|----|----|
| Todos os campos preenchidos | S  | S  | N  | N  |
| Dados válidos               | S  | N  | S  | N  |
| Ações                       |    |    |    |    |
| Cadastrar professor         | X  |    |    |    |
| Exibir mensagem de erro     |    | X  | X  | X  |

**Testes:**

#### Cenário de teste 1: Inserir dados válidos

**Descrição:** Inserir dados válidos ao adicionar um Professor

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

#### Cenário de teste 2: Inserir dados inválidos

**Descrição:** Inserir dados inválidos ao adicionar um Professor

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

#### Cenário de teste 3: Campos obrigatórios em branco

**Descrição:** Tentar cadastrar um Professor deixando campos obrigatórios em branco

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

### CT003 - Verificação da adição de uma Entidade

**Objetivo:** Verificar se é possível adicionar uma nova Entidade ao sistema

**Procedimentos:**
1. Selecione a opção "Nova Entidade"
2. Preencha os campos com as informações da Entidade
3. Selecione o botão "Cadastrar"

**Tabela de Decisão:**

| Condições                   | R1 | R2 | R3 | R4 |
|-----------------------------|----|----|----|----|
| Todos os campos preenchidos | S  | S  | N  | N  |
| Dados válidos               | S  | N  | S  | N  |
| Ações                       |    |    |    |    |
| Cadastrar entidade          | X  |    |    |    |
| Exibir mensagem de erro     |    | X  | X  | X  |

**Testes:**

#### Cenário de teste 1: Inserir dados válidos

**Descrição:** Inserir dados válidos ao adicionar uma Entidade

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

#### Cenário de teste 2: Inserir dados inválidos

**Descrição:** Inserir dados inválidos ao adicionar uma Entidade

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

#### Cenário de teste 3: Campos obrigatórios em branco

**Descrição:** Tentar cadastrar uma Entidade deixando campos obrigatórios em branco

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

### CT004 - Verificação da adição de um Evento

**Objetivo:** Verificar se é possível adicionar um novo Evento ao sistema

**Procedimentos:**
1. Selecione a opção "Novo Evento"
2. Preencha os campos com as informações do Evento
3. Selecione o botão "Cadastrar"

**Tabela de Decisão:**

| Condições                   | R1 | R2 | R3 | R4 |
|-----------------------------|----|----|----|----|
| Todos os campos preenchidos | S  | S  | N  | N  |
| Dados válidos               | S  | N  | S  | N  |
| Ações                       |    |    |    |    |
| Cadastrar evento            | X  |    |    |    |
| Exibir mensagem de erro     |    | X  | X  | X  |

**Testes:**

#### Cenário de teste 1: Inserir dados válidos

**Descrição:** Inserir dados válidos ao adicionar um Evento

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

#### Cenário de teste 2: Inserir dados inválidos

**Descrição:** Inserir dados inválidos ao adicionar um Evento

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

#### Cenário de teste 3: Campos obrigatórios em branco

**Descrição:** Tentar cadastrar um Evento deixando campos obrigatórios em branco

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

### CT005 - Verificação da adição de um Exame

**Objetivo:** Verificar se é possível adicionar um novo Exame ao sistema

**Procedimentos:**
1. Selecione a opção "Novo Exame"
2. Preencha os campos com as informações do Exame
3. Selecione o botão "Cadastrar"

**Tabela de Decisão:**

| Condições                   | R1 | R2 | R3 | R4 |
|-----------------------------|----|----|----|----|
| Todos os campos preenchidos | S  | S  | N  | N  |
| Dados válidos               | S  | N  | S  | N  |
| Ações                       |    |    |    |    |
| Cadastrar exame             | X  |    |    |    |
| Exibir mensagem de erro     |    | X  | X  | X  |

**Testes:**

#### Cenário de teste 1: Inserir dados válidos

**Descrição:** Inserir dados válidos ao adicionar um Exame

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

#### Cenário de teste 2: Inserir dados inválidos

**Descrição:** Inserir dados inválidos ao adicionar um Exame

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |

#### Cenário de teste 3: Campos obrigatórios em branco

**Descrição:** Tentar cadastrar um Exame deixando campos obrigatórios em branco

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|---------------------|-------------------|
|         |                     |                   |