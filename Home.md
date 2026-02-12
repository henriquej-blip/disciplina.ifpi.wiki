# 1. Escopo do Projeto

O sistema tem como objetivo modernizar e automatizar todo o processo de registro, análise e conclusão de infrações disciplinares dentro da instituição. Ele substituirá formulários físicos e comunicações manuais, garantindo organização, transparência, rastreabilidade e comunicação eficiente entre professores, coordenação, pedagogia, direção, alunos e responsáveis.

Cada infração possui um identificador único (ID) e um status que evolui conforme as etapas do fluxo.

### O sistema permitirá:

* Registrar infrações de maneira padronizada
* Encaminhar automaticamente para a coordenação
* Aplicar penalidades conforme a Organização Didática
* Coletar ciência digital de aluno e responsável
* Gerar notificações automáticas
* Registrar assinaturas institucionais (coordenação, direção)
* Concluir infrações somente após todas as etapas obrigatórias
* O foco principal é tornar o processo mais rápido, seguro, padronizado e auditável

# 2. Problema

Atualmente, o processo de advertência/infração é manual, fragmentado e burocrático. Depende de documentos físicos, assinaturas presenciais e comunicação via e-mail, o que gera atrasos, inconsistências e perda de informações.

O professor também destacou que o processo precisa seguir etapas formais da Organização Didática e incluir assinaturas, registros de ciência e rastreamento completo das etapas, algo que o modelo atual não oferece.

## 2.1 Instrução do Problema

| Item | Descrição |
| ---- | --------- |
| O problema | Falta de um sistema automatizado completo para registrar, acompanhar e concluir infrações. |
| Quem é afetado | Professores, coordenadores, pedagogia, direção, responsáveis e alunos. |
| Impacto | Comunicação lenta, perda de documentos, falta de rastreabilidade, dificuldade para aplicar penalidades corretas e para identificar reincidência. |
| Solução | Criar um sistema automatizado com assinatura digital, etapas obrigatórias, coleta de ciência, níveis de acesso, notificações automáticas e relatórios. |

## 2.2 Problemas a serem resolvidos

| Problema | Descrição |
| -------- | --------- |
| Falta de registro estruturado | Informações podem estar incompletas, incorretas ou se perder.|
| Comunicação falha | Aluno nem sempre informa os responsáveis; e-mails podem atrasar. |
| Processo demorado | Coordenador precisa lidar com formulários físicos e tramitações manuais. |
| Falta de automação | O sistema atual não identifica reincidência, nem sugere penalidades. |
| Falta de rastreabilidade | Não há registro das etapas realizadas (assinaturas, ciência, notificações). |
| Dependência excessiva do coordenador | Tudo passa por ele manualmente, o que sobrecarrega e gera atraso. |

# 3. Partes Interessadas e Usuários

| Parte interessada | Descrição |
| ----------------- | --------- |
| Professor | Registra infração e pode encaminhar para análise do coordenador. |
| Coordenador | Analisa infração, define penalidade e aplica medidas. |
| Pedagogia / ETEP | Envia notificações aos responsáveis e acompanha retorno. |
| Aluno | Recebe penalidades e registra ciência digital. |
| Responsáveis | Recebem notificações e registram ciência da penalidade. |
| Direção de Ensino | Assina penalidades mais graves e supervisiona o processo. |
| Direção Geral | Assina penalidades de maior gravidade (ex.: suspensão, expulsão). |
| Sistema | Automatiza notificações, identifica reincidências e controla fluxo. |

# 4. Visão Geral do Produto

**O sistema permitirá gerenciar infrações escolares de forma digital, seguindo o fluxo formal:**

1. Comunicar Infração;
2. Analisar e definir Penalidade;
3. Coletar ciência do aluno e responsáveis;
4. Registrar assinaturas institucionais;
5. Concluir a infração.

Cada infração possuirá:
- Identificador único (ID);
- Status de acompanhamento;
- Data e hora do registro;
- Registro de todas as mudanças de etapa (log).

Além disso, permitirá anexar evidências, consultar históricos, gerar relatórios e identificar reincidências.

### 4.1 Perspectiva do Produto

O sistema poderá futuramente integrar-se ao SUAP, permitindo unificação de dados acadêmicos e comportamentais. Também terá suporte a autenticação multiusuário e automações baseadas em regras institucionais.

### 4.2 Resumo dos Recursos

| Recursos | Descrição |
| -------- | --------- |
| Registro de infrações | Registra descrição, aluno, evidências e contexto. |
| Classificação por tipo | Classificação da infração conforme Organização Didática. |
| Assinatura digital | Assinatura do aluno, responsável e autoridades. |
| Notificação automática | Envio de e-mails ou mensagens aos envolvidos. |
| Histórico do aluno | Registro completo de todas as ocorrências e penalidades. |
| Acesso multiusuário | Permissões conforme o perfil do usuário. |
| Rastreamento de Etapas | Acompanhamento das fases até conclusão. |
| Identificação de reincidência | Sistema verifica automaticamente e sugere medidas. | 
| Controle de Status | A infração muda de status conforme as etapas do processo. |
| Notificações Estruturadas | Registro formal de notificações enviadas com data, hora e status. |
| Prazo de Penalidade | Penalidades podem possuir prazo para cumprimento. |

# 5. Recursos do Produto (Funcionalidades)

* Registrar infrações com dados completos e anexos (foto, vídeo, documento).
* Encaminhar infração para coordenador automaticamente.
* Coordenador analisa e aplica penalidade com fundamentação.
* Identificação automática de reincidência.
* Notificação automática para responsáveis e coordenação.
* Ciência digital do aluno.
* Ciência digital dos responsáveis.
* Assinaturas institucionais conforme tipo de penalidade.
* Conclusão da infração somente após todas as etapas.
* Histórico completo das infrações.
* Relatórios e dashboards.
* Biblioteca de normas disciplinares.
* Registro do retorno da pedagogia.
* Controle de níveis de usuário.

### 5.1 Tabela:

| Funcionalidade | Resumo |
| -------------- | ------ |
| Registrar Infração | Cadastro por professor, coordenação, direção ou pedagogia. |
| Analisar Infração | Coordenador avalia e define penalidade. |
| Aplicar Penalidade | Sistema registra decisão e condições. |
| Notificações Automáticas | Envie avisos ao responsável e equipe. |
| Ciência Digital | Confirmação pelo aluno e responsável. |
| Assinaturas | Coordenador, direção de ensino ou direção geral. |
| Concluir Infração | Status final após todas as etapas cumpridas. |
| Histórico | Reúne todas as infrações do aluno. |
| Relatórios | Análises de turmas, cursos, reincidência. |
| Registro de Evidências | Upload de arquivos que comprovam a infração. |

# 6. Caso de Uso

### 6.1 Diagrama de caso e de uso.

<img width="493" height="468" alt="Captura de tela 2025-12-06 141328" src="https://github.com/user-attachments/assets/c8c8804e-da11-4560-9ed6-fc84c9bffe22" />


### 6.2 Fluxo dos Casos de Uso

| Caso de Uso | Ator | Descrição |
| ----------- | ---- | --------- |
| Comunicar Infração | Professor / Coord. / Pedagogia / Direção | Registra incidente e envia para análise. |
| Analisar Infração | Coordenador | Avalia, verifica reincidência e define penalidade. |
| Aplicar Penalidade | Coordenador / Sistema | Penalidade registrada com fundamento. |
| Notificar Responsáveis | Sistema / Pedagogia | Envia comunicado automático. |
| Dar Ciência | Aluno / Responsável | Confirma ciência digital da penalidade. |
| Assinar Penalidade | Coordenação / Direção | Assinatura institucional conforme gravidade. |
| Concluir Infração | Sistema / Coordenação | Finaliza processo após todas as etapas. |
| Gerar Relatórios | Coordenação / Direção | Obtém relatórios gerenciais. |

Observação:
A infração só poderá ser concluída se:
- Penalidade estiver registrada;
- Ciência do aluno confirmada;
- Ciência do responsável confirmada;
- Assinaturas institucionais realizadas (quando aplicável).

# 7. Restrições.

### 7.1 Design

Interface intuitiva, responsiva e compatível com desktop e dispositivos móveis.

### 7.2 Segurança

* Sigilo profissional;
* Criptografia;
* Perfis com permissões diferentes;
* Registro de logs e rastreamento.

### 7.3 Metodologia

Desenvolvimento incremental, práticas ágeis, DevOps, banco de dados relacional e código aberto (comunidades de software livre).