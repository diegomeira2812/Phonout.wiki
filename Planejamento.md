# Backlog

| Prioridade   | ID   | História de Usuário                         | Critérios de Aceitação                          |
|-------------|------|---------------------------------------------|------------------------------------------------|
| Alta        | HV01 | Bloquear aplicativos                        | Usuário identificado, necessidade de bloqueio  |
| Alta        | HV02 | Limitar tempo de uso                        | Usuário identificado, necessidade de limitar tempo |
| Média       | HV03 | Visualizar relatórios de uso                | Usuário cria dados para o relatório            |
| Média       | HV04 | Receber notificações de alerta              | Usuário excede limite de uso                   |
| Médio       | HV05 | Controle parental via senha                 | Pais limitam apps do celular do filho          |
| Baixa       | HV06 | Modo de emergência para liberar apps        | Usuário bloqueado aperta botão de emergência   |


# Estimativa de Complexidade dos Casos de Uso

| Caso de Uso| Tipos de Interação | Regras de Negócio | Entidades Manipuladas | Manipulação de Dados | PNAs |
|------------|--------------------|-------------------|-----------------------|----------------------|------------|
| **Bloqueio de Aplicativos**  | Simples (API) + Complexa (GUI) | RN01  | Aplicativos   | Atualizar (U) | 9 |
| **Definição de Tempo de Uso**| Simples (API) + Complexa (GUI) | RN02  | Aplicativos, Configurações | Criar (C), Atualizar (U) | 10 |
| **Geração de Relatórios**    | Simples (API) + Complexa (GUI) | RN03  | Aplicativos, Dados de Uso | Ler (R) | 8 |
| **Envio de Alertas**         | Simples (API) + Complexa (GUI) | RN04  | Notificações, Configurações | Criar (C), Ler (R) | 9 |
| **Modo de Emergência**       | Simples (API) + Complexa (GUI) | RN05  | Aplicativos | Atualizar (U)  | 9 |
| **Controle Parental**        | Simples (API) + Complexa (GUI) | RN06  | Usuários, Aplicativos | Criar (C), Atualizar (U) | 10 |
||||||Total PNAs: 55 |

# Estimativa Baseada em PUC

PUC = (PA x DA) / 36  
PUC = (55 * 18) / 36  
PUC = 27.5  

# Estimativas de esforço, prazo e custo

| Total PUC| Horas/PUC | Equipe | Jornada | Valor/Hora | Tempo Total | Prazo Estimado | Custo Total |
|----------|-----------|--------|---------|------------|-------------|----------------|-------------|
| 27.5 | 20 horas | 4 pessoas | 8 horas por dia | R$70,00 | 660 horas | 21 dias | R$55.440,00 |


# Tabela de Riscos do Projeto

| ID     | Descrição | Fonte | Probabilidade | Impacto  | Ação de Mitigação |
|--------|-----------|-------|---------------|----------|-------------------|
| RISK01 | Algum membro do grupo sair do projeto | Pessoa - Equipe | Baixa | Médio ||
| RISK02 | Incompatibilidades com outros SO | Tecnologia - Software | Alta | Alto | Treinamento de uma equipe multifuncional para trabalhar com outros SO |
| RISK03 | Falta de apoio de ONGs | Projeto - Orçamento | Médio | Alto | Negociação e divulgação das ONGs apoiadoras|
| RISK04 | Falta de divulgação | Projeto - Requisito | Médio    | Médio ||
| RISK05 | Compatibilidade com versões antigas de SO | Tecnologia - Software   | Baixa | Médio    ||
| RISK06 | Violações de leis de privacidade e segurança   | Projeto - Requisito  | Médio   | Alto  | Avaliar políticas de segurança ao usuário dos diversos países antes do lançamento |
| RISK07 | Preocupação com segurança dos dados do usuário | Tecnologia - Experiência| Médio | Alto | Melhorar manutenção e segurança dos dados |
| RISK08 | Otimização | Tecnologia - Experiência| Baixa   | Médio    ||
| RISK09 | Bom funcionamento dos recursos do Phonout| Tecnologia - Experiência| Baixa | Médio  ||



# Cronograma

![image](https://github.com/user-attachments/assets/d9824dce-e6ef-47a8-b327-d64adda1047f)


# Kanban
![image](https://github.com/user-attachments/assets/0b781779-bea4-494e-8b99-2b41cafd8191)
