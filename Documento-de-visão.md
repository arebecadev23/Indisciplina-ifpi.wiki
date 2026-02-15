# Documento de Visão – Modelo de Classes  
**Sistema de Gestão de Indisciplinas**

## 1. Escopo do Projeto
O Sistema de Gestão de Indisciplinas tem como objetivo digitalizar e organizar o processo de registro, análise e acompanhamento de infrações disciplinares na instituição, garantindo rastreabilidade, transparência e controle institucional.

---

## 2. Problema

### 2.1 Instrução do Problema
O processo atual de registro de infrações disciplinares ocorre de forma manual ou descentralizada, dificultando o acompanhamento, controle e aplicação adequada de penalidades.

### 2.2 Problemas a serem resolvidos
- Falta de padronização no registro de ocorrências.
- Dificuldade de acompanhamento do histórico do aluno.
- Falta de comunicação eficiente com responsáveis.
- Ausência de controle automatizado de penalidades acumuladas.
- Dificuldade na geração de relatórios institucionais.

---

## 3. Descrição da Parte Interessada e do Usuário

### 3.1 Resumo das Partes Interessadas

| Parte Interessada | Interesse |
|-------------------|----------|
| Professores | Registrar ocorrências e acompanhar registros. |
| Alunos | Acompanhar sua situação disciplinar. |
| Responsáveis legais | Receber notificações e assinar ocorrências. |
| Coordenação | Analisar e aplicar penalidades. |
| Diretoria de Ensino | Acompanhar dados institucionais. |
| Diretoria Geral | Acompanhamento estratégico. |
| Equipe de TI | Manutenção e suporte do sistema. |
| Instituição | Organização e controle do processo disciplinar. |

### 3.2 Resumo dos Usuários

| Usuário | Responsabilidade |
|---------|-----------------|
| Professor | Registra ocorrências no sistema. |
| Aluno | Visualiza suas ocorrências. |
| Responsável | Recebe notificações e realiza assinatura eletrônica. |
| Coordenação | Analisa e aplica penalidades. |
| Diretoria de Ensino | Acompanha indicadores institucionais. |
| Diretoria Geral | Realiza acompanhamento estratégico. |

---

## 4. Visão Geral do Produto

### 4.1 Perspectiva do Produto
O sistema será uma aplicação web responsiva, acessível via computadores e dispositivos móveis, com possibilidade de integração futura com o SUAP e outras APIs institucionais.

### 4.2 Resumo dos Recursos
- Registro digital de infrações.
- Sugestão automática de penalidade.
- Análise e validação pela coordenação.
- Aplicação de penalidade vinculada à infração.
- Geração automática de notificações.
- Envio de notificações aos responsáveis.
- Registro de assinatura eletrônica.
- Controle de status das infrações e penalidades.
- Consulta ao histórico do aluno.
- Relatórios institucionais completos.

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