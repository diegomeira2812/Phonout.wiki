## Modelo As Is

### Minimalist Phone

![modelo AS IS drawio](https://github.com/user-attachments/assets/5bf4bb8b-5355-49b5-8370-5806529487f9)
### Problemas:
* Necessário pagar mensalidade;
* Não há recursos de controle parental;
* Não há opção de mostrar relatórios de uso.


### Light Phone

![image](https://github.com/user-attachments/assets/92b71a67-b746-4f33-aa96-684043487618)

### Problemas:
* Necessário adquirir o celular;
* Dificuldade de acesso para compra;
* Preço elevado;
* Não há recursos de controle parental;
* Não há opção de mostrar relatórios de uso.

## Modelo To Be

### Bloqueio de Aplicativos
![image](https://github.com/user-attachments/assets/971f7f49-d06f-472f-b1eb-7b2017d4b63a)

### Limitador de Aplicativos
![image](https://github.com/user-attachments/assets/4fb2c5b2-eb1d-472a-821c-98701494ed47)

### Relatórios de Uso
![image](https://github.com/user-attachments/assets/5435a35c-1d7a-47e9-854c-8527d360e160)

### Alertas e Notificações
![image](https://github.com/user-attachments/assets/f5143d78-9976-4f32-9fda-a42efb2921b1)

### Modo de emergência
![image](https://github.com/user-attachments/assets/a761c698-b18c-43f1-a40b-de3218de8f4a)

### Controle Parental
![image](https://github.com/user-attachments/assets/4ec45377-55ef-49d1-9f72-d184e03c2a00)

## Detalhamento das tarefas do processo
![image](https://github.com/user-attachments/assets/7f755d45-dad9-49d3-a3a1-2cdebf3fbec2)
![image](https://github.com/user-attachments/assets/be0c06f8-ac25-4286-87c6-dcaf3f3cee7d)
![image](https://github.com/user-attachments/assets/9cea62fe-6dfe-473b-baf2-85db90b5a83b)
![image](https://github.com/user-attachments/assets/ddede690-c8a5-448b-9df4-6f6031350b61)
![image](https://github.com/user-attachments/assets/05c67bc6-ccb0-4e1c-bd6e-6457e666ef0b)
![image](https://github.com/user-attachments/assets/b0fd0857-9ba6-43c9-be7f-5171dcebde93)
![image](https://github.com/user-attachments/assets/f4d2c848-9b47-435e-901a-cc7c6d43214d)
![image](https://github.com/user-attachments/assets/552f7276-0b50-4ffb-a096-72968f4a251c)
![image](https://github.com/user-attachments/assets/0f882050-9d85-48bb-b87f-742618ad9f93)
![image](https://github.com/user-attachments/assets/4a303bd3-48f7-4915-8cf6-24c2fc1c2a0c)
![image](https://github.com/user-attachments/assets/00b258cf-7bf2-47a8-9a4e-a7f962bcf169)
![image](https://github.com/user-attachments/assets/d17d436e-0f75-4b04-9a33-64cae6fffb53)


## Diagrama de Casos de Uso
![image](https://github.com/user-attachments/assets/aa775fe8-e846-4699-a925-8e9108e2d7a3)

## Especificação dos Casos de Uso
### Bloquear Aplicativos
![image](https://github.com/user-attachments/assets/ac4dcf67-d522-4cba-b136-b26a7dab4194)

### Limitar Aplicativos
![image](https://github.com/user-attachments/assets/a82edf1d-122b-4ed6-a3b8-e7681d37cccc)

### Visualizar Relatórios de Uso
![image](https://github.com/user-attachments/assets/2090d699-e66b-4fe5-81d3-01afbf09ab40)

### Registrar Administrador
![image](https://github.com/user-attachments/assets/d18728aa-ac36-4572-bbea-b2072b09ac5e)

### Ativar Modo de Emergência
![image](https://github.com/user-attachments/assets/fc6e46b0-7d68-46cf-bffa-a220a61e7cf8)

### Configurar Controle Parental
![image](https://github.com/user-attachments/assets/707379f4-125b-4ec5-ac25-7758475e927e)

## Especificação das Regras de negócios
### RN01 — Bloqueio de Aplicativos
- Usuário só pode bloquear aplicativos instalados e detectados no dispositivo.

### RN02 — Limitador de Aplicativos
- Usuário só pode limitar aplicativos instalados e detectados no dispositivo.
- Tempo de uso deve ser configurado por aplicativo.
- Ao atingir o limite de tempo, o aplicativo é automaticamente bloqueado.

### RN03 — Geração de Relatórios de Uso
- Relatórios devem conter informações diárias, semanais e mensais.
- Devem ser exportáveis em formato PDF ou visualizados diretamente no aplicativo.

### RN04 — Envio de Alertas
- Alertas devem ser enviados quando o tempo de uso estiver próximo do limite, ou quando houver tentativa de acessar aplicativos bloqueados.
- Usuário pode configurar o tipo e frequência dos alertas.

### RN05 — Modo de Emergência
- Modo de emergência permite o uso irrestrito de todos os aplicativos do celular, ignorando bloqueios e limites temporários.

### RN06 — Controle Parental
- Apenas usuários com perfil de administrador podem configurar o controle parental.
- As configurações parentais não podem ser alteradas sem autenticação.

## Especificação de Requisitos não funcionais
### RNF1 — Compatibilidade entre Plataformas
- O sistema deve funcionar corretamente em diferentes sistemas operacionais e dispositivos (Android, iOS, Web).
### RNF2 — Acessibilidade para Todos os Usuários
- A interface deve ser acessível para pessoas com deficiência, incluindo suporte a leitores de tela, alto contraste e navegação por teclado.### RNF3 — Suporte Multilíngue
- O sistema deve permitir a escolha do idioma, oferecendo tradução completa da interface e mensagens para diferentes idiomas.

# Fase de Análise

## Identificação de Operações candidatas

| Operações candidatas  | Modelo TO BE | Casos de uso |
| ------------- | ------------- | ------------- |
| Mostrar tela de bloqueio de apps | Selecionar botão de bloquear aplicativos  | Bloquear aplicativo(s)  |
| Listar apps disponíveis para bloqueio  | Identificar aplicativos que podem ser bloqueados  | Bloquear aplicativo(s)  |
| Salvar escolha dos apps selecionados para bloqueio  | Selecionar o aplicativo a ser bloqueado   | Bloquear aplicativo(s)  |
| Salvar o tempo de bloqueio  | Definir o tempo de bloqueio do aplicativo  | Bloquear aplicativo(s)  |
| Bloquear o app  | Bloquear o aplicativo selecionado  | Bloquear aplicativo(s)  |
| Mostrar tela de limitação de apps  | Selecionar botão de limitar aplicativos  | Limitar aplicativo(s)  |
| Listar apps disponíveis para limitação  | Identificar aplicativos que podem ser limitados  | Limitar aplicativo(s)  |
| Salvar escolha dos apps selecionados para limitação  | Selecionar o aplicativo a ser limitados  | Limitar aplicativo(s)  |
| Salvar tempo de uso diário do app  | Definir um tempo de uso diário do aplicativo  | Limitar aplicativo(s)  |
| Limitar o app  | Limitar o aplicativo selecionado  | Limitar aplicativo(s)  |
| Mostrar tela de relatórios de uso  | Selecionar a opção de visualizar relatórios  | Visualizar Relatórios de Uso  |
| Listar apps que já foram usados  | Identificar os aplicativos que já foram usados  | Visualizar Relatórios de Uso  |
| Buscar dados de tempo de uso dos apps listados  | Calcular tempo de uso dos aplicativos  | Visualizar Relatórios de Uso  |
| Disponibilizar e enviar relatórios ao usuário na aba destinada  | Receber relatórios  | Visualizar Relatórios de Uso  |
| Calcular tempo de uso do app limitado em tempo real  | Exceder o uso de um aplicativo  |   |
| Enviar comando ao SO do celular para gerar alerta  | Enviar um alerta ao usuário  |   |
| Enviar comando para ativar modo de emergência  | Selecionar modo de emergência  | Ativar modo de emergência  |
| Desativar todas as restrições configuradas no Phonout  | Desbloquear todos os aplicativos limitados  | Ativar modo de emergência  |
| Mostrar campo para criar a senha  | Criar uma senha para controle parental  | Ativar modo de controle parental  |
| Salvar senha do admin  | Salvar a senha para o controle parental  | Ativar modo de controle parental  |
| Salvar escolha dos apps selecionados pelo admin  | Selecionar aplicativos que deseja bloquear  | Ativar modo de controle parental  |
| Bloquear aplicativos com senha de admin  | Bloquear aplicativo desejado com senha de controle parental | Ativar modo de controle parental  |

## Agrupamento de operações candidatas

| Bloquear Aplicativo(s)                          |
|-------------------------------------------------|
| + Mostrar tela de bloqueio de apps              |
| + Listar apps disponíveis para bloqueio         |
| + Salvar escolha dos apps selecionados para bloqueio  |
| + Salvar o tempo de bloqueio                    |
| + Bloquear o app                                |

| Limitar Aplicativo(s)                           |
|-------------------------------------------------|
| + Mostrar tela de limitação de apps             |
| + Listar apps disponíveis para limitação        |
| + Salvar escolha dos apps selecionados para limitação  |
| + Salvar tempo de uso diário do app             |
| + Limitar o app                                 |

| Visualizar Relatórios de Uso                    |
|-------------------------------------------------|
| + Mostrar tela de relatórios de uso             |
| + Listar apps que já foram usados               |
| + Buscar dados de tempo de uso dos apps listados|
| + Disponibilizar e enviar relatórios ao usuário na aba destinada |

| Notificar tempo de uso de app                     |
|-------------------------------------------------|
| + Calcular tempo de uso do app limitado em tempo real |
| + Enviar comando ao SO do celular para gerar alerta      |

| Ativar Modo de Emergência                       |
|-------------------------------------------------|
| + Enviar comando para ativar modo de emergência |
| + Desativar todas as restrições configuradas no Phonout |

| Ativar Modo de Controle Parental                |
|-------------------------------------------------|
| + Mostrar campo para criar a senha              |
| + Salvar senha do admin                         |
| + Salvar escolha dos apps selecionados pelo admin |
| + Bloquear aplicativos com senha de admin       |

## Camadas de Serviços
![image](https://github.com/user-attachments/assets/41cb5e40-68a9-4eb0-afe5-bc9b4818b489)

## Análise de Gaps

| Serviço Candidato                | Operação Candidata          | Cenário de Reuso    |
|----------------------------------|-----------------------------|---------------------|
| Bloquear Aplicativo(s)           | Mostrar tela de bloqueio de apps      | Operação realizada por um serviço.   |
| Bloquear Aplicativo(s)           | Listar apps disponíveis para bloqueio   | Operação realizada por um serviço.   |
| Bloquear Aplicativo(s)           | Salvar escolha dos apps selecionados para bloqueio   | Operação realizada parcialmente por um serviço.    |
| Bloquear Aplicativo(s)           | Salvar o tempo de bloqueio | Operação realizada por um serviço.  |
| Bloquear Aplicativo(s)           | Bloquear o app       | Operação não existente.   |
| Limitar Aplicativo(s)            | Mostrar tela de limitação de apps         | Operação realizada por um serviço.|
| Limitar Aplicativo(s)            | Listar apps disponíveis para limitação  | Operação realizada por um serviço.    |
| Limitar Aplicativo(s)            | Salvar escolha dos apps selecionados para limitação | Operação realizada parcialmente por um serviço. |
| Limitar Aplicativo(s)            | Salvar tempo de uso diário do app   | Operação não existente.   |
| Limitar Aplicativo(s)            | Limitar o app | Operação não existente.     |
| Visualizar Relatórios de Uso     | Mostrar tela de relatórios de uso  | Operação realizada por um serviço.   |
| Visualizar Relatórios de Uso     | Listar apps que já foram usados  | Operação realizada por um serviço.  |
| Visualizar Relatórios de Uso     | Buscar dados de tempo de uso dos apps listados | Operação realizada por um serviço.   |
| Visualizar Relatórios de Uso     | Disponibilizar e enviar relatórios ao usuário na aba destinada | Operação realizada por um serviço.  |
| Notificar tempo de uso de app    | Calcular tempo de uso do app limitado em tempo real    | Operação realizada por um serviço.      |
| Notificar tempo de uso de app    | Enviar comando ao SO do celular para gerar alerta      | Operação não existente.    |
| Ativar Modo de Emergência        | Enviar comando para ativar modo de emergência      | Operação não existente.      |
| Ativar Modo de Emergência        | Desativar todas as restrições configuradas no Phonout   | Operação não existente.   |
| Ativar Modo de Controle Parental | Mostrar campo para criar a senha    | Operação não existente.  |
| Ativar Modo de Controle Parental | Salvar senha do admin           | Operação não existente.    |
| Ativar Modo de Controle Parental | Salvar escolha dos apps selecionados pelo admin     | Operação realizada por um serviço.   |
| Ativar Modo de Controle Parental | Bloquear aplicativos com senha de admin  | Operação não existente.    |

