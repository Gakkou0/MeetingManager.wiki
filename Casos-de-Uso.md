# Casos de Uso Resumidos

### Agendar Reunião - CDU001:
* Um usuário pode agendar uma nova reunião, definir a data, hora e local (para reuniões presenciais). 
* Definir a plataforma de videoconferência (para reuniões virtuais).
* Convida participantes, incluindo membros da equipe e convidados externos, e define permissões.
* Os participantes serão notificados por e-mail quando uma nova reunião se iniciar.

### Participar de Reunião - CDU002:
* Os participantes podem ingressar em reuniões virtuais a partir de convites.
* Ou solicita-se o acesso à reunião.
* O organizador aceita a solicitação.

### Registrar Pauta - CDU003:
* O organizador da reunião inicia o registro da pauta na plataforma.
* Ele adiciona tópicos de discussão, descrições e documentos de apoio.
* Define o tempo estimado para cada tópico.
* Os participantes podem visualizar a pauta antes da reunião para preparação.
 
### Acompanhar Ações - CDU004:
* Durante a reunião, os participantes atribuem ações e responsabilidades.
* Eles definem prazos para conclusão e prioridades.
* As ações são documentadas automaticamente e podem ser acessadas após a reunião para acompanhamento.


# Casos de Uso Informais
### Compartilhamento de Tela - CDU005:
* Um participante pode compartilhar sua tela durante uma reunião virtual para apresentar slides, documentos<br> 
ou demonstrações para os demais participantes da reunião, muito usado para fazer uma apresentação com slides por<br>
exemplo.

### Votação e Enquetes - CDU006:
* O organizador pode iniciar votações e enquetes em tempo real, a fim de decidir algumas questões que deseja definir<br>
através desse meio. Também podendo coletar opiniões dos participantes, através da votação, pode-se acompanhar o número<br>
de votos em cada opção em tempo real. O término da votação ou enquete pode ser encerrada a qualquer momento ou quando<br>
os votos atingirem a quantidade total de pessoas. 

### Integração de Documentos - CDU007:
* A plataforma permite a integração com serviços de armazenamento em nuvem, como o Google Drive, para facilitar o compartilhamento<br>
e a colaboração de documentos.  

### Notificações de Reunião - CDU008:
* Os participantes recebem notificações automáticas antes das reuniões com informações sobre a agenda, os participantes e links de acesso.


# Casos de Uso Complexos
### Tradução em Tempo Real - CDU009
* **Pré-Requisitos:** O organizador habilitar a opção de tradução em tempo real na configuração da reunião.
* **Ator Principal:** Participante da reunião.
* **Interessados:** Organizador da reunião, outros participantes.
* **Garantia de Sucesso:** Tradução precisa e legível em tempo real para todos os participantes.

**Fluxo Principal:**
* O organizador da reunião ativa a opção de tradução em tempo real.
* Durante a reunião, os participantes falam em diferentes idiomas.
* A plataforma detecta automaticamente o idioma falado por cada participante.
* A plataforma utiliza um serviço de tradução em tempo real para traduzir o discurso em idiomas compreensíveis para todos.
* Os participantes veem as legendas em seu idioma preferido enquanto a conversa ocorre.

**Fluxo Alternativo:**
* Se a detecção automática do idioma ou a tradução em tempo real falhar, a plataforma fornece um recurso de alternância<br>
manual para que os participantes escolham seu idioma preferido para legendas.


### Autenticação Multifator - CDU010
* **Pré-Requisitos:** O administrador ativou a autenticação multifator como uma política de segurança.
* **Ator Principal:** Administrador da plataforma.
* **Interessados:** Organizador da reunião, participantes.
* **Garantia de Sucesso:** Fortalecimento da segurança e autenticação segura dos participantes na reunião.
**Fluxo Principal:**
* O administrador configura a política de autenticação multifator.
* Ao ingressar em uma reunião, o participante insere seu nome de usuário e senha.
* O sistema envia uma notificação ou um código de verificação para o dispositivo móvel ou e-mail do participante.
* O participante fornece o código de verificação ou clica na notificação.
* A plataforma verifica o código e concede acesso à reunião após autenticação bem-sucedida.

**Fluxo Alternativo:**
* Se o participante não puder receber a notificação ou o código de verificação, ele pode optar por receber o código<br>
por e-mail ou por meio de outras opções de autenticação multifator predefinidas.


### Relatórios de Desempenho - CDU011
* **Pré-Requisitos:** A plataforma ter a capacidade de gerar relatórios de desempenho.
* **Ator Principal:** Administrador da plataforma.
* **Interessados:** Organizador da reunião, administradores de reunião.
* **Garantia de Sucesso:** Geração de relatórios detalhados e úteis sobre o desempenho das reuniões.
**Fluxo Principal:**
* O administrador acessa o painel de administração da plataforma.
* Ele seleciona a opção "Gerar Relatório de Reunião".
* Define parâmetros, como datas, reuniões específicas ou tipos de relatórios desejados.
* A plataforma gera um relatório que inclui dados sobre participação, duração, ações registradas e feedback<br>
dos participantes.
* O administrador pode baixar, compartilhar ou apresentar os relatórios aos interessados.

**Fluxo Alternativo:**
* Se não houver dados suficientes para gerar um relatório, a plataforma fornece uma mensagem informativa e sugere<br>
ajustar os parâmetros de pesquisa.

### Reuniões Recorrentes Inteligentes - CDU012
* **Pré-Requisitos:** A funcionalidade de "Reuniões Recorrentes Inteligentes" deve estar habilitada.
* **Ator Principal:** Usuário da plataforma.
* **Interessados:** Organizador da reunião, participantes.
* **Garantia de Sucesso:** Agendamento eficiente de reuniões recorrentes com base em horários ideais.
**Fluxo Principal:**
* O usuário inicia a criação de uma reunião recorrente.
* A plataforma analisa os horários de disponibilidade da maioria dos participantes.
* Sugere datas e horários ideais com base nas preferências dos participantes.
* O usuário revisa as sugestões, faz ajustes, se necessário, e confirma o agendamento.
* As reuniões recorrentes são automaticamente agendadas com base nas escolhas do usuário.

**Fluxo Alternativo:**
* Se não houver um consenso claro entre os participantes sobre horários ideais, a plataforma fornece<br>
opções para votação e seleção de datas alternativas.