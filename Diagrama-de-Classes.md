# Diagrama de Classes

Esta página documenta a estrutura estática do sistema da LAN Party 2026, incluindo as classes, atributos, operações e os relacionamentos entre entidades.



## 1. Identificação e Definição das Classes

* **Utilizador (Classe Base/Abstrata):** Representa qualquer conta registada na plataforma.
* **AlunoFuncionario:** Utilizador autenticado via SSO da universidade com isenção de pagamento.
* **ParticipanteExterno:** Utilizador externo que cria conta com e-mail/palavra-passe e paga taxa de inscrição.
* **Inscricao:** Registo da participação de um utilizador no evento.
* **Pagamento:** Registo financeiro associado às inscrições pagas (MB WAY / Multibanco).
* **Bilhete:** Comprovativo digital de entrada contendo o QR Code assinado.
* **Equipa:** Grupo de participantes registados para competir num determinado torneio.
* **Torneio:** Competição modalidade e-sports com regras, formato de chave e partidas.
* **Jogo:** Partida individual entre duas equipas num torneio.
* **Staff:** Membro da organização responsável por validar bilhetes e registar pontuações.
* **PainelControlo:** Entidade de gestão global acessível pelos Administradores (NEEI).



## 2. Atributos e Operações das Classes

### Class: Utilizador
* **Atributos:**
  * `- idUtilizador: int`
  * `- nome: String`
  * `- email: String`
* **Operações:**
  * `+ autenticar(): boolean`
  * `+ consultarPerfil(): void`

### Class: AlunoFuncionario (herda de Utilizador)
* **Atributos:**
  * `- numeroMecanografico: String`
  * `- cursoDepartamento: String`
* **Operações:**
  * `+ validarSSO(): boolean`

### Class: ParticipanteExterno (herda de Utilizador)
* **Atributos:**
  * `- palavraPasse: String`
  * `- telefone: String`
* **Operações:**
  * `+ criarConta(): void`

### Class: Inscricao
* **Atributos:**
  * `- idInscricao: int`
  * `- dataInscricao: Date`
  * `- estadoInscricao: String`
  * `- valorPago: double`
* **Operações:**
  * `+ confirmarInscricao(): void`
  * `+ cancelarInscricao(): void`

### Class: Pagamento
* **Atributos:**
  * `- idPagamento: int`
  * `- metodo: String` (MBWAY / Multibanco)
  * `- referencia: String`
  * `- estado: String`
* **Operações:**
  * `+ processarPagamento(): boolean`
  * `+ emitirComprovativo(): void`

### Class: Bilhete
* **Atributos:**
  * `- idBilhete: int`
  * `- codigoQRCode: String`
  * `- foiUtilizado: boolean`
* **Operações:**
  * `+ gerarQRCode(): String`
  * `+ marcarComoUtilizado(): void`

### Class: Equipa
* **Atributos:**
  * `- idEquipa: int`
  * `- nomeEquipa: String`
  * `- capitaoId: int`
* **Operações:**
  * `+ adicionarMembro(utilizador: Utilizador): void`
  * `+ removerMembro(utilizador: Utilizador): void`

### Class: Torneio
* **Atributos:**
  * `- idTorneio: int`
  * `- nomeJogo: String`
  * `- formato: String`
  * `- limiteEquipas: int`
* **Operações:**
  * `+ gerarChaveTorneio(): void`
  * `+ atualizarClassificacao(): void`

### Class: Jogo
* **Atributos:**
  * `- idJogo: int`
  * `- resultadoEquipa1: int`
  * `- resultadoEquipa2: int`
  * `- estadoJogo: String`
* **Operações:**
  * `+ registarResultado(p1: int, p2: int): void`



## 3. Relações e Associações

* **Herança (Generalização):** `AlunoFuncionario` e `ParticipanteExterno` herdam de `Utilizador`.
* **Associação (1 a 1..*):** Um `Utilizador` realiza 1 `Inscricao`.
* **Associação Opcional (1 a 0..1):** Uma `Inscricao` pode ter 1 `Pagamento` (se for externo).
* **Composição (1 a 1):** Uma `Inscricao` gera exatamente 1 `Bilhete`.
* **Agregação (1 a 1..*):** Vários `Utilizadores` compõem uma `Equipa`.
* **Associação (1..* a 1..*):** Várias `Equipas` participam em 1 ou mais `Torneios`.
* **Composição (1 a 1..*):** Um `Torneio` é composto por múltiplos `Jogos`.

---

## 4. Diagrama de Classes

*(Imagem do Visual Paradigm)*

