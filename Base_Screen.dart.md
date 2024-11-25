# Base_Screen.Dart
Aqui ficará o desenvolvimento da tela Base usado em algumas outras telas.

![image](https://github.com/user-attachments/assets/8f9d253b-b131-4209-a6c8-959833e322b6)
![image](https://github.com/user-attachments/assets/77394791-273e-44e3-9861-fbb4dc8ec88d)
![image](https://github.com/user-attachments/assets/1af2cade-7d04-442c-affb-e29943188b6e)

![image](https://github.com/user-attachments/assets/c779b35f-8fb9-4413-a8b4-439310a4ae81)

***

![image](https://github.com/user-attachments/assets/4b75aa75-5f1d-4423-8642-0593c8d252f4)


- abstract: A classe é abstrata porque ela não deve ser instanciada diretamente. Em vez disso, outras telas podem herdar dela e fornecer o content específico.
- Herança de StatelessWidget:
  - A classe é um widget sem estado (não muda durante o uso).
- Propriedades:
  - title: O título da tela, exibido no topo.
  - content: Um widget que representa o conteúdo específico da tela (definido pelas subclasses).

***

![image](https://github.com/user-attachments/assets/346bae01-ab1b-4d53-a9fd-add356fd08e8)

- Scaffold: Fornece a estrutura básica para a tela.
- Container:
  - Adiciona um fundo personalizado usando uma imagem (imagens/fundo.png).
  - Usa padding para espaçamento interno.
- Column:
  - Organiza os widgets verticalmente.
  - Usa mainAxisAlignment: MainAxisAlignment.center para centralizar os filhos verticalmente.

Título: Criado pelo método _buildTitle, estilizado com bordas e fundo semitransparente.

Conteúdo Principal: Definido pela propriedade content, que será passada pelas subclasses.

Botão Voltar: Criado pelo método _buildBackButton.

***

![image](https://github.com/user-attachments/assets/73b3351c-4145-4831-a606-43343fc7e9c6)

- Container:
  - Adiciona um fundo semitransparente preto.
  - Adiciona bordas arredondadas e uma borda dourada.
  - Inclui padding interno para espaçamento entre o texto e as bordas.
- Texto:
  - Exibe o título da tela com:
  - Cor dourada.
  - Tamanho grande (24).
  - Fonte em negrito.

***

![image](https://github.com/user-attachments/assets/313b8452-bf3c-4689-be32-59b746841a0b)

- Herança de BaseScreen:
  - A classe TelaDeExemplo herda da BaseScreen.
- title:
  - Define o título da tela como "Exemplo de Tela".
- content:
  - Define o conteúdo como um texto centralizado.
***