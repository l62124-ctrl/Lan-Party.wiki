
<img width="1120" height="731" alt="Order Processing Class Diagram Example-4" src="https://github.com/user-attachments/assets/8737f019-d530-48b5-bc80-fb13108396e9" />
# Diagrama de Classes

Esta página apresenta a modelação da estrutura estática do sistema da LAN Party 2026, com a definição das classes, atributos, operações e as respetivas relações.

---

## 1. Identificação das Classes

* **Utilizador:** Classe base que representa qualquer utilizador registado na plataforma.
* **Aluno / Funcionário:** Utilizador da universidade que entra via SSO e não paga inscrição.
* **Participante Externo:** Utilizador externo que cria conta e realiza o pagamento da inscrição.
* **Inscrição:** Registo da participação do utilizador no evento.
* **Pagamento:** Registo financeiro da transação da inscrição (MB WAY / Multibanco).
* **Bilhete:** Bilhete digital com o código QR Code gerado após confirmação.
* **Equipa:** Conjunto de participantes associados para competir nos torneios.
* **Torneio:** Modalidade de competição gerida pela organização.
* **Jogo:** Partida individual realizada no âmbito de um torneio.
* **PainelControlo:** Módulo de gestão e consulta de estatísticas do evento.

---

## 2. Atributos e Operações das Classes

### Classe: Utilizador (Classe Base)
* **Atributos:**
  * `- idUtilizador: int`
  * `- nome: String`
  * `- email: String`
* **Operações:**
  * `+ autenticar(): boolean`
  * `+ consultarPerfil(): void`

### Classe: Aluno / Funcionário (Herda de Utilizador)
* **Atributos:**
  * `- numeroMecanografico: String`
  * `- cursoDepartamento: String`
* **Operações:**
  * `+ validarSSO(): boolean`

### Classe: Participante Externo (Herda de Utilizador)
* **Atributos:**
  * `- palavraPasse: String`
  * `- telefone: String`
* **Operações:**
  * `+ criarConta(): void`

### Classe: Inscrição
* **Atributos:**
  * `- idInscricao: int`
  * `- dataInscricao: Date`
  * `- estadoInscricao: String`
  * `- valorPago: double`
* **Operações:**
  * `+ confirmarInscricao(): void`
  * `+ cancelarInscricao(): void`

### Classe: Pagamento
* **Atributos:**
  * `- idPagamento: int`
  * `- metodo: String`
  * `- referencia: String`
  * `- estado: String`
* **Operações:**
  * `+ processarPagamento(): boolean`
  * `+ emitirComprovativo(): void`

### Classe: Bilhete
* **Atributos:**
  * `- idBilhete: int`
  * `- codigoQRCode: String`
  * `- foiUtilizado: boolean`
* **Operações:**
  * `+ gerarQRCode(): String`
  * `+ marcarComoUtilizado(): void`

### Classe: Equipa
* **Atributos:**
  * `- idEquipa: int`
  * `- nomeEquipa: String`
  * `- capitaoId: int`
* **Operações:**
  * `+ adicionarMembro(): void`
  * `+ removerMembro(): void`

### Classe: Torneio
* **Atributos:**
  * `- idTorneio: int`
  * `- nomeJogo: String`
  * `- limiteEquipas: int`
* **Operações:**
  * `+ gerarChaveTorneio(): void`
  * `+ atualizarClassificacao(): void`

### Classe: Jogo
* **Atributos:**
  * `- idJogo: int`
  * `- resultadoEquipa1: int`
  * `- resultadoEquipa2: int`
  * `- estadoJogo: String`
* **Operações:**
  * `+ registarResultado(): void`

---

## 3. Relações e Associações

* **Herança (Generalização):** `Aluno / Funcionário` e `Participante Externo` herdam da classe `Utilizador`.
* **Associação:** O `Utilizador` faz 1 pedido de `Inscrição`.
* **Associação Opcional (0..1 a 1):** A `Inscrição` de um participante externo exige 1 `Pagamento` (para alunos via SSO o pagamento é 0).
* **Composição:** Cada `Inscrição` confirmada gera 1 `Bilhete`.
* **Associação de Grupo:** Vários `Utilizadores` associam-se para formar uma `Equipa`.
* **Composição / Agregação:** O `Torneio` é composto por vários `Jogos`, e as `Equipas` competem nesses jogos.
* **Interação de Gestão:** O `Staff` valida o `Bilhete` e regista os resultados dos `Jogos`. O `Administrador NEEI` consulta o `PainelControlo`.

---

## 4. Diagrama de Classes


