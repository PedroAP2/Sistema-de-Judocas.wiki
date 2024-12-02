## INTRODUÇÃO
Esta sessão tem como objetivo documentar os testes de acordo com os requisitos e especificações do projeto

### CASO DE USO - E1

## Tabela de Cenários

| Cenários | Fluxos |
|----------|---------|
| Cenário 1 | Fluxo principal |
| Cenário 2 | Fluxo principal, Fluxo Alternativo 1 |
| Cenário 3 | Fluxo principal, Fluxo Alternativo 2 |

## Tabela de Decisão

| Critério | 1 | 2 | 3 |
|----------|---|---|---|
| Selecionar Cadastrar Aluno | Sim | Sim | Sim |
| Dados Válidos | Sim | Não | Não |
| Dados Inválidos | Não | Sim | Sim |
| Dados Insuficientes | Não | Não | Sim |
| Pós-Condição | Confirmar filiação | Informar dados inválidos | Informar dados obrigatórios insuficientes |

Objetivo: Validar o cadastro de um novo Aluno

## Etapas do processo

1. Acessar a função "Novo Aluno"
2. Inserir os dados do Aluno nos campos apropriados
3. Confirmar o cadastro clicando em "Cadastrar"

## Teste de funcionalidade

**Cenário: Cadastro com informações válidas**

Descrição: Realizar o cadastro de um Aluno utilizando dados corretos e completos

Resultado previsto:
- Confirmação do sistema sobre a inclusão do Aluno
- Atribuição e exibição do número de filiação do Aluno




