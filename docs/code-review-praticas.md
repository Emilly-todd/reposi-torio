# Boas Práticas de Code Review (4BM - Semana 22)

## O que é? (Conceito)
*Code Review* (Revisão de Código) é o hábito de pedir para outro colega ler e avaliar o seu código antes de ele ser aprovado definitivamente no projeto. 

Na hora de revisar um Pull Request (pedido de alteração), existem critérios diferentes para aprovar ou pedir mudanças:
* **Bloqueante (Request Changes):** Erros graves, falhas de segurança, código que quebra o sistema ou que foge totalmente do que foi pedido. O código **não pode** ser aprovado até corrigir isso.
* **Sugestão / Melhoria (Comment):** Dicas de como deixar o texto ou código mais bonito ou fácil de ler, mas que não impedem o funcionamento. Pode ser aprovado mesmo assim.

## Exemplo Prático
Antes de aceitar uma alteração no projeto, o revisor verifica:
1. O código faz o que deveria fazer?
2. Está fácil de entender para outras pessoas?
3. Existe algum erro de digitação ou bug óbvio?

## Como aplicamos neste repositório
Utilizamos a aba **Pull Requests** do GitHub para que um colega do grupo revisasse o arquivo de texto criado por outro integrante, deixando comentários de aprovação antes de clicar em *Merge pull request*.
