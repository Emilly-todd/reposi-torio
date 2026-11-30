# Git Flow (3BM - Semana 16)

## O que é? (Conceito)
O *Git Flow* é um modelo organizado de criação de branches feito para projetos maiores que têm lançamentos programados. Ele evita que o código em desenvolvimento se misture com o código que os clientes já estão usando, prevenindo conflitos graves.

Ele divide o projeto em branches com papéis fixos:
* `main`: Apenas código perfeito, pronto para o usuário final.
* `develop`: Onde todas as novidades são juntadas e testadas primeiro.
* `feature/*`: Criada a partir da `develop` para fazer uma nova funcionalidade.
* `release/*`: Preparação final antes de mandar da `develop` para a `main`.
* `hotfix/*`: Criada direto da `main` para consertar um erro urgente que aconteceu ao vivo.

## Exemplo Prático
Se um jogo online tem um erro crítico que derruba os jogadores, a equipe cria uma `hotfix/corrige-queda` direto da `main`, arruma o erro rápido e devolve para a `main` e para a `develop`, sem precisar esperar as novas fases do jogo que ainda estão sendo criadas na `develop`.

## Como aplicamos neste repositório
Para simular esse fluxo organizado, utilizamos branches separadas para desenvolver cada parte do trabalho antes de realizar o *merge* final na branch principal (`main`).
