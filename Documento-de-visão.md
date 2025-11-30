# 1. Escorpo 
#### O projeto tem como objetivo digitalizar e automatizar o processo disciplinar no ambiente institucional, substituindo processos manuais, tendo um controle das ocorrências disciplinares. A proposta é ter uma plataforma que: 
O sistema será independente do SUAP, podendo ser integrado a ele por meio de APIs. O mesmo integrará professores, coordenação, alunos e responsáveis.
# 2. Problema 
palavras chave
## 2.1 Instrução do problema 
O modelo atual de controle de indisciplinas é ineficiente, além de burocrático. Professores dependem de formulários impressos, que seão entregues aos alunos para assinatura dos responsáveis e caso o aluno não devolva o documento, a comunicação com a família é atrasada. Além disso, os pais não tem acesso ao SUAP, e os professores não podem registrar ocorrências, apenas visualiza-las. Isso vai gerar uma sobrecarga na coordenação e também a falta de acompanhamento das familias. 
## 2.2 Problemas a serem resolvido 
O problema é | O processo atual de controle de indisciplinas é manual, lento e burocrático, baseado em formulários impressos.
-- | --
O que afeta | Afeta professores, coordenação, alunos e responsáveis, prejudicando o registro, acompanhamento e comunicação das ocorrências.
O impacto do problema é | Atraso na comunicação com responsáveis, sobrecarga da coordenação, falta de transparência, falta de automação e uso excessivo de papel.
Uma solução seria | Criar uma plataforma digital que registre ocorrências, automatize notificações, permita assinaturas eletrônicas e forneça acesso para responsáveis e alunos.
# 3. Descrição da parte interessada e do usuário 
## 3.1 Partes Interessadas
Parte Interessada | Função no Sistema | Benefício
-- | -- | --
Professores | Garantir que registros disciplinares sejam feitos corretamente e mantidos no sistema. | Processo organizado e sem uso de papel.
Coordenação | Supervisionar o fluxo de ocorrências, validar registros e aplicar penalidades. | Controle centralizado e automação do processo disciplinar.
Gestão Escolar | Acompanhar o comportamento geral dos alunos e consultas institucionais. | Relatórios e visão ampla do cenário disciplinar.
## 3.2 Usuários do Sistema

Usuário | Função no Sistema | Benefício
-- | -- | --
Responsáveis (pais/guardião) | Receber notificações, visualizar advertências e confirmar ocorrências. | Comunicação rápida e transparente com a escola.
Alunos | Consultar advertências e acompanhar seu próprio histórico disciplinar. | Maior consciência sobre seu comportamento.
Professores | Registrar ocorrências e acompanhar histórico dos alunos. | Processo digital, rápido e sem burocracia.
Coordenação | Validar, aprovar e revisar ocorrências. | Gerenciamento mais eficiente e automatizado.


# 4. Visão geral do produto
## 4.1 Perspectiva do produto 
O sistema será uma plataforma web responsiva com acesso seguro para cada tipo de usuário. Ele vai eliminar o uso de papel para assinaturas eletrônicas, vai notificar os responsáveis via whatsapp e vai alertar os alunos de suas ocorrencias. A ferramenta propõe unir tecnologia, comunicação e a gestão pedagogica, simplificando o fluxo das advertências tornando-o mais eficiente. 
## 4.2 Resumo dos recursos 
### Recursos do produto (Funcionalidades)
* Permita o registro das advertências pelos professores.
* Reduza o uso de papel por meio de assinaturas eletrônicas.
* Envie notificações automáticas via  WhatsApp para os responsáveis. 
* Exiba mensagens alertando os alunos sobre suas infrações.
* Aplique critérios automáticos de penalidades conforme as normas da instituição.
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