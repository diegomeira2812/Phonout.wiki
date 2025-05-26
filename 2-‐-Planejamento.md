# Backlog

| Prioridade   | ID   | História de Usuário                        | 
|-------------|------|---------------------------------------------|
| Alta        | HV01 | Como usuário, quero bloquear os aplicativos do meu celular, para evitar o uso excessivo de certos apps.  |
| Alta        | HV02 |Como usuário, quero limitar o tempo de uso dos aplicativos do meu celular, para evitar o uso excessivo de certos apps.|
| Média       | HV03 |   Como usuário, quero visualizar os relatórios de uso dos aplicativos do meu celular, para acompanhar o tempo que estou passando em cada aplicativo (tempo de uso). |
| Média       | HV04 |Como usuário, quero receber notificações, para me alertar caso o limite imposto de uso seja excedido.              | 
| Média       | HV05 | Como pais, queremos o controle parental do aplicativo através de senha, para poder controlar o uso dos aplicativos do celular do meu filho.               |
| Baixa       | HV06 | Como usuário, quero um modo de emergência, para caso necessite usar um aplicativo sem os seus limites impostos.       |

# Critérios de Aceitação

### HV01:
- Dado: Que o usuário seja identificado como usuário.
- Quando: Um usuário sinta a necessidade de bloquear o uso de certos apps.
- Então: O usuário bloqueia o aplicativo desejado.

### HV02:
- Dado: Que o usuário seja identificado como usuário.
- Quando: Um usuário sinta a necessidade de limitar o tempo de uso de certos apps.
- Então: O usuário limita o tempo de uso do aplicativo desejado.

### HV03:
- Dado: Que o usuário use o aplicativo para ter o relatório.
- Quando: Um usuário sinta a necessidade de visualizar seu desempenho (autocontrole).
- Então: O usuário usa o aplicativo, assim cria os dados para o relatório.

### HV04:
- Dado: Que o usuário exceda o uso de um aplicativo.
- Quando: Um usuário exceda o limite imposto de uso.
- Então: O usuário recebe notificações de alerta.

### HV05:
- Dado: Que os pais queiram limitar o uso dos aplicativos dos seus filhos.
- Quando: Os pais sentirem a necessidade de limitar os aplicativos dos seus filhos.
- Então: Os pais limitam o tempo de uso do aplicativo desejado dos seus filhos.

### HV06:
- Dado: Que o usuário esteja limitado/bloqueado.
- Quando: Um usuário tenha a necessidade de liberar um aplicativo.
- Então: O usuário aperta o botão de emergência, assim liberando o uso dos aplicativos bloqueados/limitados.

# Estimativa de Complexidade dos Casos de Uso

| Caso de Uso| Tipos de Interação | Regras de Negócio | Entidades Manipuladas | Manipulação de Dados | PNAs |
|------------|--------------------|-------------------|-----------------------|----------------------|------------|
| **Bloquear Aplicativos**  | Complexa (GUI) | RN01  | 1 | Media (C) | 7 |
| **Limitar Aplicativos**  | Complexa (GUI) | RN02  | 1 | Media (C) | 7 |
| **Visualizar Relatorios de Uso**  | Complexa (GUI) | RN03  | 1 | Media (C) | 7 |
| **Registrar Admin**  | Complexa (GUI) | RN06 | 1 | Media (C) | 7 |
| **Ativar modo de emergencia**  | Complexa (GUI) | RN05  | 1 | Simples (R) | 6 |
| **Ativar modo de Controle Parental**  | Complexa (GUI) | RN06  | 1 | Simples (R) | 6 |

|Total PNAs: 40 |

# Estimativa Baseada em PUC

PUC = (PA x DA) / 36  
PUC = (40 * 18) / 36  
PUC = 20  

# Estimativas de esforço, prazo e custo

| Total PUC| Horas/PUC | Equipe | Jornada | Valor/Hora | Tempo Total | Prazo Estimado | Custo Total | Valor p/ cada membro |
|----------|-----------|--------|---------|------------|-------------|----------------|-------------|----------------------|
| 20 | 20 horas | 4 pessoas | 8 horas por dia | R$70,00 | 400 horas | 16 dias | R$35.840,00 | R$8.960,00 |


# Tabela de Riscos do Projeto

| ID     | Descrição | Fonte | Probabilidade | Impacto  |
|--------|-----------|-------|---------------|----------|
| RISK01 | Algum membro do grupo sair do projeto | Pessoa - Equipe | Baixa | Médio |
| RISK02 | Incompatibilidades com outros SO | Tecnologia - Software | Alta | Alto |
| RISK03 | Falta de apoio de ONGs | Projeto - Orçamento | Médio | Alto |
| RISK04 | Falta de divulgação | Projeto - Requisito | Médio    | Médio |
| RISK05 | Compatibilidade com versões antigas de SO | Tecnologia - Software   | Baixa | Médio    |
| RISK06 | Violações de leis de privacidade e segurança   | Projeto - Requisito  | Médio   | Alto  |
| RISK07 | Preocupação com segurança dos dados do usuário | Tecnologia - Experiência| Médio | Alto |
| RISK08 | Otimização | Tecnologia - Experiência| Baixa   | Médio    |
| RISK09 | Bom funcionamento dos recursos do Phonout| Tecnologia - Experiência| Baixa | Médio  |

# Planos de mitigação e contingência de riscos:

| ID     | Risco | Mitigação - Probabilidade | Mitigação - Impacto | Ação de Contingência |
|--------|-------|----------------------------|----------------------|-----------------------|
| RISK02 | Incompatibilidades com outros SO | Treinar a equipe para desenvolver com foco em multiplataformas (Linux, Mac, Windows, etc.) e usar bibliotecas cross-platform. | Realizar testes de compatibilidade em diferentes sistemas antes do lançamento para corrigir erros e reduzir falhas ao usuário. | Adiar o lançamento em plataformas problemáticas e liberar patches/atualizações emergenciais para corrigir bugs críticos. |
| RISK03 | Falta de apoio de ONGs | Contatar e firmar parcerias com ONGs com antecedência e oferecer contrapartidas interessantes (visibilidade, participação no projeto, etc.). | Estabelecer um plano de marketing independente, para manter o engajamento do público mesmo sem o apoio de ONGs. | Reestruturar a proposta para atrair novos apoiadores rapidamente, inclusive empresas ou influenciadores, e adaptar o orçamento ao novo cenário. |
| RISK06 | Violações de leis de privacidade e segurança | Estudar as legislações de países-alvo (como LGPD, GDPR) e aplicar o "privacy by design" desde o início do desenvolvimento. | Implementar políticas de acesso restrito, criptografia e logs de segurança para proteger os dados, mesmo se houver falhas legais. | Contratar consultoria jurídica emergencial e aplicar hotfixes nos pontos de vulnerabilidade legal identificados. Suspender temporariamente o acesso em países com risco jurídico. |
| RISK07 | Preocupação com segurança dos dados do usuário | Realizar campanhas de transparência com o usuário sobre como os dados são usados, e usar boas práticas de desenvolvimento seguro (OWASP, por exemplo). | Implementar backups, criptografia, autenticação forte (como MFA) e respostas rápidas a incidentes. | Criar um canal de resposta a incidentes para lidar com vazamentos e suspeitas de invasão, notificar os usuários afetados e corrigir falhas rapidamente. |


# Cronograma

![phontcronograma](https://github.com/user-attachments/assets/75813f1d-7cf6-4e26-a9fb-ee096b71e601)



# Kanban
![image](https://github.com/user-attachments/assets/0b781779-bea4-494e-8b99-2b41cafd8191)

# Itens de Configuração (IC's) e Diretrizes para identificação

## Github:
* Características: Nosso github é composto por um repositório com os arquivos de nosso projeto, além de uma boa descrição de cada funcionalidade de nosso aplicativo (Phonout). 
* Descrição: O GitHub é um repositório onde a equipe armazena as informações do projeto, explicando na wiki o passo a passo de cada parte do projeto.
* Responsável: Giovanne.

## Canva:
* Características: Justificativas, Obj SMART, Benefícios, Produto, Requisitos, Stakeholders, Equipe, Premissas, Grupo de Entregas, Restrições, Riscos, Linha do tempo, Custos.
* Descrição: O Canva é uma metodologia para organizar e resumir as informações do projeto para os interessados desde suas fase inicial até o final do projeto.
* Responsável: Equipe

## Kanban
* Características: Histórias de usuário, Afazeres, Fazendo, Feito.
* Descrição: Maneira de organizar a equipe por tarefas indicando seu status.
* Responsável: Lucas

## Cronograma
* Características: Dias, Preços, Equipe.
* Descrição: Gráfico que mostra o plano de desenvolvimento do projeto.
* Responsável: Diego

## AS-IS
* Características: Fluxograma dos demais aplicativos.
* Descrição: Mostrar as limitações dos outros aplicativos comparado com o nosso.
* Responsável: Diego e Rômulo

## TO-BE
* Características: Fluxograma descrevendo todos as funcionalidades do nosso aplicativo, melhorando o que foi apresentado no modelo AS IS.
* Descrição: O projeto com os problemas do AS-IS resolvidos e de maneira melhorada.
* Responsável: Diego e Rômulo

## Diagrama de Casos de usuário
* Características: Atores, Requisitos funcionais, Aplicativo.
* Descrição: Gráfico que mostra o que um usuário pode realizar enquanto interage com o sistema.
* Responsável: Diego e Giovanne

## Requisitos Não Funcionais
* Características: Funcionalidades que não são mostradas ao usuário, necessárias para o aplicativo funcionar com êxito.
* Descrição: Ele descreve como o sistema deve ser, ou seja, especifica qualidades, restrições ou padrões que o sistema deve seguir.
* Responsável: Lucas e Rômulo

## Regras de Negócio
* Características: Regras e condições que dizem como o sistema deve funcionar de acordo com o que o projeto precisa.
* Descrição: São requisitos relacionados à experiência do usuário no aplicativo, ao conteúdo disponível e aos acessos permitidos no sistema.
* Responsável: Diego e Rômulo

# Regras para organização dos IC's no repositório do projeto
Buscamos distribuir as atividades de forma equilibrada entre os membros da equipe, permitindo que todos se envolvam com o projeto e colaborem no seu avanço. Estabelecemos que cada integrante é responsável por corrigir as tarefas que realizou.

# Regras para o controle de mudanças e de versionamento dos IC's
Usamos os commits do GitHub para controlar as versões e documentar os arquivos do projeto. Além disso, aproveitamos as revisões da aba wiki, no próprio repositório, para manter as informações atualizadas e acompanhar as alterações realizadas no Phonout.
