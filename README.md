# Pipeline CI/CD com Python e GitHub Actions

Projeto de laboratório da disciplina de Garantia de Software, demonstrando um
pipeline de Continuous Integration e Continuous Delivery com GitHub Actions.

Repositório: https://github.com/rafalves106/ci-cd-python

## Dupla

| Nome | RA |
|---|---|
| Rafael Martins Alves | 325210271 |
| Luís Phillipe Pedra Souza | 325142539 |

## Estrutura

```
ci-cd-python/
│
├── calculadora.py
├── test_calculadora.py
├── requirements.txt
└── .github/
    └── workflows/
        └── pipeline.yml
```

## Rodando localmente

```bash
pip install -r requirements.txt
pytest -v
```

## Pipeline

O workflow `.github/workflows/pipeline.yml` roda a cada push ou pull request
para a branch `main` e é dividido em dois jobs:

- **ci** — baixa o código, configura o Python, instala as dependências e
  executa os testes automatizados.
- **delivery** — só roda em push para `main` e apenas se o job `ci` for
  bem-sucedido (`needs: ci`); ele monta e publica o artefato de entrega.

## Evidências

**Execução com sucesso (push em `main`)** — os dois jobs, `Continuous
Integration` e `Continuous Delivery`, rodam e o artefato `calculadora-python`
é publicado:

![Pipeline com sucesso](docs/screenshots/pipeline-sucesso.png)

**Regressão proposital ("quebre o pipeline")** — foi aberto o
[PR #1](https://github.com/rafalves106/ci-cd-python/pull/1) a partir da
branch `regressao-quebra-pipeline`, alterando `somar()` para retornar `a - b`.
O job `Continuous Integration` falha em `test_somar` e, por causa de
`needs: ci`, o job `Continuous Delivery` sequer é executado (ícone de
"skipped"):

![Pipeline com falha proposital](docs/screenshots/pipeline-falha.png)

## Perguntas

**1. O que representa a etapa de CI neste projeto?**

A etapa de CI (`ci`) representa o quality gate do projeto: a cada push ou
pull request, o código é baixado, o ambiente Python é configurado, as
dependências são instaladas e os testes automatizados são executados. Ela
garante que nenhuma alteração seja considerada válida sem antes provar,
automaticamente, que não quebrou o comportamento esperado da aplicação.

**2. O que impede a execução do Continuous Delivery quando existe um defeito?**

A cláusula `needs: ci` no job `delivery`. Ela faz com que o job só seja
disparado se o job `ci` terminar com sucesso; se algum teste falhar, o `ci`
é marcado como falho e o `delivery` nem chega a ser executado, impedindo que
um artefato defeituoso seja gerado.

**3. Qual seria a próxima etapa necessária para transformar este pipeline em
Continuous Deployment?**

Seria preciso adicionar, após a geração do artefato, um job (ou passos) que
faça o deploy automático dele em um ambiente real (produção ou staging) sem
intervenção manual — por exemplo, publicando em um servidor, container
registry ou serviço de nuvem — em vez de apenas disponibilizar o artefato
para download.
