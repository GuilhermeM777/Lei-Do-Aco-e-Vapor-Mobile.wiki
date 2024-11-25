# Musica_Screen.Dart
Aqui estará armazenado o desenvolvimento da tela de música
***

![image](https://github.com/user-attachments/assets/cc3e426b-039f-4dc1-9e43-c9874917aae9)

![image](https://github.com/user-attachments/assets/7325a484-72cd-4c15-837c-fa10be7c7f4a)

(Mesma formatação para o resto da lista.)

![image](https://github.com/user-attachments/assets/6755c0af-6ca1-41f7-9ffa-99e1c630b45a)

![image](https://github.com/user-attachments/assets/b643678b-7fb6-4452-898b-dc4d28e63f80)

![image](https://github.com/user-attachments/assets/9e33e513-1513-407e-a3b8-099833d4359b)

![image](https://github.com/user-attachments/assets/51af2158-fafd-4909-8e5e-3fd944af0009)

![image](https://github.com/user-attachments/assets/e793b032-f8f3-49b5-9fdf-62534218d0af)

![image](https://github.com/user-attachments/assets/888af3e7-2950-4650-9eb4-349b5d1cf173)

![image](https://github.com/user-attachments/assets/31afa5b3-ca60-4b42-9fb4-36746056ea24)

![image](https://github.com/user-attachments/assets/cff51665-0717-402d-b79d-fbbaf4123f01)

![image](https://github.com/user-attachments/assets/06f5a36f-d7db-4512-88cf-5e5d87742d56)

![image](https://github.com/user-attachments/assets/3109d35e-064e-4b95-8d1e-18ad454be2a1)

***

*Classes e Estruturas*
- Classe Boss:
  - Representa os dados de cada chefe.
- Contém:
  - nome: Nome do chefe.
  - descricao: Descrição da música ou do tema.
  - imagem: Caminho da imagem associada ao chefe.
  - audioUrl: URL do áudio da música tema.
- MusicaScreen:
  - É o ponto de entrada para esta tela.
  - Usa um Scaffold para criar a estrutura básica da tela.
  - O conteúdo é renderizado pelo widget MusicaBody.
- MusicaBody:
  - É o corpo principal da tela.
  - Exibe uma lista de cards, cada um representando um chefe, usando um ListView.builder.
  - Cada card é gerado pelo widget BossCard.

*Widget Dinâmico: BossCard*
- É o widget que apresenta as informações de cada chefe e controla a reprodução do áudio.

*Propriedades e Estados*
- Estados:
  - _isPlaying: Indica se o áudio está tocando.
  - _volume: Armazena o volume atual.
  - _isControlBarVisible: Controla a visibilidade da barra de controle de áudio.

- Métodos principais:
  - _playPauseAudio: Alterna entre tocar e pausar o áudio.
  - _stopAudio: Para o áudio e oculta os controles.
  - _changeVolume: Ajusta o volume do áudio.

*Interface e Interações*
- Quando o card é clicado:
  - Exibe a barra de controle (play/pause e slider de volume).
  - Toca ou pausa o áudio do chefe correspondente.

*Botão "Voltar ao Menu"*
- É renderizado como um botão fixo no rodapé.
- Leva o usuário de volta à tela anterior com o método Navigator.pop(context).

*Estilização*
- Fundo:
  - Usa uma imagem definida em imagens/fundo.png.
- Cartões (Boss Cards):
  - Design preto translúcido com bordas arredondadas.
  - Borda destacada em amberAccent (âmbar).
- Texto e Layout:
  - Cores e fontes destacam o estilo steampunk do projeto.
- Controle de Áudio:
  - Ícone play/pause.
  - Slider para ajustar o volume com um label indicando o nível de volume.

*Funcionamento do Áudio*
- Usa o pacote audioplayers para manipular os sons.
- Configurações do áudio:
  - Define o volume inicial em 50% (_volume = 0.5).
  - Controla as ações de play, pause, stop e ajuste de volume.

*Lista de "Bosses"*
- Cada Boss inclui:
  - Buffalo Bill: Música com elementos country e acústicos.
  - Para Raio: Música eletrônica com sons que remetem à tecnologia e raios.
  - Simão e João: Tema em estilo metal, pensado para lutas intensas.
  - O Maquinista: Industrial metal, com efeitos que remetem a vapor.
  - Duque: Mistura de clássico e rock para criar um tema majestoso.
***