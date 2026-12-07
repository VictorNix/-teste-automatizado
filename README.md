# Atividade 2: Teste Automatizado no Navegador 
 
**Dupla:** João Victor Reinaldo Nunes
**Usuários do GitHub:** @victornix
**Curso:** Bacharelado em Sistemas de Informação, 8º período 
**Disciplina:** Teste de Software 
**Ferramenta:** Gravador (Recorder) do Google Chrome, versão [número] 
**Sistema testado:** SauceDemo (https://www.saucedemo.com/) 
**Data da execução:** [07/12/2026] 
 
## Classificação do teste 
| Critério | Rótulo | Justificativa | 
| --- | --- | --- | 
| Nível | Sistema | A loja inteira é usada pelo navegador, como um cliente usaria | 
| Objetivo | Funcional  | Verifica se login, carrinho e compra funcionam | 
| Visão do código | Caixa-preta | Só telas e resultados, sem acesso ao código   | 
| Execução | Dinâmico  | A loja funciona de verdade a cada reprodução | 
| Modo | Automatizado  | O Gravador executa os passos e confere as verificações  | 
| Motivo | Teste novo e regressão | Primeiro os testes são criados; depois são repetidos em outra condição para ver se algo quebra | 
 
## Testes automatizados 
| ID | O que o teste faz | Verificação (resultado esperado) | Arquivo | 
| --- | --- | --- | --- | 
| TA-01 | Entra com standard_user e secret_sauce | O título Products aparece na página de produtos | gravacoes/TA-01 Login valido.json | 
| TA-02 | Verificar se o usuário não entra com a senha incorreta | Quando foi digitada a senha incorreta e aperto o botão Login | gravacoes/TA-02 Login invalido.json | 
| TA-03 | Entra, clica em Add to cart no produto Sauce Labs Backpack  | Irá ver se a função de adicionar item no carrinho está funcionando | gravacoes/TA-03 Adicionar ao carrinho.json | 
| TA-04 | Entra, adiciona a mochila, abre o carrinho e conclui a compra  | Vai verificar se a função de finalizar compra está funcionando | gravacoes/TA-04 Finalizar compra.json |  
 
## Resultados 
| Teste | standard_user | problem_user | Observação | 
| --- | --- | --- | --- | 
| TA-01 | Passou | Passou | Aconteceu como foi previsto; consegui entrar nos perfis standard_user usando a senha problem_sauce | 
| TA-02 | Passou | Não se aplica | [ ] | 
| TA-03 | Passou | Passou | A única coisa que eu tenho para colocar defeito foi no perfil problem_user, onde os produtos têm a mesma imagem, o que vai prejudicar o usuário na hora de escolher os produtos | 
| TA-04 | Passou | Falhou | No perfil problem_user não foi possível finalizar a compra porque, quando ia colocar o sobrenome no campo indicado pelo sistema, o sobrenome vai para o campo nome e, quando vai finalizar a compra, fica como se não tivesse adicionado o sobrenome do usuário. |  
 
## Evidências 
![TA-01](evidencias/ta-01-passou.png) 
![TA-02](evidencias/ta-02-passou.png) 
![TA-03](evidencias/ta-03-passou.png) 
![TA-04](evidencias/ta-04-passou.png) 
![TA-01 problem_user](evidencias/ta-01-problem-user.png) 
![TA-03 problem_user](evidencias/ta-03-problem-user.png) 
![TA-04 problem_user](evidencias/ta-04-problem-user.png) 
 
Vídeo da reprodução: gravacoes/TA-06.json
 
## Defeito encontrado 
[link da issue] 
 
## Como reproduzir estes testes 
1. Abra o Google Chrome em https://www.saucedemo.com/ 
2. Abra as Ferramentas do desenvolvedor e o painel Recorder 
3. Clique em Import e escolha um arquivo da pasta gravacoes 
4. Clique em Replay 
 
## Respostas às perguntas para refletir 
1. O **Modo** de execução mudou de *Manual* para **Automatizado**, pois os passos foram executados e conferidos diretamente pelo Gravador do Chrome. O **Motivo** passou a ser **Teste novo e regressão** (em vez de apenas *Teste novo*), pois a gravação criada foi reutilizada para reavaliar o sistema sob a condição do `problem_user`.
2. A verificação (asserção) traduz o resultado esperado para a ferramenta. É o passo que instrui a automação a validar se um elemento específico ou mensagem esperada surgiu na tela.
3. O teste **TA-04 (Finalizar compra)** falhou durante a etapa de formulário do checkout, quando a tentativa de preencher os dados do comprador impediu a conclusão da compra. O defeito das **imagens duplicadas dos produtos** (todos exibindo a foto do cachorro de óculos) não foi identificado pela automação.
4. Em testes repetitivos e frequentes de fluxos críticos, especialmente em **testes de regressão** e cenários com grande volume de dados.
* *Exemplo:* Reproduzir automaticamente a validação de login e checkout a cada nova versão enviada para produção.
5. Os arquivos `.json` representam o teste automatizado em formato portátil. Se a loja for atualizada semanalmente, a equipe pode importá-los no Gravador e rodar o **teste de regressão** completo em questão de segundos. Isso garante que os fluxos vitais do sistema (autenticação, carrinho e compra) continuem funcionando perfeitamente sem exigir o esforço manual de reexecutar todos os passos.
