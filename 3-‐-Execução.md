## Modelo As Is

### Minimalist Phone
![image](https://github.com/user-attachments/assets/35807881-e596-493a-ab2a-f0d985ba1046)

Problemas:
* Necessário pagar mensalidade;
* Não há recursos de controle parental;
* Não há opção de mostrar relatórios de uso.


### Light Phone
![image](https://github.com/user-attachments/assets/fd24fbed-b724-45fb-a467-5e649a9d4082)

Problemas:
* Necessário adquirir o celular;
* Dificuldade de acesso para compra;
* Preço elevado;
* Não há recursos de controle parental;
* Não há opção de mostrar relatórios de uso.

## Modelo To Be

### Bloqueio de Aplicativos
![image](https://github.com/user-attachments/assets/2946b74a-19c5-4346-b95a-ea98de08e92a)

### Detalhamento das tarefas do processo de Bloquear Aplicativo(s)
| Nome: | Selecionar o botão de bloquear aplicativos |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O usuário clica no botão de bloquear aplicativos afim de bloquear o uso de um aplicativo escolhido |
| Dados de saída: |  |

| Nome: | Identificar aplicativos que podem ser bloqueados |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O Phonout lista todos os aplicativos que ele identificar no celular que são passíveis ao bloqueio |
| Dados de saída: | Lista de aplicativos identificados |

| Nome: | Selecionar o aplicativo a ser bloqueado |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos identificados |
| Detalhamento: | O usuário seleciona, da lista de aplicativos identificados, aqueles aplicativos que deseja bloquear seu uso |
| Dados de saída: | Lista de aplicativos escolhidos para serem bloqueados |

| Nome: | Definir o tempo de bloqueio do aplicativo |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos escolhidos para serem bloqueados |
| Detalhamento: | O usuário define um tempo que desejar para bloquear aqueles aplicativos escolhidos |
| Dados de saída: | Lista de aplicativos escolhidos para serem bloqueados e seu tempo de bloqueio |

| Nome: | Bloquear o aplicativo selecionado |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos escolhidos para serem bloqueados e seu tempo de bloqueio |
| Detalhamento: | Após usuário escolher os aplicativos que deseja bloquear e definir o tempo de bloqueio, o Phonout os bloqueia |
| Dados de saída: | Aplicativos bloqueados conforme configuração do usuário |

### Limitador de Aplicativos
![image](https://github.com/user-attachments/assets/94121a9e-fefb-4099-9ed1-588e8a13435d)

### Detalhamento das tarefas do processo de Limitar Aplicativo(s)
| Nome: | Selecionar o botão de limitar aplicativos |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O usuário clica no botão de limitar aplicativos afim de impor um limite diário de uso desses aplicativos |
| Dados de saída: |  |

| Nome: | Identificar os aplicativos que podem ser limitados |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O Phonout lista todos os aplicativos que ele identificar no celular que são passíveis ao limite |
| Dados de saída: | Lista de aplicativos identificados |

| Nome: | Selecionar o aplicativo a ser limitado |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos identificados |
| Detalhamento: | O usuário seleciona, da lista de aplicativos identificados, aqueles aplicativos que deseja limitar seu uso diário |
| Dados de saída: | Lista de aplicativos escolhidos para serem limitados |

| Nome: | Definir um tempo de uso diário do aplicativo |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos escolhidos para serem limitados |
| Detalhamento: | O usuário define um tempo de uso diário que desejar para limitar os aplicativos escolhidos |
| Dados de saída: | Lista de aplicativos escolhidos para serem limitados e seu tempo de uso diário |

| Nome: | Limitar o aplicativo selecionado |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos escolhidos para serem limitados e seu tempo de uso diário |
| Detalhamento: | Após usuário escolher os aplicativos que deseja limitar e definir o tempo de uso diário, o Phonout os limita |
| Dados de saída: | Aplicativos limitados conforme configuração do usuário |

### Relatórios de Uso
![image](https://github.com/user-attachments/assets/fcc5940d-87da-40eb-b6eb-97178ed47c88)

### Detalhamento das tarefas do processo de Visualizar Relatórios de Uso
| Nome: | Selecionar a opção de visualizar relatórios |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O usuário clica na opção de visualizar relatórios e o direciona a aba de relatórios de uso |
| Dados de saída: | Aba de relatórios de uso |

| Nome: | Identificar os aplicativos que já foram usados |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos identificados |
| Detalhamento: | O Phonout busca a lista de aplicativos identificados para obter os dados de uso de cada aplicativo dessa lista |
| Dados de saída: | Lista de aplicativos identificados e seus dados |

| Nome: | Calcular o tempo de uso dos aplicativos |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos identificados e seus dados |
| Detalhamento: | O Phonout, com os dados de uso de cada aplicativo identificado, calcula o tempo de uso de cada aplicativo para futuras análises |
| Dados de saída: | Cálculos de tempo de uso de cada aplicativo |

| Nome: | Gerar gráficos com dados de tempo de uso |
| ------------- | ------------- |
| Dados de entrada: | Cálculos de tempo de uso de cada aplicativo |
| Detalhamento: | O Phonout, com os cálculos de tempo de uso de cada aplicativo, gera gráficos para melhor visualização desses dados para o usuário, e assim gerando o relatório de uso |
| Dados de saída: | Relatórios de uso com gráficos gerados |

| Nome: | Receber relatórios |
| ------------- | ------------- |
| Dados de entrada: | Relatórios de uso com gráficos gerados |
| Detalhamento: | O Phonout mostra os relatórios criados na aba de relatórios de uso, possibilitando ao usuário visualizar |
| Dados de saída: |  |

### Alertas e Notificações
![image](https://github.com/user-attachments/assets/f5143d78-9976-4f32-9fda-a42efb2921b1)

### Detalhamento das tarefas do processo dos Alertas e Notificações
| Nome: | Exceder o uso de um aplicativo |
| ------------- | ------------- |
| Dados de entrada: | Dados de tempo de uso dos aplicativos |
| Detalhamento: | O usuário recebe uma notificação caso seu tempo de uso diário de certo aplicativo limitado expirar |
| Dados de saída: | Sinal de alerta (boolean) |

| Nome: | Enviar um alerta ao usuário |
| ------------- | ------------- |
| Dados de entrada: | Sinal de alerta (boolean) |
| Detalhamento: | O Phonout recebe um sinal de alerta booleano que manda um comando ao SO do celular, que envia uma notificação ao usuário |
| Dados de saída: | Notificação de tempo uso diário expirado |

| Nome: | Receber notificação |
| ------------- | ------------- |
| Dados de entrada: | Notificalão de tempo de uso diário expirado |
| Detalhamento: | O usuário recebe a notificação do SO, o informando que seu tempo de uso diário de certo aplicativo foi expirado |
| Dados de saída: |  |

### Modo de emergência
![image](https://github.com/user-attachments/assets/a761c698-b18c-43f1-a40b-de3218de8f4a)

### Detalhamento das tarefas do processo do Modo de emergência
| Nome: | Selecionar modo de emergência |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O usuário seleciona o botão de modo de emergência caso sinta a necessidade, enviando um sinal de emergência ao Phonout |
| Dados de saída: | Sinal de emergência (boolean) |

| Nome: | Desbloquear todos os aplicativos limitados |
| ------------- | ------------- |
| Dados de entrada: | Sinal de emergência (boolean) |
| Detalhamento: | O Phontou recebe o sinal de emergência, desbloqueando todos os aplicativos que possuem qualquer tipo de limitação e só os bloqueando novamente caso o modo de emergência seja desligado |
| Dados de saída: | Desbloqueio de todos os aplicativos limitados |

| Nome: | Acessar todos os aplicativos |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O usuário tem acesso a todos os aplicativos do celular, ignorando os limites e bloqueios |
| Dados de saída: |  |

### Controle Parental
![image](https://github.com/user-attachments/assets/4ec45377-55ef-49d1-9f72-d184e03c2a00)

### Detalhamento das tarefas do processo do Controle Parental
| Nome: | Criar uma senha para controle parental |
| ------------- | ------------- |
| Dados de entrada: |  |
| Detalhamento: | O admin (pais) do controle parental define uma senha para barrar as configurações do Phonout ao usuário filho |
| Dados de saída: | Senha do controle parental |

| Nome: | Salvar a senha para o controle parental |
| ------------- | ------------- |
| Dados de entrada: | Senha do controle parental |
| Detalhamento: | O Phonout recebe a senha criada pelo admin e salva no celular do usuário |
| Dados de saída: | Senha registrada |

| Nome: | Selecionar aplicativos que deseja bloquear |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos identificados |
| Detalhamento: | O admin seleciona os aplicativos da lista de aplicativos identificados que deseja impor um limite ou bloqueio, configurando conforme desejar |
| Dados de saída: | Lista de aplicativos escolhidos para serem bloqueados |

| Nome: | Bloquear aplicativo desejado com senha de controle parental |
| ------------- | ------------- |
| Dados de entrada: | Lista de aplicativos escolhidos para serem bloqueados |
| Detalhamento: | O admin bloqueia o uso dos aplicativos desejados, impossibilitando do usuário filho acessar os aplicativos e as configurações do controle parental sem a senha do admin |
| Dados de saída: | Aplicativos bloqueados pelo controle parental |

## Diagrama de Casos de Uso
![DiagramaUC_v3](https://github.com/user-attachments/assets/8d744917-a534-47be-ae47-5878e70ff81a)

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

![camadasdeservphont](https://github.com/user-attachments/assets/e0060a2b-bb41-4a8e-a96b-7c9668d98317)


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

