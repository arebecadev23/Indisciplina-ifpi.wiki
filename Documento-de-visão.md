# Documento de Visão – Modelo de Classes  
**Sistema de Gestão de Indisciplinas**

## 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações disciplinares no ambiente institucional. A estrutura utiliza **herança (generalização)** para agrupar os diferentes papéis de usuários a partir da superclasse abstrata **Pessoa**, promovendo reutilização de atributos comuns e melhor organização do sistema.

As **associações entre as classes** refletem o fluxo completo do processo disciplinar, desde o registro da infração até sua análise, notificação dos envolvidos, aplicação de penalidades e conclusão. O modelo busca garantir rastreabilidade, clareza de responsabilidades e aderência ao funcionamento real da instituição.

---

## 2. Diagrama de Classes
O diagrama de classes apresenta uma visão estrutural do sistema, evidenciando:

- A superclasse **Pessoa** e suas especializações (**Aluno**, **Servidor** e **Responsável**);
- A centralidade da classe **Infração**, responsável por conectar aluno, professor e curso;
- As classes institucionais **DiretoriaEnsino** e **DiretoriaGeral**, responsáveis pelo acompanhamento e gestão das ocorrências;
- As associações que permitem registro, consulta, análise e geração de relatórios.
<img width="1422" height="1144" alt="classes1 drawio (1)" src="https://github.com/user-attachments/assets/9d96e818-5cb1-4054-a05d-3508590fafe5" />


---

## 3. Catálogo de Classes

| Classe | Descrição | Atributos Principais |
|------|---------|--------------------|
| Pessoa | Superclasse abstrata que representa qualquer pessoa que interage com o sistema. | nome, email, endereco, numeroCelular |
| Aluno | Subclasse de Pessoa. Representa o estudante envolvido em infrações disciplinares. | matricula, curso |
| Responsável | Subclasse de Pessoa. Representa o responsável legal pelo aluno. | parentesco |
| Servidor | Subclasse de Pessoa. Representa servidores da instituição que utilizam o sistema. | cargo, matricula |
| Professor | Especialização de Servidor. Representa o docente responsável por registrar infrações. | disciplina |
| Cargo | Representa o cargo institucional ocupado por um servidor. | tipoCargo |
| Curso | Representa o curso ao qual o aluno está vinculado. | nome_curso, coordenador |
| Infração | Representa a ocorrência disciplinar registrada no sistema. | idInfracao, aluno, professor, descricao, tipo, data, status, penalidadeAplicada |
| DiretoriaEnsino | Responsável pela análise, acompanhamento e validação das infrações. | listaInfracoes |
| DiretoriaGeral | Instância responsável pelo acompanhamento institucional e relatórios gerais. | — |

---

## 4. Dicionário de Dados

### Classe: Pessoa

| Atributo | Tipo | Descrição | Regras / Restrições |
|--------|------|-----------|-------------------|
| nome | String(100) | Nome completo da pessoa | Obrigatório |
| email | String(100) | Email para login e notificações | Obrigatório, Único |
| endereco | String(150) | Endereço residencial | Obrigatório |
| numeroCelular | String(20) | Número de celular para contato | Obrigatório |

---

### Classe: Aluno

| Atributo | Tipo | Descrição | Regras / Restrições |
|--------|------|-----------|-------------------|
| matricula | String(50) | Matrícula única do aluno | Chave Primária |
| curso | Curso | Curso em que o aluno está matriculado | Obrigatório |

---

### Classe: Responsável

| Atributo | Tipo | Descrição | Regras / Restrições |
|--------|------|-----------|-------------------|
| parentesco | String(50) | Grau de parentesco com o aluno | Obrigatório |

---

### Classe: Servidor

| Atributo | Tipo | Descrição | Regras / Restrições |
|--------|------|-----------|-------------------|
| cargo | Cargo | Cargo institucional ocupado | Obrigatório |
| matricula | String(50) | Matrícula funcional do servidor | Obrigatório, Único |

---

### Classe: Professor

| Atributo | Tipo | Descrição | Regras / Restrições |
|--------|------|-----------|-------------------|
| disciplina | String(100) | Disciplina ministrada pelo professor | Obrigatório |

---

### Classe: Curso

| Atributo | Tipo | Descrição | Regras / Restrições |
|--------|------|-----------|-------------------|
| nome_curso | String(100) | Nome do curso | Obrigatório |
| coordenador | String(100) | Nome do coordenador do curso | Obrigatório |

---

### Classe: Infração

| Atributo | Tipo | Descrição | Regras / Restrições |
|--------|------|-----------|-------------------|
| idInfracao | String(50) | Identificador único da infração | Chave Primária |
| aluno | Aluno | Aluno envolvido na infração | Obrigatório |
| professor | Professor | Professor que registrou a infração | Obrigatório |
| descricao | String(255) | Descrição detalhada da ocorrência | Obrigatório |
| tipo | String(30) | Tipo da infração (leve, média ou grave) | Obrigatório |
| data | Date | Data do registro da infração | Obrigatório |
| status | String(30) | Situação da infração (pendente, analisada, concluída) | Obrigatório |
| penalidadeAplicada | String(100) | Penalidade aplicada à infração | Opcional |

---

### Classe: DiretoriaEnsino

| Atributo | Tipo | Descrição | Regras / Restrições |
|--------|------|-----------|-------------------|
| listaInfracoes | List<Infração> | Lista de infrações registradas no sistema | Gerenciada pelo sistema |

---


# 5. Recursos do Produto(Funcionalidades)
* Registro digital de advertências pelos professores.
* Assinaturas eletrônicas para os pais sem a necessidade de ida ao campus.
* Notificações automáticas enviadas aos responsáveis.
* Acesso dos responsáveis ao histórico de ocorrências.
* Alertas para os alunos sobre suas infrações e riscos de penalidade.
* Sistema sugere a penalidade de acordo com a descrição do professor.
* Coordenação revisa a penalidade pelo sistema, edita (se necessário) e dá continuidade. 
* Relatórios gerais para gestão escolar acompanhar o comportamento dos alunos.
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