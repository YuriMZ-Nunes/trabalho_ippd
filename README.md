# IPPD - Trabalho Final

Este repositório contém a implementação de tarefas relacionadas ao projeto de IPPD, focando em programação paralela com OpenMP e otimizações SIMD.

## Membros do Grupo e Responsabilidades

*   **Yuri de Melo Zorzoli Nunes**: Desenvolvimento e Implementação

## Pré-requisitos

Para compilar e executar os programas, você precisará dos seguintes:

*   Um compilador C++ compatível com C++17 e suporte a OpenMP (por exemplo, `g++`).
*   `make` para automatizar o processo de compilação.
*   `python3` e a biblioteca `matplotlib` para gerar os gráficos de resultados.

## Como Compilar

Todos os programas podem ser compilados usando o `Makefile` fornecido:

1.  **Compilar tudo (sequencial e OpenMP):**
    ```bash
    make all
    ```
2.  **Compilar apenas os programas sequenciais:**
    ```bash
    make seq
    ```
3.  **Compilar apenas os programas OpenMP:**
    ```bash
    make omp
    ```

Os binários compilados serão colocados na pasta `bin/`.

## Como Executar

### Execução de todos os testes e geração de dados:

Para rodar a bateria completa de testes e gerar o arquivo `results/dados.csv`, utilize:

```bash
make run
```
Este comando irá primeiro compilar todos os binários (se ainda não estiverem compilados) e depois executar o script `run.sh`, que gerencia a execução dos testes e a coleta de dados.

### Execução manual dos binários:

Você também pode executar os binários individualmente:

*   **Programa Sequencial (Tarefa C):**
    ```bash
    ./bin/task_c_seq <N>
    ```
    Onde `<N>` é o tamanho do problema.

*   **Programa OpenMP (Tarefa C - SIMD/Paralelismo):**
    ```bash
    ./bin/task_c_omp <N> <Threads>
    ```
    Onde `<N>` é o tamanho do problema e `<Threads>` é o número de threads OpenMP.

*   **Programa OpenMP (Tarefa D - Overhead):**
    ```bash
    ./bin/task_d_omp <N> <Threads>
    ```
    Onde `<N>` é o tamanho do problema e `<Threads>` é o número de threads OpenMP.

## Geração de Gráficos

Após executar a bateria de testes com `make run`, você pode gerar os gráficos de resultados utilizando:

```bash
make plot
```
Este comando executará o script `plot.py`, que lerá os dados de `results/dados.csv` e gerará as imagens dos gráficos na pasta `results/`.
