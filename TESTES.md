# Relatório de testes

## Introdução

Este documento apresenta o relatório de testes do Sistema de Judocas. O objetivo principal deste relatório é documentar os testes realizados no sistema, incluindo os casos de teste, resultados obtidos e possíveis problemas identificados.


## Casos de Teste

### E1 - Adicionar Aluno

**Objetivo:** Verificação da adição de um Aluno

**Tabela de Cenários:**

| Cenários | | |
|----------|---|---|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1 |
| Cenário 3 | Fluxo principal | Fluxo Alternativo 2 |

**Tabela de Decisão:**

| Id Cenário | 1 | 2 | 3 |
|------------|---|---|---|
| Selecionar Cadastrar Aluno | Sim | Sim | Sim |
| Dados Válidos | Sim | Não | Não |
| Dados Inválidos | Não | Sim | Sim |
| Dados Insuficientes | Não | Não | Sim |
| Pós-Condição | Confirmar filiação | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Testes:**

#### Cenário de teste 1: Inserir dados válidos

**Descrição:** Inserir dados válidos ao adicionar um Aluno

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: Calebe<br>Registro CBJ: 123456<br>CPF: 123456789-10<br>E-mail: calebe@fei.edu.br<br>Data de nascimento: 01/12/2000<br>RG: 1234567891<br>Órgão expedidor: Luis Inacio Lula da Silva<br>Fone 1: 11910002000<br>Fone 2: 11930004000<br>Rua: Avenida Castelo Branco<br>Número: 1000<br>Bairro: Alves Dias<br>Cidade: São Bernardo do Campo<br>Estado: São Paulo<br>CEP: 09800500|Confirmar filiação|Filiação confirmada|

**Evidência:**

![image](https://github.com/user-attachments/assets/8206494e-8305-4d4b-8210-bf34274e5916)

#### Cenário de teste 2: Inserir dados inválidos

**Descrição:** Inserir dados inválidos ao adicionar um Aluno

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: Cleber<br>Registro CBJ: 000000<br>CPF: abc<br>E-mail: clebermaster@@@<br>Data de nascimento: 02/12/2077<br>RG: 01<br>Órgão expedidor: _Bolsonaro_<br>Fone 1: bla<br>Fone 2: blu<br>Rua: Rua do cleber<br>Número: numero do cleber<br>Bairro: bairro do cleber<br>Cidade: cidade do cleber<br>Estado: 123<br>CEP: cep do cleber!|Informar dados inválidos|Filiação confirmada|

**Evidência:**

![image](https://github.com/user-attachments/assets/76c13115-b1f2-448c-83af-6e9d5aff2103)

#### Cenário de teste 3: Inserir dados insuficientes

**Descrição:** Inserir dados insuficientes ao adicionar um Aluno

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: Joana<br>Registro CBJ: 1344565<br>CPF: <br>E-mail: <br>Data de nascimento: <br>RG: <br>Órgão expedidor: <br>Fone 1: 11974747474<br>Fone 2: <br>Rua: <br>Número: <br>Bairro: Bairro da Joana<br>Cidade: <br>Estado: <br>CEP: CEP da Joana|Informar dados obrigatórios insuficientes|Filiação confirmada|

**Evidência:**

![image](https://github.com/user-attachments/assets/b5409e72-3c23-487f-a93e-c44d743b3c3e)

### E2 - Buscar Aluno

**Objetivo:** Verificação da busca de um Aluno

**Tabela de Cenários:**

| Cenários | | |
|----------|---|---|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1 |

**Tabela de Decisão:**

| Id Cenário | 1 | 2 |
|------------|---|---|
| Selecionar Buscar Aluno | Sim | Sim |
| Dados de Busca Válidos | Sim | Não |
| Aluno Encontrado | Sim | Não |
| Pós-Condição | Exibir dados do aluno | Informar que nenhum aluno foi encontrado |

**Testes:**

#### Cenário de teste 1: Inserir dados de busca válidos

**Descrição:** Inserir dados válidos ao buscar um Aluno

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: Calebe|Exibir dados do aluno|Exibir dados do aluno|

**Evidência:**

![image](https://github.com/user-attachments/assets/6bdc7c6a-747d-46ef-9d6e-c132a5741181)

#### Cenário de teste 2: Inserir dados de busca inválidos

**Descrição:** Inserir dados inválidos ao buscar um Aluno

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: pedro|Informar que nenhum aluno foi encontrado|Lista de alunos vazia sem nenhum tipo de mensagem de aviso|

**Evidência:**

![image](https://github.com/user-attachments/assets/88bd15b1-5288-4432-950d-f5f0832cd6b0)

### E3 - Atualizar Aluno

**Objetivo:** Verificação da atualização de um Aluno

**Tabela de Cenários:**

| Cenários | | |
|----------|---|---|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1 |
| Cenário 3 | Fluxo principal | Fluxo Alternativo 2 |

**Tabela de Decisão:**

| Id Cenário | 1 | 2 | 3 |
|------------|---|---|---|
| Selecionar Atualizar Aluno | Sim | Sim | Sim |
| Dados Válidos | Sim | Não | Não |
| Dados Inválidos | Não | Sim | Sim |
| Dados Insuficientes | Não | Não | Sim |
| Pós-Condição | Confirmar atualização | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Testes:**

#### Cenário de teste 1: Atualizar com dados válidos

**Descrição:** Atualizar dados de um aluno com informações válidas

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: Calebe de Paula<br>E-mail: calebe_professor@fei.edu.br|Confirmar atualização|Atualização confirmada|

**Evidência:**

![image](https://github.com/user-attachments/assets/c4b7afd7-e20b-45f5-823c-04fbeca67f1d)

#### Cenário de teste 2: Atualizar com dados inválidos

**Descrição:** Atualizar dados de um aluno com informações inválidas

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|E-mail: 123<br>Data de nascimento: 01/12/3000<br>RG: bla|Informar dados inválidos|Atualização confirmada|

**Evidência:**

![image](https://github.com/user-attachments/assets/ed5dfedc-5a0e-4e91-968a-1302cd6ed874)

#### Cenário de teste 3: Atualizar com dados insuficientes

**Descrição:** Atualizar dados de um aluno com informações insuficientes

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Registro CBJ: <br>CPF: <br>E-mail: <br>RG: <br>Órgão expedidor: <br>Fone 1: <br>Fone 2: <br>|Informar dados obrigatórios insuficientes|Atualização confirmada|

**Evidência:**

![image](https://github.com/user-attachments/assets/88b44426-7e6c-4a79-bad5-3260af57f683)

### E4 - Adicionar Professor

**Objetivo:** Verificação da adição de um Professor

**Tabela de Cenários:**

| Cenários | | |
|----------|---|---|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1 |
| Cenário 3 | Fluxo principal | Fluxo Alternativo 2 |

**Tabela de Decisão:**

| Id Cenário | 1 | 2 | 3 |
|------------|---|---|---|
| Selecionar Cadastrar Professor | Sim | Sim | Sim |
| Dados Válidos | Sim | Não | Não |
| Dados Inválidos | Não | Sim | Sim |
| Dados Insuficientes | Não | Não | Sim |
| Pós-Condição | Confirmar registro | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Testes:**

#### Cenário de teste 1: Inserir dados válidos

**Descrição:** Inserir dados válidos ao adicionar um Professor

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: Plinio<br>Registro CBJ: 1234567<br>CPF: 999999999<br>E-mail: plinio@plinio.com<br>Data de nascimento: 01/12/1990<br>RG: 987654321<br>Órgão expedidor: plinio enterprises<br>Fone 1: 11950504040<br>Fone 2: 11960607070<br>Rua: Rua do plinio<br>Número: 132<br>Bairro: bairro do plinio<br>Cidade: cidade do plinio<br>Estado: SP<br>CEP: 01123655|Confirmar registro|Registro confirmado               |

**Evidência:**

![image](https://github.com/user-attachments/assets/b2abcc00-c8c3-496a-838b-d180dd155fcd)

#### Cenário de teste 2: Inserir dados inválidos

**Descrição:** Inserir dados inválidos ao adicionar um Professor

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: 123<br>Registro CBJ: blaster<br>CPF: aaaaaaaaaaaaaaaaa<br>E-mail: 123master<br>Data de nascimento: 2322<br>RG: aaaaa<br>Órgão expedidor: ccccc<br>Fone 1: bbbbb<br>Fone 2: dddd<br>Rua: 1<br>Número: numero<br>Bairro: 2<br>Cidade: 3<br>Estado: 4<br>CEP: cep|Informar dados inválidos|Registro confirmado|

**Evidência:**

![image](https://github.com/user-attachments/assets/e2e32982-c440-4379-a669-b0cb1bd67acb)

#### Cenário de teste 3: Inserir dados insuficientes ao adicionar um Professor

**Descrição:** Inserir dados insuficientes ao adicionar um Aluno

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: pringles<br>Registro CBJ: <br>CPF: <br>E-mail: <br>Data de nascimento: <br>RG: <br>Órgão expedidor: <br>Fone 1: <br>Fone 2: <br>Rua: <br>Número: <br>Bairro: <br>Cidade: <br>Estado: <br>CEP: |Informar dados obrigatórios insuficientes|Registro confirmado|

**Evidência:**

![image](https://github.com/user-attachments/assets/9bd475d2-f061-499e-95e4-8298681c475a)

### E5 - Buscar Professor

**Objetivo:** Verificação da busca de um Professor

**Tabela de Cenários:**

| Cenários | | |
|----------|---|---|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1 |

**Tabela de Decisão:**

| Id Cenário | 1 | 2 |
|------------|---|---|
| Selecionar Buscar Professor | Sim | Sim |
| Dados de Busca Válidos | Sim | Não |
| Professor Encontrado | Sim | Não |
| Pós-Condição | Exibir dados do professor | Informar professor não encontrado |

**Testes:**

#### Cenário de teste 1: Buscar professor existente

**Descrição:** Buscar um professor que existe no sistema

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: pringles|Exibir dados do professor|Exibir dados do professor|

**Evidência:**

![image](https://github.com/user-attachments/assets/d15c65b3-6a7b-450c-82a8-f7f777635323)

#### Cenário de teste 2: Buscar professor inexistente

**Descrição:** Buscar um professor que não existe no sistema

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: leila|Informar professor não encontrado|Lista de professores vazia sem nenhum tipo de mensagem de aviso|

**Evidência:**

![image](https://github.com/user-attachments/assets/81514d48-36cf-4d26-ae6c-e774b0c136af)

### E6 - Atualizar Professor

**Objetivo:** Verificação da atualização de um Professor

**Tabela de Cenários:**

| Cenários | | |
|----------|---|---|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1 |
| Cenário 3 | Fluxo principal | Fluxo Alternativo 2 |

**Tabela de Decisão:**

| Id Cenário | 1 | 2 | 3 |
|------------|---|---|---|
| Selecionar Atualizar Professor | Sim | Sim | Sim |
| Dados Válidos | Sim | Não | Não |
| Dados Inválidos | Não | Sim | Sim |
| Dados Insuficientes | Não | Não | Sim |
| Pós-Condição | Confirmar atualização | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Testes:**

#### Cenário de teste 1: Atualizar com dados válidos

**Descrição:** Atualizar dados de um professor com informações válidas

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|E-mail :plinio@plinio.com.br<br>Estado: SC|Confirmar atualização|Atualização confirmada|

**Evidência:**

![image](https://github.com/user-attachments/assets/df4cabfb-9609-48c2-88b2-ca8d44831fe1)

#### Cenário de teste 2: Atualizar com dados inválidos

**Descrição:** Atualizar dados de um professor com informações inválidas

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|E-mail: 111111111111<br>Data de nascimento: 01/12/1900<br>Órgão expedidor: 1<br>Fone 1: bleble<br>Fone 2: blabla<br>Número: numero do plinio|Informar dados inválidos|Atualização confirmada|

**Evidência:**

![image](https://github.com/user-attachments/assets/f5e187f5-5afb-43f0-9753-34c051f13044)

#### Cenário de teste 3: Atualizar com dados insuficientes

**Descrição:** Atualizar dados de um professor com informações insuficientes

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Registro CBJ: <br>CPF: <br>E-mail: <br>Data de nascimento: <br>RG: <br>Órgão expedidor: <br>Fone 1: <br>Fone 2: |Informar dados obrigatórios insuficientes|Atualização confirmada|

**Evidência:**

![image](https://github.com/user-attachments/assets/0e5dc313-e2be-4879-95e6-b4f720ab35bd)

### E7 - Adicionar Entidade

**Objetivo:** Verificação da adição de uma Entidade

**Tabela de Cenários:**

| Cenários | | |
|----------|---|---|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1 |
| Cenário 3 | Fluxo principal | Fluxo Alternativo 2 |

**Tabela de Decisão:**

| Id Cenário | 1 | 2 | 3 |
|------------|---|---|---|
| Selecionar Cadastrar Entidade | Sim | Sim | Sim |
| Dados Válidos | Sim | Não | Não |
| Dados Inválidos | Não | Sim | Sim |
| Dados Insuficientes | Não | Não | Sim |
| Pós-Condição | Confirmar registro | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Testes:**

#### Cenário de teste 1: Inserir dados válidos

**Descrição:** Inserir dados válidos ao adicionar uma Entidade

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Entidade: Augustus suco de braço ltda<br>CNPJ: 123456789<br>Telefone 1: 11910009000<br>Telefone 2: 11888888888<br>Rua: fei<br>Número: 123<br>Bairro: campus<br>Cidade: sao bernardo<br>Estado: sp<br>CEP: 1234567|Confirmar registro|Registro confirmado|

**Evidência:**

![image](https://github.com/user-attachments/assets/7fe50089-4cca-4670-bcf8-fd9b1b69b2ab)

#### Cenário de teste 2: Inserir dados inválidos

**Descrição:** Inserir dados inválidos ao adicionar uma Entidade

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Entidade: 1<br>CNPJ: blebs<br>Telefone 1: blobs<br>Telefone 2: blabls<br>Rua: 1<br>Número: a<br>Bairro: 1<br>Cidade: 1<br>Estado: 1<br>CEP: a|Informar dados inválidos|Registro confirmado|

**Evidência:**

![image](https://github.com/user-attachments/assets/2e75d5f3-a6ba-4a4e-927d-70e637210acc)

#### Cenário de teste 3: Inserir dados insuficientes

**Descrição:** Inserir dados insuficientes ao adicionar um Aluno

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Entidade: <br>CNPJ: <br>Telefone 1: <br>Telefone 2: <br>Rua: <br>Número: <br>Bairro: <br>Cidade: <br>Estado: <br>CEP: |Informar dados obrigatórios insuficientes|Registro confirmado|

**Evidência:**

![image](https://github.com/user-attachments/assets/da460119-fc10-45a2-9129-646aa6973673)

### E8 - Buscar Entidade

**Objetivo:** Verificação da busca de uma Entidade

**Tabela de Cenários:**

| Cenários | | |
|----------|---|---|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1 |

**Tabela de Decisão:**

| Id Cenário | 1 | 2 |
|------------|---|---|
| Selecionar Buscar Entidade | Sim | Sim |
| Dados de Busca Válidos | Sim | Não |
| Entidade Encontrada | Sim | Não |
| Pós-Condição | Exibir dados da entidade | Informar entidade não encontrada |

**Testes:**

#### Cenário de teste 1: Buscar entidade existente

**Descrição:** Buscar uma entidade que existe no sistema

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: Augustus suco de braço ltda|Exibir dados da entidade|Exibir dados da entidade|

**Evidência:**

![image](https://github.com/user-attachments/assets/b35e882a-b8ed-4fe3-b8f7-831d2aef86b8)

#### Cenário de teste 2: Buscar entidade inexistente

**Descrição:** Buscar uma entidade que não existe no sistema

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Nome: cyberpunk|Informar entidade não encontrada|Lista de entidades vazia sem nenhum tipo de mensagem de aviso|

**Evidência:**

![image](https://github.com/user-attachments/assets/52272818-a192-43db-8d68-4fdb6bd25c68)

### E9 - Atualizar Entidade

**Objetivo:** Verificação da atualização de uma Entidade

**Tabela de Cenários:**

| Cenários | | |
|----------|---|---|
| Cenário 1 | Fluxo principal | |
| Cenário 2 | Fluxo principal | Fluxo Alternativo 1 |
| Cenário 3 | Fluxo principal | Fluxo Alternativo 2 |

**Tabela de Decisão:**

| Id Cenário | 1 | 2 | 3 |
|------------|---|---|---|
| Selecionar Atualizar Entidade | Sim | Sim | Sim |
| Dados Válidos | Sim | Não | Não |
| Dados Inválidos | Não | Sim | Sim |
| Dados Insuficientes | Não | Não | Sim |
| Pós-Condição | Confirmar atualização | Informar dados inválidos | Informar dados obrigatórios insuficientes |

**Testes:**

#### Cenário de teste 1: Atualizar com dados válidos

**Descrição:** Atualizar dados de uma entidade com informações válidas

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|Entidade: Augusuts arm juices incorporated<br>Rua: refeitorio<br>Número: 456|Confirmar atualização|Atualização confirmada|

**Evidência:**

![image](https://github.com/user-attachments/assets/053c7aee-4c80-44c4-97d1-a1507589ed6d)

#### Cenário de teste 2: Atualizar com dados inválidos

**Descrição:** Atualizar dados de uma entidade com informações inválidas

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|CNPJ: a<br>Telefone 1: b<br>Telefone 2: c<br>Número: d<br>CEP: e|Informar dados inválidos|Atualização confirmada|

**Evidência:**

![image](https://github.com/user-attachments/assets/c11527b5-836f-4e50-86e0-59fe63c4dbf0)

#### Cenário de teste 3: Inserir dados insuficientes

**Descrição:** Inserir dados insuficientes ao adicionar uma entidade

| Entrada | Resultado Esperado | Resultado Obtido |
|---------|-------------------|-------------------|
|CNPJ: <br>Telefone 1: <br>Telefone 2: <br>Rua: <br>Número: <br>Bairro: <br>Cidade: <br>Estado: <br>CEP: |Informar dados obrigatórios insuficientes|Atualização confirmada|

**Evidência:**

![image](https://github.com/user-attachments/assets/ee522af1-d494-4c31-875a-d2be16c404e9)