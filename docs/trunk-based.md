# Trunk-Based Development e Feature Flags (4BM - Semana 21)

## O que é? (Conceito)
* **Trunk-Based Development (Desenvolvimento Baseado no Tronco):** É um jeito de trabalhar onde todos os programadores enviam pequenas atualizações diariamente direto para a linha principal (`main` ou `trunk`), evitando criar muitas branches gigantes que demoram semanas para serem unidas.
* **Feature Flags (Bandeiras de Funcionalidade):** São como "interruptores" (liga/desliga) colocados no código. Eles permitem enviar um código novo e inacabado para o sistema principal sem que o usuário final consiga vê-lo até que esteja 100% pronto.

## Exemplo Prático
Uma equipe está criando um "Modo Escuro" para um aplicativo. Usando uma *Feature Flag* (`modo_escuro = false`), eles já enviam o código do botão para o app oficial todos os dias. Os usuários comuns não veem nada diferente, mas os testadores da empresa ativam a chave (`modo_escuro = true`) para testar antes do lançamento oficial.

## Como aplicamos neste repositório
Em nosso repositório, mantivemos as atualizações pequenas e frequentes na branch principal (`main`), integrando cada arquivo de documentação assim que ficava pronto, simulando a entrega contínua do Trunk-Based Development.
