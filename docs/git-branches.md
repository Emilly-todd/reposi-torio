# Git Branches (4BM - Semana 21)

## O que é? (Conceito)
Uma *branch* (ramificação) funciona como uma "linha do tempo paralela" dentro do projeto. 
Ela permite que você crie uma cópia segura do código para testar ideias ou fazer alterações sem estragar o código principal (`main`) que já está funcionando.

**Limitações do fluxo básico:** Quando uma equipe cresce e várias pessoas criam branches sem regras claras, surgem problemas: branches ficam abertas por muito tempo, ficam desatualizadas em relação ao projeto principal e geram muitos 
**conflitos de código** na hora de juntar tudo de volta (*merge*).

## Exemplo Prático
Imagine que o site da escola está no ar na branch `main`. O João cria uma branch chamada `alterar-cores` para mudar o visual, enquanto a Maria cria a branch `novo-menu`. 
Os dois trabalham ao mesmo tempo sem que o trabalho incompleto de um atrapalhe o do outro.

## Como aplicamos neste repositório
Neste trabalho, cada integrante do grupo criou uma branch separada (ex: `feature/texto-joao`) para escrever a sua parte da documentação antes de juntar tudo na branch principal (`main`).
