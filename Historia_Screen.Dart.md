# Historia_Screen.Dart
Aqui estará armazenada o desenvolvimento da tela de história. 
***

![image](https://github.com/user-attachments/assets/dd8be304-a9bc-4072-b390-4fbb296b7931)
![image](https://github.com/user-attachments/assets/fc2498c5-78c7-4a64-bd64-182f65c0875c)
![image](https://github.com/user-attachments/assets/763c4bda-c19c-4a5d-8044-723bca5cdca6)
![image](https://github.com/user-attachments/assets/c3e320c0-fec9-4684-a650-002abaf2df5c)
![image](https://github.com/user-attachments/assets/2f10f0f9-566b-4510-b59f-d056ef9be0d8)
![image](https://github.com/user-attachments/assets/96d93a90-649e-4fbb-ae18-1fedabea5283)
![image](https://github.com/user-attachments/assets/35529132-bb6f-4d86-b3c3-fb31f15a8528)

***

*Classe HistoriaScreen*
- É um StatefulWidget, porque a tela precisa armazenar o estado da história selecionada (selectedHistoria).
- Quando o estado muda (por exemplo, ao selecionar ou desmarcar uma história), a interface é atualizada automaticamente.

*Variáveis da Classe HistoriaScreen*
- selectedHistoria:
  - Variável do tipo String (aceita valores nulos) que armazena a história atualmente selecionada.
  - Quando for null, nenhuma história está selecionada e a lista de histórias será exibida.
- historias:
  - Lista com os nomes das histórias disponíveis para o usuário.
- historiaContent:
  - Um Map<String, String> que associa cada nome de história a seu respectivo conteúdo detalhado.

*Método build*
- Constrói a interface da tela com base no estado atual (selectedHistoria).
- Scaffold:
  - Define a estrutura básica da tela.
  - Não há barra de aplicativo (AppBar) para manter a experiência imersiva.
- Container:
  - Configura o plano de fundo da tela, usando uma imagem (fundo.png).
- Column:
- Contém dois widgets principais:
  - A lista de histórias ou o conteúdo da história selecionada.
  - Um botão para retornar ao menu principal.
  - Exibição da Lista de Histórias
  - Quando selectedHistoria é null, um ListView.builder exibe uma lista de botões para cada história.

- Cada item da lista:
  - É um Container estilizado com bordas arredondadas, cor de fundo opaca, e bordas destacadas.
  - Usa um GestureDetector para detectar cliques. Ao clicar, o estado é atualizado para exibir o conteúdo da história selecionada.

*Exibição do Conteúdo da História Selecionada*
- Quando o usuário seleciona uma história, a variável selectedHistoria recebe o nome dessa história.
- O conteúdo é exibido em um Container centralizado:
  - O título e o texto são estilizados com cores (amberAccent) e alinhamento apropriado.
  - Um botão de "Voltar às Histórias" permite desmarcar a seleção, retornando à lista inicial.

*Botão "Voltar ao Menu"*
- Sempre visível na parte inferior da tela.
- Usa o Navigator.pop para retornar à tela anterior (geralmente o menu principal).

- Estilização:
  - Fundo marrom (brown) e texto com detalhes dourados (amberAccent).
  - Bordas arredondadas para manter a estética geral.

*Comportamento Dinâmico*
- Inicialmente, a lista de histórias é exibida.
- Ao clicar em uma história, o conteúdo associado é exibido.
- O usuário pode:
  - Voltar para a lista de histórias usando o botão "Voltar às Histórias".
  - Retornar ao menu principal clicando no botão "Voltar ao Menu".
***