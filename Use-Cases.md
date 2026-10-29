# Casos de Uso (Casos de Uso)

 Esta página documenta os atores, os Casos de Uso identificados, as relações de inclusão/extensão e a descrição detalhada dos fluxos do sistema da LAN Party.

 ## 1. Atores do Sistema 
* **Aluno / Funcionário / Funcionário-,
 * **Participante Externo:** Usuário sem vínculo à universidade que se registra manualmente e paga a taxa de inscrição.
 * **Jogador / Capitão:** Participante (interno ou externo) que gere o seu perfil, cria ou junta-se a equipes e joga nos torneios. 
* **Equipe / Organizador:** Elemento da organização (NEEI) responsável por gerenciar torneios, validar entradas no recinto e inserir pontuações. 
* **Administrador (NEEI):** Gestor do evento com acesso ao painel de controle global de inscrições e receitas. 
* **Sistema de Pagamentos / SSO:** Sistemas externos que se comunicam com a plataforma. 

 ## 2. Lista de Casos de Uso Identificados 
* **UC01:** Efetuar Autenticação Institucional (SSO) 
* **UC02:** Criar Conta Externa 
* **UC03:** Inscrever no Evento
 * **UC04:** Processar Pagamento
 * **UC05:** Validar Entrada no Evento (Código QR) 
* **UC06:** Gerir Equipas e Torneios
 * **UC07:** Inserir e Atualizar Resultados dos Jogos 
* **UC08:** Consultar Painel de Controle da Organização

 ## 3. Ações Comuns (Relações Incluem e Estendem)
 * **Ação Comum de Autenticação (`<<include>>`):** Os casos de uso de inscrição no evento, gestão de equipamentos e consulta do painel exigem que o usuário esteja autenticado no sistema. 
* **Ação Comum de Pagamento (`<<extender>>`):** O caso de uso **Processar Pagamento (UC04)** estende o **Inscrever no Evento (UC03)**, sendo executado apenas quando a inscrição é feita por um Participante Externo.
 * **Ação Comum de Geração de Bilhete (`<<include>>`):** A criação do bilhete com QR Code é obrigatoriamente executada após a confirmação da inscrição (seja por isenção SSO ou confirmação de pagamento).

 ## 4. Descrição Detalhada dos Casos de Uso
 ### UC01: Efetuar Autenticação Institucional (SSO) 
* **Diretor:** Aluno / Funcionário.
 * **Pré-condição:** O usuário tem uma conta ativa na universidade.
 * **Fluxo Normal:** 
1. O usuário escolhe a opção "Entrar com conta da Universidade". 
2. O sistema redireciona o usuário para a página oficial de autenticação da universidade. 
3. O usuário insere as suas credenciais institucionais.
 4. O sistema da universidade confirma a identidade e devolve a resposta positiva.
 5. O sistema inicia a sessão do usuário e aplica automaticamente o estatuto de isenção de pagamento. 
* **Fluxo Alternativo (Credenciais Inválidas):
* 4a. O sistema da universidade recusa as credenciais. 
* 4b. É apresentada uma mensagem de erro e o usuário é convidado a tentar novamente ou recuperar a senha no portal da faculdade.

  ### UC03: Inscrever no Evento 
* **Ator Principal:** Aluno / Funcionário ou Participante Externo. 
* **Pré-condição:** O usuário está autenticado no site e existem vagas disponíveis (< 5000). 
* **Fluxo Normal:** 
1. O usuário acede a página de inscrição e clique em "Garantir Vaga".
 2. O sistema verifica que o número total de inscrições é inferior a 5000. 
3. Se o usuário para Aluno/Funcionário (SSO), o sistema confirma a inscrição imediatamente com custo 0€. 
4. O sistema gera o bilhete digital com QR Code e envia por e-mail/perfil.
* **Fluxo Alternativo A (Participante Externo - Requer Pagamento):
* 3a. O sistema identifica que é um participante externo e ativo o caso de uso
**UC04 (Processar Pagamento)**. 
* 3b. Após a confirmação do pagamento, o sistema gera o bilhete com QR Code. 
* **Fluxo Alternativo B (Lotação Esgotada):
* 2a. O sistema deteta que já foram atingidas como 5000 vagas. 
* 2b. O sistema bloqueia a inscrição e apresenta a mensagem "Inscrições Esgotadas". 
### UC05: Validar Entrada no Evento (Código QR) 
* **Diretor:** Equipe / Organizador.
 * **Pré-condição:** O participante apresenta o QR Code do bilhete no celular na entrada do recinto.
 * **Fluxo Normal:** 
1. O elemento da equipe abre a ferramenta de validação na câmera do seu celular.
 2. A equipe faz o *escaneie* o QR Code do participante. 
3. O sistema verifica a assinatura do código na base de dados e confirma que o bilhete é válido e "Não Utilizado". 
4. O sistema marca o bilhete como "Utilizado" e mostra um sinal verde de acesso autorizado na tela da equipe. 
* **Fluxo Alternativo (Bilhete Já Utilizado ou Inválido):
* 3a. O sistema deteta que o bilhete já foi lido anteriormente ou não existe na base de dados. 
* 3b. O sistema emite um alerta sonoro/visual vermelho de "Acesso Recusado" e impede a entrada.

  ### UC07: Inserir e Atualizar Resultados dos Jogos
 * **Diretor:** Equipe / Organizador. 
* **Pré-condição:** A equipe está autenticada e o jogo do torneio foi concluído.
* **Fluxo Normal:
** 1. A equipe seleciona a partida correspondente no painel do torneio. 
2. A equipe insere o resultado final (ex: pontuação de cada equipe) e clique em "Submeter Resulto".
 3. O sistema valida os dados e avança automaticamente o vencedor para a fase seguinte da árvore do torneio. 
4. O sistema atualiza a tabela de resultados públicos em tempo real para os espectadores. 
* **Fluxo Alternativo (Dados Incompletos ou Empate Não Permitido):
* 2a. A equipe submete um resultado inválido (ex: empate no jogo a feijões/eliminação direta). 
* 2b. O sistema alerta para a necessidade de desempatar e não grave o resultado até ser corrigido.
  ## 5. Diagrama de Casos de Uso 
*(Imagem do diagrama exportado do Paradigma Visual)
* 
<img width="826" height="637" alt="Captura de ecrã 2026-10-29, às 12 54 04" src="https://github.com/user-attachments/assets/7ffb4056-4dff-49a9-924c-cdeb9de3379f" />
