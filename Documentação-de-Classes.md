# 1. Visão Geral

O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações disciplinares no ambiente institucional. A estrutura utiliza herança (Generalização) para agrupar os diferentes papéis de usuários a partir da superclasse abstrata Usuario e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua análise, notificação dos envolvidos, aplicação de penalidades e conclusão.

O modelo busca garantir rastreabilidade, clareza de responsabilidades e aderência ao funcionamento real da instituição.
# 2. Diagrama de Classes</h1>
O diagrama abaaixo oferece uma representação visual do modelo.
<img width="100%" alt="classes1 drawio (2)" src="https://github.com/user-attachments/assets/95310c40-ab25-4d75-8f33-71b852f23388" />


# 3. Catálogo de classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.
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

# 4. Dicionário de Dados</h1>

Classe | Atributo | Tipo | Descrição | Regras/Restrições
-- | -- | -- | -- | --
Usuario | nome | String(100) | Nome completo. | Obrigatório
  | email | String(100) | Email para login. | Obrigatório, Único
  | endereco | String(150) | Endereço residencial. | Obrigatório
  | numeroCelular | String(20) | Contato telefônico. | Obrigatório
Aluno | matricula | String(50) | Matrícula do aluno. | Chave Primária
  | curso | Curso | Curso vinculado. | Obrigatório
Responsavel | parentesco | String(50) | Grau de parentesco. | Obrigatório
Servidor | cargo | Cargo | Cargo institucional. | Obrigatório
  | matricula | String(50) | Matrícula funcional. | Obrigatório, Único
Professor | disciplina | String(100) | Disciplina ministrada. | Obrigatório
Curso | nome_curso | String(100) | Nome do curso. | Obrigatório
  | coordenador | Servidor | Servidor responsável pela coordenação. | Obrigatório
Infracao | idInfracao | String(50) | Identificador único. | Chave Primária
  | aluno | Aluno | Aluno envolvido. | Obrigatório
  | professor | Professor | Professor responsável. | Obrigatório
  | descricao | String(255) | Descrição detalhada. | Obrigatório
  | tipo | TipoInfracao | Classificação da infração. | Obrigatório
  | data | Date | Data de registro. | Obrigatório
  | status | StatusInfracao | Situação da infração. | Obrigatório
  | penalidade | Penalidade | Penalidade associada. | Opcional
Penalidade | idPenalidade | String(50) | Identificador único. | Chave Primária
  | descricao | String(255) | Descrição da penalidade. | Obrigatório
  | tipo | TipoPenalidade | Tipo da penalidade. | Obrigatório
  | prazoDias | Integer | Prazo de cumprimento. | Opcional
  | dataAplicacao | Date | Data da aplicação. | Obrigatório
  | status | StatusPenalidade | Situação da penalidade. | Obrigatório
Assinatura | idAssinatura | String(50) | Identificador único. | Chave Primária
  | dataHora | DateTime | Data e hora da assinatura. | Obrigatório
  | tipo | TipoAssinatura | Tipo de assinatura. | Obrigatório
  | status | StatusAssinatura | Situação da assinatura. | Obrigatório
Notificacao | idNotificacao | String(50) | Identificador único. | Chave Primária
  | mensagem | String(255) | Conteúdo da notificação. | Obrigatório
  | dataHora | DateTime | Data e hora do envio. | Obrigatório
  | status | StatusNotificacao | Situação da notificação. | Obrigatório
Cargo | idCargo | String(50) | Identificador único. | Chave Primária
  | tipoCargo | TipoCargo | Tipo do cargo. | Obrigatório
