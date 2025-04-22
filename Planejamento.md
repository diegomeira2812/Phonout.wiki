## Backlog
![image](https://github.com/user-attachments/assets/ac054291-90c6-4adc-bd15-488a72a48952)
## Backlog

| Prioridade   | ID   | História de Usuário                         | Critérios de Aceitação                          |
|-------------|------|---------------------------------------------|------------------------------------------------|
| Muito Alta  | HV05 | Controle parental via senha                 | Pais limitam apps do celular do filho          |
| Alta        | HV01 | Bloquear aplicativos                        | Usuário identificado, necessidade de bloqueio  |
| Alta        | HV02 | Limitar tempo de uso                        | Usuário identificado, necessidade de limitar tempo |
| Média       | HV03 | Visualizar relatórios de uso                | Usuário cria dados para o relatório            |
| Média       | HV04 | Receber notificações de alerta              | Usuário excede limite de uso                   |
| Baixa       | HV06 | Modo de emergência para liberar apps        | Usuário bloqueado aperta botão de emergência   |


## Estimativa de Complexidade dos Casos de Uso

| Caso de Uso| Tipos de Interação | Regras de Negócio | Entidades Manipuladas | Manipulação de Dados | PNAs |
|------------|--------------------|-------------------|-----------------------|----------------------|------------|
| **Bloqueio de Aplicativos**  | Simples (API) + Complexa (GUI) | RN01  | Aplicativos   | Atualizar (U) | 9 |
| **Definição de Tempo de Uso**| Simples (API) + Complexa (GUI) | RN02  | Aplicativos, Configurações | Criar (C), Atualizar (U) | 10 |
| **Geração de Relatórios**    | Simples (API) + Complexa (GUI) | RN03  | Aplicativos, Dados de Uso | Ler (R) | 8 |
| **Envio de Alertas**         | Simples (API) + Complexa (GUI) | RN04  | Notificações, Configurações | Criar (C), Ler (R) | 9 |
| **Modo de Emergência**       | Simples (API) + Complexa (GUI) | RN05  | Aplicativos | Atualizar (U)  | 9 |
| **Controle Parental**        | Simples (API) + Complexa (GUI) | RN06  | Usuários, Aplicativos | Criar (C), Atualizar (U) | 10 |
||||||Total PNAs: 55 |

## Estimativa Baseada em PUC

PUC = (PA x DA) / 36  
PUC = (55 * 18) / 36  
PUC = 27.5  

## Estimativas de esforço, prazo e custo

| Total PUC| Horas/PUC | Equipe | Jornada | Valor/Hora | Tempo Total | Prazo Estimado | Custo Total |
|----------|-----------|--------|---------|------------|-------------|----------------|-------------|
| 27.5 | 20 horas | 4 pessoas | 8 horas por dia| R$70,00 | 550 horas | 17 dias | R$38.500,00 |

## Pontos por casos de uso
![image](https://github.com/user-attachments/assets/91944514-56c0-4b2e-b208-d61124481bd6)
![image](https://github.com/user-attachments/assets/fbd7ca9a-3080-4310-8f36-9d2fe348c77d)

Calcular os Pontos de Caso de Uso Não Ajustados:

•	Pontos Não Ajustados: 18

•	Pontos Não Ajustados dos Atores: 5

Total: 18 + 5 = 23


## Custos do projeto
![image](https://github.com/user-attachments/assets/356717b1-446b-44f8-b21c-9e2a7378547a)

## Tabela de Riscos
![image](https://github.com/user-attachments/assets/6dddb920-3229-4cf5-bb8c-e69393c5a462)
# Tabela de Riscos do Projeto

| ID     | Descrição      | Fonte      | Probabilidade | Ação de Mitigação   | Aceitação    |
|--------|----------------|------------|---------------|---------------------|--------------|
| RISK01 | Algum membro do grupo sair do projeto | Pessoa - Equipe | Baixa  |  | Aumento de horas de trabalho |
| RISK02 | Incompatibilidades com outros SO   | Tecnologia - Software   | Alta  | Treinamento de uma equipe multifuncional para trabalhar com outros SO | Não lançamento para essas versões   |
| RISK03 | Falta de apoio de ONGs  | Projeto - Orçamento| Médio  |  | Fim do projeto  |
| RISK04 | Falta de divulgação   | Projeto - Requisito     | Médio | | Renegociação com as ONGs  |
| RISK05 | Compatibilidade com versões antigas de SO  | Tecnologia - Software   | Baixa |  | Não lançamento nessas versões  |
| RISK06 | Violações de leis de privacidade e segurança   | Projeto - Requisito     | Médio | | Não lançamento nessas regiões  |
| RISK07 | Preocupação com segurança dos dados do usuário | Tecnologia - Experiência| Médio  | | Adiar lançamento do projeto |
| RISK08 | Otimização | Tecnologia - Experiência| Baixa| | Adiar lançamento do projeto |
| RISK09 | Bom funcionamento dos recursos do Phonout  | Tecnologia - Experiência| Baixa | | Adiar lançamento do projeto  |



## Cronograma
![image](https://github.com/user-attachments/assets/e9e3c100-cc57-440f-a2e4-30faf27ecc59)
![image](https://github.com/user-attachments/assets/5332b7bd-84f9-4995-8513-35f04861746a)


## Kanban
![image](https://github.com/user-attachments/assets/0b781779-bea4-494e-8b99-2b41cafd8191)
