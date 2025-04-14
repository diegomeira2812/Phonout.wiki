# Histórias de usuário, Critérios de aceitação e Priorização das Histórias de Usuário
### HV01:
- Como usuário, quero bloquear os aplicativos do meu celular, para evitar o uso excessivo de certos apps. 
- Dado: Que o usuário seja identificado como usuário.
- Quando: Um usuário sinta a necessidade de bloquear o uso de certos apps.
- Então: O usuário bloqueia o aplicativo desejado.

CRITÉRIO DE ACEITAÇÃO:

- O usuário precisa permitir que o Phonout possa ter acesso a aplicativos instalados no celular.
- O usuário deve conseguir selecionar o aplicativo que deseja bloquear na interface do Phonout.
- O usuário deve ser capaz de aplicar o bloqueio, confirmando a ação.
- O aplicativo bloqueado deve ser inacessível até que o desbloqueio seja realizado.
- O bloqueio deve ser persistente, ou seja, o app permanece bloqueado até que o usuário decida desbloqueá-lo.
- O sistema deve exibir uma confirmação visual ou notificação informando que o bloqueio foi realizado com sucesso.

PRIORIDADE: Alta

### HV02:
- Como usuário, quero limitar o tempo de uso dos aplicativos do meu celular, para evitar o uso excessivo de certos apps. 
- Dado: Que o usuário seja identificado como usuário.
- Quando: Um usuário sinta a necessidade de limitar o tempo de uso de certos apps.
- Então: O usuário limita o tempo de uso do aplicativo desejado.

CRITÉRIOS DE ACEITAÇÃO:

- O usuário precisa permitir que o Phonout possa ter acesso a aplicativos instalados no celular
- O usuário deve conseguir selecionar o aplicativo que deseja limitar o tempo de uso na interface do Phonout.
- O usuário deve ser capaz de definir um limite de tempo específico para cada aplicativo.
- O sistema deve alertar o usuário quando estiver se aproximando do limite de tempo.
- O sistema deve bloquear o aplicativo automaticamente assim que o limite de tempo for atingido.
- O usuário deve ser capaz de visualizar o tempo restante para o limite em uma interface de fácil acesso.
- O limite de tempo deve ser ajustável a qualquer momento pelo usuário.

PRIORIDADE: Alta

### HV03:
- Como usuário, quero visualizar os relatórios de uso dos aplicativos do meu celular, para acompanhar o tempo que estou passando em cada aplicativo (tempo de uso). 
- Dado: Que o usuário use o aplicativo para ter o relatório.
- Quando: Um usuário sinta a necessidade de visualizar seu desempenho (autocontrole).
- Então: O usuário usa o aplicativo, assim cria os dados para o relatório.

CRITÉRIOS DE ACEITAÇÃO:

- O Phonout precisa registrar o tempo que usuário gastou usando os aplicativos.
- O Phonout  deve gerar relatórios detalhados sobre o tempo gasto em cada aplicativo.
- O usuário deve conseguir visualizar os relatórios de uso de forma gráfica e compreensível (como gráficos ou tabelas).
- O relatório deve incluir dados de uso por dia, semana e mês.
- O usuário deve ter a opção de filtrar os relatórios por aplicativo ou período de tempo.
- O sistema deve garantir a precisão dos dados de tempo registrados.

PRIORIDADE: Média

### HV04:
- Como usuário, quero receber notificações, para me alertar caso o limite imposto de uso seja excedido.
- Dado: Que o usuário exceda o uso de um aplicativo.
- Quando: Um usuário exceda o limite imposto de uso.
- Então: O usuário recebe notificações de alerta.

CRITÉRIOS DE ACEITAÇÃO:

- O Phonout manda a notificação para o sistema do celular.
- O sistema deve enviar uma notificação ao usuário quando o tempo de uso de um aplicativo atingir o limite.
- A notificação deve ser clara, indicando qual aplicativo foi bloqueado e o tempo utilizado.
- O usuário deve poder desativar as notificações, se desejado.
- A notificação deve ser recebida mesmo que o Phonout esteja em segundo plano ou fechado.

PRIORIDADE: Média

### HV05:
- Como pais, queremos o controle parental do aplicativo através de senha, para poder controlar o uso dos aplicativos do celular do meu filho.
- Dado: Que os pais queiram limitar o uso dos aplicativos dos seus filhos.
- Quando: Os pais sentirem a necessidade de limitar os aplicativos dos seus filhos.
- Então: Os pais limitam o tempo de uso do aplicativo desejado dos seus filhos.

CRITÉRIOS DE ACEITAÇÃO:

- O usuário deve definir quem é o administrador (parente) do seu celular a partir de um compartilhamento parental (por QR Code), para ter controle do Phonout do usuário (filho).
- Os pais devem ser capazes de definir uma senha para acessar a configuração de controle parental.
- Os pais devem ser capazes de bloquear ou limitar o uso de aplicativos no dispositivo do filho.
- O sistema deve solicitar a senha toda vez que os pais tentarem alterar as configurações de controle parental.
- O sistema deve garantir que o controle parental seja efetivo mesmo que a criança tente burlar as configurações.
- O sistema deve oferecer a opção de "bloqueio temporário", permitindo que o controle parental seja desativado por um tempo limitado.

PRIORIDADE: Alta

### HV06:
- Como usuário, quero um modo de emergência, para caso necessite usar um aplicativo sem os seus limites impostos.
- Dado: Que o usuário esteja limitado/bloqueado.
- Quando: Um usuário tenha a necessidade de liberar um aplicativo.
- Então: O usuário aperta o botão de emergência, assim liberando o uso dos aplicativos bloqueados/limitados.

CRITÉRIOS DE ACEITAÇÃO:

- O usuário deve poder ativar o "modo de emergência" a qualquer momento para liberar o acesso aos aplicativos bloqueados.
- O botão de emergência deve ser de fácil acesso, mas protegido para não ser ativado acidentalmente.
- O uso do modo de emergência deve ser registrado e informado ao usuário.

PRIORIDADE: Baixa
