# Documento de Visão – Modelo de Classes  
**Sistema de Gestão de Indisciplinas**

## 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações disciplinares no ambiente institucional. A estrutura utiliza **herança (generalização)** para agrupar os diferentes papéis de usuários a partir da superclasse abstrata **Usuario**, promovendo reutilização de atributos comuns e melhor organização do sistema.

As **associações entre as classes** refletem o fluxo completo do processo disciplinar, desde o registro da infração até sua análise, notificação dos envolvidos, aplicação de penalidades e conclusão. O modelo busca garantir rastreabilidade, clareza de responsabilidades e aderência ao funcionamento real da instituição.

---

## 2. Diagrama de Classes
O diagrama de classes apresenta uma visão estrutural do sistema, evidenciando:

- A superclasse **Usuario** e suas especializações (**Aluno**, **Servidor** e **Responsável**);
A classe Infracao é a entidade central do sistema, conectando aluno, professor, curso, penalidade, notificações e assinatura eletrônica.
- As classes institucionais **DiretoriaEnsino** e **DiretoriaGeral**, responsáveis pelo acompanhamento e gestão das ocorrências;
- As associações que permitem registro, consulta, análise e geração de relatórios.
<img width="100%" alt="classes1 drawio (2)" src="https://github.com/user-attachments/assets/72ec80f8-ee17-4de1-a177-c4f38c91cfd5" />



---

## 3. Catálogo de Classes

Classe | Descrição | Atributos Principais
-- | -- | --
Usuario | Superclasse abstrata que representa qualquer pessoa no sistema. | nome, email, endereco, numeroCelular
Aluno | Subclasse de Usuario. Representa o estudante envolvido em infrações. | matricula, curso
Responsavel | Subclasse de Usuario. Representa o responsável legal pelo aluno. | parentesco
Servidor | Subclasse de Usuario. Representa funcionários da instituição. | cargo, matricula
Professor | Especialização de Servidor. | disciplina
Cargo | Representa o cargo institucional do servidor. | tipoCargo
Curso | Representa o curso ao qual o aluno está vinculado. | nome_curso, coordenador
Infracao | Representa a ocorrência disciplinar registrada no sistema. | idInfracao, aluno, professor, descricao, tipo, data, status
Penalidade | Representa a penalidade aplicada a uma infração. | idPenalidade, descricao, tipo, prazoDias, dataAplicacao, status
Assinatura | Representa o registro de confirmação eletrônica do responsável. | idAssinatura, dataHora, tipo, status
Notificacao | Representa as notificações enviadas aos responsáveis. | idNotificacao, mensagem, dataHora, status
DiretoriaEnsino | Responsável pela análise e validação das infrações. | listaInfracoes
DiretoriaGeral | Responsável pelo acompanhamento institucional. | —

## 4. Dicionário de Dados

### Classe: Usuario
Atributo | Tipo | Descrição | Regras
-- | -- | -- | --
nome | String(100) | Nome completo | Obrigatório
email | String(100) | Email para login | Obrigatório, Único
endereco | String(150) | Endereço residencial | Obrigatório
numeroCelular | String(20) | Contato telefônico | Obrigatório

### Classe: Aluno
Atributo | Tipo | Descrição | Regras
-- | -- | -- | --
matricula | String(50) | Matrícula do aluno | Chave Primária
curso | Curso | Curso vinculado | Obrigatório

### Classe: Responsavel

Atributo | Tipo | Descrição | Regras
-- | -- | -- | --
parentesco | String(50) | Grau de parentesco | Obrigatório

### Classe: Servidor

Atributo | Tipo | Descrição | Regras
-- | -- | -- | --
cargo | Cargo | Cargo institucional | Obrigatório
matricula | String(50) | Matrícula funcional | Obrigatório, Único

### Classe: Professor
Atributo | Tipo | Descrição | Regras
-- | -- | -- | --
cargo | Cargo | Cargo institucional | Obrigatório
matricula | String(50) | Matrícula funcional | Obrigatório, Único

### Classe: Curso

Atributo | Tipo | Descrição | Regras
-- | -- | -- | --
nome_curso | String(100) | Nome do curso | Obrigatório
coordenador | Seridor | Nome do coordenador | Obrigatório

### Classe: Infracao

Atributo | Tipo | Descrição | Regras
-- | -- | -- | --
idInfracao | String(50) | Identificador único | Chave Primária
aluno | Aluno | Aluno envolvido | Obrigatório
professor | Professor | Professor responsável | Obrigatório
descricao | String(255) | Descrição detalhada | Obrigatório
tipo | TipoInfracao  | Classificação da infração | Obrigatório
data | Date | Data de registro | Obrigatório
status | StatusInfracao  | Situação da infração | Obrigatório
penalidade | Penalidade | Penalidade associada | Opcional

### Classe: Penalidade

Atributo | Tipo | Descrição | Regras
-- | -- | -- | --
idPenalidade | String(50) | Identificador único | Chave Primária
descricao | String(255) | Descrição da penalidade | Obrigatório
tipo | TipoPenalidade  | Tipo da penalidade | Obrigatório
prazoDias | Integer | Prazo de cumprimento | Opcional
dataAplicacao | Date | Data da aplicação | Obrigatório
status | StatusPenalidade | Situação da penalidade | Obrigatório

### Classe: Assinatura

Atributo | Tipo | Descrição | Regras
-- | -- | -- | --
idAssinatura | String(50) | Identificador único | Chave Primária
dataHora | DateTime | Data e hora da assinatura | Obrigatório
tipo | TipoAssinatura | Tipo de assinatura | Obrigatório
status | StatusAssinatura | Situação da assinatura | Obrigatório

### Classe: Notificacao

Atributo | Tipo | Descrição | Regras
-- | -- | -- | --
idNotificacao | String(50) | Identificador único | Chave Primária
mensagem | String(255) | Conteúdo da notificação | Obrigatório
dataHora | DateTime | Data e hora do envio | Obrigatório
status | StatusNotificacao | Situação da notificação | Obrigatório

### Classe: Cargo

Atributo | Tipo | Descrição | Regras
-- | -- | -- | --
idCargo | String(50) | Identificador único | Chave Primária
tipoCargo | TipoCargo | Tipo do cargo | Obrigatório

# 5. Recursos do Produto(Funcionalidades)
- Registro digital de infrações pelos professores.
- Sugestão automática de penalidade conforme regras do sistema.
- Análise e validação pela coordenação.
- Aplicação de penalidade vinculada à infração.
- Geração automática de notificações.
- Envio de notificações aos responsáveis.
- Registro de assinatura eletrônica.
- Controle de status das infrações e penalidades.
- Consulta ao histórico do aluno.
- Relatórios institucionais completos.
# 6. Casos de uso
## 6.1 Diagrama de casos de uso

<img width="1087" height="1472" alt="atualizado drawio" src="https://github.com/user-attachments/assets/d8fcefce-26f4-46c7-91c3-168a25e49867" />


## 6.2 Fluxos de caso de Uso
No caso de professor: O professor acessa o sistema.
Seleciona o menu “Registrar Ocorrência”.
* O sistema solicita: aluno, tipo de ocorrência, descrição e data.
* O professor preenche as informações.
* O sistema valida os dados.
* O sistema salva a ocorrência.
* O sistema gera a advertência (se aplicável).
* A coordenação é notificada.

No caso de responsável:
* O sistema envia automaticamente uma notificação ao responsável.
* O responsável abre a notificação (app, web ou WhatsApp).
* Visualiza os detalhes da ocorrência.
* O sistema lista todas as ocorrências do aluno.
* O responsável abre a ocorrência desejada.
* Seleciona a opção “Assinar”.
* O sistema solicita confirmação.
* O responsável confirma.
* O sistema registra a assinatura e envia comprovante 

No caso de aluno: 
* O aluno faz login no sistema.
* O sistema verifica advertências acumuladas.
Se houver risco de penalidade, o sistema exibe alerta:
“Você possui X ocorrências. Procure melhorar seu comportamento.”

Coordenação: 
* A coordenação acessa a lista de ocorrências.
* Seleciona uma ocorrência para análise.
* O sistema exibe detalhes enviados pelo professor.

A coordenação pode:
* aprovar
* editar
* devolver ao professor para ajuste.
* O sistema registra a ação.
* O sistema verifica quantidade de ocorrências acumuladas.
* Quando atinge o limite configurado, o sistema sugere penalidade.
* A coordenação recebe a sugestão.
* A coordenação aprova ou ajusta.
* O sistema emite penalidade e notifica o responsável.

Diretoria de ensino:
* A diretoria acessa o sistema com perfil administrativo.
* Seleciona “Ocorrências da Instituição”.
* O sistema exibe todas as informações consolidadas.
# 7. Restrições 
## 7.1 Restrições de desenvolvimento
O sistema deverá ser uma aplicação web responsiva, acessível tanto em computadores quanto dispositivos móveis.
Deverá permitir integração com APIs externas, incluindo a possibilidade de integração futura com o SUAP.
O desenvolvimento deve respeitar limitações de tempo e recursos da equipe, utilizando tecnologias viáveis para manutenção contínua.
Além disso, o sistema deve garantir alta disponibilidade, evitando interrupções que comprometam o fluxo disciplinar da instituição. 
## 7.2 Restrições de segurança 
O sistema deve operar dentro de limites rigorosos de segurança, garantindo a proteção dos dados coletados, armazenados e transmitidos. Todas as informações sensíveis precisam ser criptografadas, e o acesso à plataforma será controlado por autenticação segura. Além disso, o projeto deve atender a normas e boas práticas de segurança digital, evitando vulnerabilidades, garantindo integridade das medições e prevenindo acessos não autorizados em qualquer etapa do processo.
## 7.3 Restrições de metodologia (processos e ferramentas) 
O desenvolvimento deve seguir processos padronizados e ferramentas previamente definidas, limitando a equipe ao uso de metodologias ágeis e tecnologias compatíveis com a infraestrutura disponível. As etapas de modelagem, testes e documentação precisam obedecer a um fluxo consistente, evitando improvisações que possam comprometer a qualidade. Além disso, somente ferramentas aprovadas e acessíveis ao time poderão ser utilizadas, garantindo alinhamento, continuidade e rastreabilidade no projeto.