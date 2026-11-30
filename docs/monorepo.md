# Conceitos e Ferramentas para Monorepo (4BM - Semana 23)

## O que é? (Conceito)
*Monorepo* (Repositório Único) é uma estratégia onde guardamos o código de **vários projetos diferentes** dentro de um único repositório no Git, organizados em pastas separadas, em vez de criar um repositório para cada coisa.

**Impactos na equipe:**
* **Governança (Organização):** Fica muito mais fácil compartilhar regras, padrões e códigos entre projetos diferentes, pois está tudo no mesmo lugar.
* **Escalabilidade de Builds:** Como o repositório fica gigante, ferramentas especiais (como *Nx*, *Turborepo* ou *Bazel*) são usadas para construir (*build*) e testar apenas a pasta que foi modificada, economizando tempo e computador.

## Exemplo Prático
Uma empresa tem um site, um aplicativo de celular e um sistema de pagamentos. Em um Monorepo, tudo fica dentro de uma mesma pasta raiz:
* `/projetos/site-web`
* `/projetos/app-celular`
* `/projetos/sistema-pagamentos`

## Como aplicamos neste repositório
Aplicamos a ideia de organização centralizada ao reunir todos os 7 temas distintos do curso dentro de um único repositório, separados logicamente dentro da pasta `docs/` e referenciados no `README.md`.
