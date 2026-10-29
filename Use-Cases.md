## Use Cases

Esta página apresenta os Atores, os Casos de Uso, as relações entre eles e as descrições dos fluxos do sistema para a LAN Party.


## 1. Atores do Sistema

* **Aluno / Funcionário:** Utilizador da faculdade que entra com a conta da universidade (SSO) e não paga inscrição.
* **Participante Externo:** Utilizador sem ligação à universidade que cria conta e paga a inscrição.
* **Jogador / Capitão:** Participante que gere a sua conta, cria ou junta-se a equipas e joga nos torneios.
* **Staff:** Elemento da organização (NEEI) que lê os QR Codes na entrada e insere os resultados dos jogos.
* **Administrador (NEEI):** Responsável da organização que consulta o painel de controlo com as métricas globais do evento.
* **Sistema de SSO / Pagamentos:** Sistemas externos que validam as credenciais da universidade e processam pagamentos.



## 2. Lista de Casos de Uso

* **UC-01:** Autenticar via SSO Institucional
* **UC-02:** Criar Conta Externa
* **UC-03:** Inscrever no Evento
* **UC-04:** Processar Pagamento
* **UC-05:** Validar Entrada com QR Code
* **UC-06:** Criar e Gerir Equipas
* **UC-07:** Inserir Resultados do Torneio
* **UC-08:** Consultar Painel de Controlo



## 3. Ações Comuns (Relações Include e Extend)

* **Autenticação (`<<include>>`):** Para conseguir fazer a inscrição (UC-03), gerir equipas (UC-06) ou ver o painel (UC-08), o sistema exige que o utilizador esteja autenticado primeiro.
* **Processar Pagamento (`<<extend>>`):** O caso de uso **Processar Pagamento (UC-04)** só é chamado na inscrição (UC-03) quando o participante é externo (não é aluno SSO).
* **Gerar QR Code (`<<include>>`):** Assim que a inscrição fica confirmada (por SSO ou por pagamento), o sistema gera obrigatoriamente o bilhete com QR Code.



## 4. Descrição Detalhada dos Casos de Uso

### UC-01: Autenticar via SSO Institucional
* **Ator:** Aluno / Funcionário
* **Fluxo Normal:**
  1. O utilizador clica em "Entrar com conta da Universidade".
  2. O sistema redireciona para a página de login da universidade.
  3. O utilizador coloca os dados institucionais e confirma.
  4. O sistema valida as credenciais e entra na conta com bilhete gratuito (0€).
* **Fluxo Alternativo (Dados errados):**
  * 3a. A universidade rejeita os dados de login.
  * 3b. O sistema mostra uma mensagem de erro e pede para tentar de novo.



### UC-03: Inscrever no Evento
* **Ator:** Aluno / Funcionário ou Participante Externo
* **Fluxo Normal:**
  1. O utilizador clica no botão "Inscrição no Evento".
  2. O sistema confirma que ainda existem vagas disponíveis (< 5000).
  3. Se for aluno SSO, o sistema confirma a vaga a 0€ e gera o bilhete com QR Code.
* **Fluxo Alternativo A (Participante Externo):**
  * 3a. O sistema deteta que é um utilizador externo e chama o **UC-04 (Processar Pagamento)**.
  * 3b. Após o pagamento ser confirmado, o sistema gera o bilhete com QR Code.
* **Fluxo Alternativo B (Vagas Esgotadas):**
  * 2a. O sistema verifica que já se atingiu o limite de 5000 inscritos.
  * 2b. O sistema bloqueia as inscrições e avisa que o evento está esgotado.



### UC-05: Validar Entrada com QR Code
* **Ator:** Staff
* **Fluxo Normal:**
  1. O elemento do staff abre o leitor na câmara do telemóvel.
  2. Lê o QR Code do bilhete do participante.
  3. O sistema valida que o bilhete é verdadeiro e que ainda não foi usado.
  4. O sistema altera o estado para "Utilizado" e mostra sinal verde no ecrã.
* **Fluxo Alternativo (Bilhete já usado ou inválido):**
  * 3a. O sistema vê que o bilhete já deu entrada antes ou não existe na base de dados.
  * 3b. O sistema mostra sinal vermelho de alerta e nega a entrada.



### UC-07: Inserir Resultados do Torneio
* **Ator:** Staff
* **Fluxo Normal:**
  1. O staff escolhe o jogo terminado na lista do torneio.
  2. Preenche o resultado/pontuação e envia.
  3. O sistema atualiza a árvore do torneio e passa o vencedor para a fase seguinte.
  4. O sistema atualiza a tabela de resultados pública em tempo real.
* **Fluxo Alternativo (Resultado Inválido):**
  * 2a. O staff tenta submeter um resultado incompleto ou sem vencedor numa fase de eliminação.
  * 2b. O sistema avisa que o resultado é inválido e não guarda as alterações até estar correto.



## 5. Diagrama de Casos de Uso

(O diagrama desenhado no Visual Paradigm  aqui)

<img width="826" height="637" alt="Captura de ecrã 2026-10-29, às 12 54 04" src="https://github.com/user-attachments/assets/7ffb4056-4dff-49a9-924c-cdeb9de3379f" />
