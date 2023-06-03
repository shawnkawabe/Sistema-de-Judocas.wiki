# Caso de Uso E1 - Adicionar Aluno

## Tabela cenário
Cenário | Fluxos
-- | --
1 | FP
2 | FP - FA 6a
3 | FP - FA 6b

## Tabela decisão
| CENÁRIO          | 1   | 2   | 3   |
|------------------|-----|-----|-----|
| Dados obrigatórios | Sim | Sim | Não |
| Dados inválidos     | Não | Sim | Não |
| Botão cadastrar     | Sim | Sim | Sim |
| AÇÃO                  |     |     |     |
| Pós-condição        | Confirma cadastro do aluno | Informa que os dados não são válidos | Informa que os dados obrigatórios não foram preenchidos |


# Caso de Uso E2 - Buscar Aluno

## Tabela cenário
| Cenário | Fluxos           |
|---------|------------------|
| 1       | FP               |
| 2       | FP - FA.4.a      |

## Tabela decisão
| CENÁRIO         | 1            | 2              |
|-----------------|--------------|----------------|
| Nome do aluno   | Nome válido  | Nome inválido  |
| Botão buscar    | Sim          | Sim            |
| AÇÃO            |              |                |
| Pós condição    | Mostra lista de alunos  | Notifica que nenhum aluno foi encontrado  |

# Caso de Uso E3 - Atualizar Aluno

## Tabela cenário
| Cenário | Fluxos           |
|---------|------------------|
| 1       | FP               |
| 2       | FP - FA.3a       |
| 3       | FP - FA.6a       |
| 4       | FP - FA.6b       |

## Tabela decisão
| DECISÃO           | 1   | 2   | 3   | 4   |
|-------------------|-----|-----|-----|-----|
| Conhece dados     | Ø   | Não | Ø   | Ø   |
| Dados obrigatórios | Sim | Ø   | Ø   | Não |
| Dados inválidos    | Não | Ø   | Sim | Ø   |
| Botão atualizar   | Sim | Não | Sim | Sim |
| Botão buscar      | Não | Sim | Não | Não |
| AÇÃO               |     |     |     |     |
| Pos-condição      | Atualiza dados do aluno | Retorna todos os alunos | O sistema informa que os dados são inválidos | O sistema informa que os dados obrigatórios não foram preenchidos |

# Caso de Uso E4 - Adicionar Professor

## Tabela cenário
| Cenário | Fluxos           |
|---------|------------------|
| 1       | FP               |
| 2       | FP - FA.4.4a     |
| 3       | FP - FA.7a       |
| 4       | FP - FA.7b       |

## Tabela decisão
| Cenário               | 1   | 2   | 3   | 4   |
|-----------------------|-----|-----|-----|-----|
| Professor cadastrado  | Ø   | Não | Ø   | Ø   |
| Dados obrigatórios    | Sim | Sim | Sim | Não |
| Dados inválidos       | Não | Não | Sim | Ø   |
| Botão confirmar       | Sim | Não | Não | Sim |
| Botão buscar          | Não | Sim | Sim | Não |
| AÇÃO                  |     |     |     |     |
| Pós condição          | Confirma o cadastro do professor | Informa que não encontrou resultado | Informa que os dados não são válidos | Informa que os dados não foram fornecidos |

# Caso de Uso E5 - Buscar Professor

## Tabela cenário
| Cenário | Fluxos           |
|---------|------------------|
| 1       | FP               |
| 2       | FP - FA.4a       |

## Tabela decisão
| Cenário           | 1            | 2              |
|-------------------|--------------|----------------|
| Nome do professor | Nome válido  | Nome inválido  |
| Botão buscar      | Sim          | Sim            |
| AÇÃO              |              |                |
| Pós condição      | Mostra lista de professores  | Notifica que nenhum professor foi encontrado  |

# Caso de Uso E6 - Atualizar Professor

## Tabela cenário
| Cenário | Fluxos           |
|---------|------------------|
| 1       | FP               |
| 2       | FP - FA.3a       |
| 3       | FP - FA.6a       |
| 4       | FP - FA.6b       |

## Tabela decisão
| Cenário              | 1   | 2   | 3   | 4   |
|----------------------|-----|-----|-----|-----|
| Conhece dados        | Ø   | Não | Ø   | Ø   |
| Dados obrigatórios   | Sim | Ø   | Sim | Não |
| Dados inválidos      | Não | Ø   | Sim | Ø   |
| Botão Atualizar      | Sim | Não | Sim | Sim |
| Botão Buscar         | Não | Sim | Não | Não |
| AÇÃO                 |     |     |     |     |
| Pós condição         | Atualiza dados | Retorna a lista de todos os professores | O sistema informa que os dados são inválidos. | O sistema informa que os dados obrigatórios não foram preenchidos. |

# Caso de Uso E7 - Adicionar Entidade

## Tabela cenário
| Cenário | Fluxos           |
|---------|------------------|
| 1       | FP               |
| 2       | FP - FA.5a       |
| 3       | FP - FA.5b       |

## Tabela decisão
| Cenário           | 1   | 2   | 3   |
|-------------------|-----|-----|-----|
| Dados obrigatórios | Sim | Sim | Não |
| Dados inválidos    | Não | Sim | Ø   |
| Botão confirmar    | Sim | Sim | Sim |
| AÇÃO              |     |     |     |
| Pós condição      | Confirma o cadastro da entidade | Informa que os dados são inválidos | Informa que os dados obrigatórios não foram preenchidos |

# Caso de Uso E8 - Buscar Entidade

## Tabela cenário
| Cenário | Fluxos           |
|---------|------------------|
| 1       | FP               |
| 2       | FP - FA.4.a      |

## Tabela decisão
| CENÁRIO           | 1            | 2              |
|-------------------|--------------|----------------|
| Nome da entidade  | Nome válido  | Nome inválido  |
| Botão buscar      | Sim          | Sim            |
| AÇÃO              |              |                |
| Pós condição      | Mostra lista de entidades  | Notifica que nenhuma entidade foi encontrada  |

# Caso de Uso E9 - Atualizar Entidade

## Tabela cenário
| Cenário | Fluxos           |
|---------|------------------|
| 1       | FP               |
| 2       | FP - FA.3a       |
| 3       | FP - FA.6a       |
| 4       | FP - FA.6b       |

## Tabela decisão
| Cenário              | 1   | 2   | 3   | 4   |
|----------------------|-----|-----|-----|-----|
| Conhece os dados     | Ø   | Não | Ø   | Ø   |
| Dados obrigatórios   | Sim | Ø   | Sim | Não |
| Dados inválidos      | Não | Ø   | Sim | Ø   |
| Botão atualizar      | Sim | Não | Sim | Sim |
| Botão buscar         | Não | Sim | Não | Não |
| AÇÃO                 |     |     |     |     |
| Pós condição         | Confirma a atualização da entidade | Retorna a lista de todas as entidades | Informa que os dados não são válidos | Informa que os dados não foram fornecidos |