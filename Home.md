# 1. Escopo do Projeto.


Criando um programa para ajudar na organização é é demandas no processo de advertência, permitir comunicado automatizado com o responsáveis. O sistema irá organizar informações, registrar ocorrências, permitir acesso multiusuário (professores, coordenação, alunos e responsáveis) O propósito principal é tornar o processo mais rápido, eficiente, transparente e padronizado.

# 2. Problema.
O processo de advertência utilizado pela instituição é antigo, manual e lento, exigindo formulários físicos, assinaturas presenciais e comunicação por e-mail, o que gera falhas, atrasos e perda de informações. Assim precisa ser mais eficiente com etapas automáticas.
## 2.1 Instrução do Problema:

| O problema: | Falta de sistema automatizado para registro e envio de advertências. |
| ------------- | -------------------- |
| O que afeta / quem afeta: | professores, coordenadores, direção, pedagogia, alunos e responsáveis, prejudicando o controle disciplinar. |
| O impacto  | má comunicação entre escola e família, perda de dados, demora de algumas aplicações  disciplinares  |
| solução | Criar um sistema automatizado, com uma função de assinatura online(adoção de termos),ter níveis de acesso(diferentes funções para cada um), notificações automáticas e relatórios de advertências. |

## 2.2 Problemas a serem resolvidos:

| Problema | Descrição |
| ---------- | ---------- |
| Falta de registro | Informações não registradas corretamente ou podem se perder |
| Comunicação falha | Alunos podem não falar para seus pais; e-mail pode atrasar |
| Demora no processo | O coordenador tem que assinar documentos e enviar pelo e-mail, necessitando de formulários físicos e assinturas de terceiros |
| Falta de automação | falta de notificação para o coordenador sobre a situação do aluno(advertência anteriores) |

# 3. Descrição da Parte Interessada e do Usuário.

| Parte interessada | Descrever |
| ----------------- | ------ |
| Professor | registra ocorrência e descreve o fato da indisciplinar |
| Coordenador| Analisa e decide o tipo de advertência; encaminha à pedagogia.|
| Pedagogia / ETEP | encaminha essa advertência para os pais, retorna quando tiver o contato |
| Aluno | Recebe advertências e ver seu histórico |
| pais / Responsáveis | acompanhar e recebem notificações da advertência e assinar eletronicamente( aceitar os termos) |
| Direção de Ensino | Avalia as decisões tomadas e relatórios gerais podemdo(aplicar advertência oral, escrita e suspensão) |
| Diretor Geral | Pode aplicar todas as modalidades de advertência. |

# 4. Visão Geral do Produto.

O produto tem como meta a criação de um sistema que permitirá gerenciar e registrar advertência dos alunos, automatizar comunicação, gerar relatórios e manter histórico.

## 4.1 Perspectiva do Produto.

Integração com sistemas SUAP, podendo futuramente unificar dados de desempenho e comportamento, com autenticação de usuários, multiacesso e automação de processos. O produto substituirá planilhas e documentos físicos, centralizando informações em um único ambiente.

## 4.2 Resumo dos Recursos.

|Recursos|Descrever o tipo|
|--------|----------------|
| Cadastro de advertências | Registra todos os dados da ocorrência |
| Classificação por tipo | Ex: leve, média, grave(expulsão) |
| Assinatura digital | Termos eletrônicos seguros |
| Notificação Automática | Envio por e-mail ou aplicativo(whatzp) |
| Histórico por aluno | Visualização em ordem cronológica |
| Acesso multiusuário | Permita que todas as partes interaçãdas possa acessar e interagir como seu nível de acesso |

# 5. Recursos do Produto(Funcionalidades).
**O sistema dispõe das seguintes funcionalidades:**

* Registro de ocorrências disciplinar
* Cadastro e gerenciamento dos tipos de advertências
* Níveis de acesso de usuários (professor, coordenação, pedagogia, direção e responsáveis)
* Notificação automática aos responsáveis, Alerta para reincidência (ex: 3 advertências = suspensão).
* Assinatura digital do termo de advertência
* Histórico e relatórios de advertências
* Sistema automático de verificação de reincidência
* Biblioteca informativa sobre tipos e gravidade das advertências (recomendação advertência a ser aplicada).
* Dashboard gerencial para análise de dados disciplinares

**TABELA DE FUNCIONALIDADES**
| Funcionalidades | resumo |
|-----|------|
| Registro de Ocorrência | Permite que o professor registre uma indisciplina com descrição e informações do aluno. |
| Gestão de Advertências | Coordenador avalia o caso e emite advertência (oral, escrita, suspensão ou expulsão). |
| Notificação Automática | Envia automaticamente comunicado aos responsáveis por e-mail ou aplicativo. |
| Assinatura Digital | Permite assinatura eletrônica do responsável sobre o termo de advertência. |
| Níveis de Acesso | Define permissões específicas conforme perfil (professor, coordenador, pedagogia, direção, responsáveis). |
| Histórico do Aluno | Exibe todas as advertências anteriores e acompanhamento disciplinar. |
| Relatórios e Dashboard | Gera gráficos e relatórios para análise de disciplina por turma, curso ou período. |
| Alerta de Reincidência | Sistema identifica quando o aluno atinge 2 ou mais advertências e notifica coordenação para nova medida. |
| Biblioteca de Normas | Disponibiliza informações sobre regras e tipos de advertências, com exemplos e níveis de gravidade. |
| Registro de Retorno da Pedagogia | Permite registrar resposta dos responsáveis e finalização do processo. |

# 6. Caso de Uso.

## 6.1 Diagrama de caso e de uso.
<img width="574" height="402" alt="Diagrama sem nome drawio" src="https://github.com/user-attachments/assets/e87c69c9-0bd9-41f4-a73b-9e545bb5277d" />


## 6.2 Fluxo de caso de uso.
| Caso de Uso | Ator principal | Descrição Resumida |
|---|---|---|
| Registrar Advertência | Professor | Registra o incidente e insere dados da ocorrência no sistema |
| Aprovar Advertência | Coordenador | Avalia e valida a advertência, definindo o tipo (oral, escrita, suspensão). |
| Notificar Responsáveis | Pedagogia / Sistema | Envia notificação automática aos responsáveis via e-mail/app e registra retorno. |
| Consultar Histórico do Aluno | Professor / Coordenador / Pais | Permite visualizar histórico completo de advertências. |
| Gerar Relatórios | Coordenador / Direção | Gera relatórios gerenciais e dashboards sobre ocorrências e reincidência. |
| Verificar Reincidência | Sistema | Identifica número de advertências e gera alerta (ex: suspensão após 3 registros). |
| Login e Controle de Acesso | Todos Usuários | Autentica usuários conforme nível de permissão. |
| Cadastrar Tipo de Advertência | Coordenador | Define tipo e gravidade (leve, média, grave, suspensão, expulsão). |

# 7. Restrições.

## 7.1 Restrições de Design.

Deve ser intuitivo e de fácil uso para os profissionais da área, tendo uma interface amigável, sendo compatível com desktop e dispositivos móveis.

## 7.2 Restrições de Segurança.

Os dados armazenados pelo sistema devem se manter confidenciais, para manter sempre o direito sigilo profissional do paciente, controle de acesso e níveis de usuário, dados protegidos por criptografia.

## 7.3 Restrições de Metodologia (Processos e Ferramentas)

A metodologia de desenvolvimento da plataforma será baseada em práticas ágeis, Desenvolvimento incremental, DevOps, banco de dados relacional, entrega contínua e comunidades de software livre, tendo seu código fonte disponibilizado gratuitamente para uso por toda a comunidade.
