# Teste de Caso de Uso - AlunoBO

## Cenário de Teste 1: Criar Aluno Válido

- **Descrição**: Testar a criação de um aluno válido utilizando a classe `AlunoBO`.
- **Método de teste**: `createAlunoTest()`

**Condições Iniciais**:
- Nenhum aluno existe no sistema.

**Entradas**:
- Aluno válido com informações corretas.

**Passos**:
1. Executar o método `createAluno` da classe `AlunoBO`, passando o aluno válido como parâmetro.

**Resultados Esperados**:
- O aluno é criado corretamente no sistema.

---

## Cenário de Teste 2: Atualizar Aluno

- **Descrição**: Testar a atualização dos dados de um aluno utilizando a classe `AlunoBO`.
- **Método de teste**: `updateAlunoTest()`

**Condições Iniciais**:
- Um aluno válido existe no sistema.

**Entradas**:
- Aluno válido com informações atualizadas.

**Passos**:
1. Executar o método `updateAluno` da classe `AlunoBO`, passando o aluno com informações atualizadas como parâmetro.

**Resultados Esperados**:
- Os dados do aluno são atualizados corretamente no sistema.

---

## Cenário de Teste 3: Criar Aluno Inválido

- **Descrição**: Testar a criação de um aluno inválido utilizando a classe `AlunoBO`.
- **Método de teste**: `createAlunoExceptionTest()`

**Condições Iniciais**:
- Nenhum aluno existe no sistema.

**Entradas**:
- Aluno inválido com filiado nulo.

**Passos**:
1. Executar o método `createAluno` da classe `AlunoBO`, passando o aluno inválido como parâmetro.

**Resultados Esperados**:
- Uma exceção é lançada, indicando que ocorreu um erro desconhecido ao salvar o aluno.

---

## Cenário de Teste 4: Atualizar Aluno com Dados Inválidos

- **Descrição**: Testar a atualização de um aluno com dados inválidos utilizando a classe `AlunoBO`.
- **Método de teste**: `updateAlunoExceptionTest()`

**Condições Iniciais**:
- Nenhum aluno existe no sistema.

**Entradas**:
- Aluno nulo.

**Passos**:
1. Executar o método `updateAluno` da classe `AlunoBO`, passando o aluno nulo como parâmetro.

**Resultados Esperados**:
- Uma exceção é lançada, indicando que ocorreu um erro ao salvar os dados do aluno.

