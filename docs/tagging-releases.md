# Tagging, Releases e Versionamento Semântico (3BM - Semana 18)

## O que é? (Conceito)
* **Tagging (Etiquetas):** É como colocar um "marca-páginas" permanente em um momento específico da história do repositório (geralmente quando uma versão fica pronta).
* **Versionamento Semântico (SemVer):** É o padrão de numeração `MAJOR.MINOR.PATCH` (ex: `v1.2.3`):
  * **MAJOR (1):** Mudanças gigantes que podem quebrar compatibilidade antiga.
  * **MINOR (2):** Novidades adicionadas sem estragar o que já existia.
  * **PATCH (3):** Apenas correções de pequenos erros (bugs).
* **Sincronização de Tags:** Enviar as tags locais para o GitHub (`git push --tags`) garante que toda a equipe e os servidores de publicação (*deploy*) saibam exatamente qual versão está oficializada, evitando publicar código inacabado por engano.

## Exemplo Prático
Quando terminamos a primeira versão completa do projeto, criamos a tag `v1.0.0`. Se depois corrigirmos um erro de português no texto, criamos a tag `v1.0.1`.

## Como aplicamos neste repositório
Na aba **Releases** do GitHub, criamos uma *Release* oficial marcada com a tag `v1.0.0` após todos os integrantes concluírem seus arquivos, registrando a entrega oficial do trabalho do grupo.
