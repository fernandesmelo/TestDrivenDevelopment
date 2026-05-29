# Projeto TDD em Python

Este projeto demonstra o desenvolvimento orientado a testes (TDD) usando Python e `pytest` para implementar uma classe simples de aluno.

## Sobre o projeto

O sistema contém:

- `aluno.py`: classe `Aluno` com métodos para adicionar notas, calcular média e verificar aprovação.
- `test_aluno.py`: testes unitários que validam as regras de negócio com `pytest`.
- `evidencia.txt`: explicação do ciclo RED → GREEN → REFACTOR e como executar os testes.

## Funcionalidades

- Adicionar notas entre 0 e 10.
- Calcular média das notas.
- Identificar aprovação com base em um limite de média (padrão 6.0).

## Como baixar e usar

1. Clone o repositório ou baixe a pasta:

```bash
git clone <URL-do-repositório>
```

2. Entre na pasta do projeto:

```bash
cd "Test-Driven Development"
```

3. Crie um ambiente virtual Python (opcional, mas recomendado):

```bash
python -m venv venv
source venv/bin/activate   # Linux/macOS
venv\\Scripts\\activate  # Windows
```

4. Instale o `pytest`:

```bash
pip install pytest
```

5. Execute os testes:

```bash
pytest -q
```

## Resultado esperado

Todos os testes devem passar, exibindo algo como:

```text
7 passed
```

## Observações

Este projeto foi desenvolvido seguindo o ciclo TDD:

- RED: escrever um teste que falhe.
- GREEN: implementar o mínimo necessário para passar no teste.
- REFACTOR: melhorar o código sem quebrar os testes.


![alt text](image.png)
