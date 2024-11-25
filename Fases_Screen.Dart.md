# Fases_Screen.Dart
Aqui estará o desenvolvimento da tela de fases. 

***

![image](https://github.com/user-attachments/assets/ab4842c6-67ec-4d63-830a-ea22d8b19f27)
![image](https://github.com/user-attachments/assets/0f392b57-0ccc-4a62-8fd4-82bc4126e5f7)
![image](https://github.com/user-attachments/assets/45db5127-cf0c-4f9e-bf7e-a8fb080432a6)
![image](https://github.com/user-attachments/assets/9ff8fe0d-a75b-40f3-ba74-35792cff4f0b)

![image](https://github.com/user-attachments/assets/bb80d287-6d77-45af-acb8-fe531a3a24a0)

***

![image](https://github.com/user-attachments/assets/9cc36c14-a566-4b33-977c-dd7184b9556c)

- Lista de Fases:
  - As fases são armazenadas em uma lista chamada fases.
  - Cada fase tem um nome que será exibido na interface.

***

![image](https://github.com/user-attachments/assets/6f0f6a72-b40d-4955-a1d7-4233c75cc27e)
![image](https://github.com/user-attachments/assets/052a905c-2ba6-4792-8c7f-51bd0558b740)

- Imagem de Fundo:
  - Usa um Container com BoxDecoration para definir um fundo com a imagem imagens/fundo.png.

- Layout:
  - Utiliza um Column para organizar os widgets verticalmente.
  - A lista de fases é criada dinamicamente dentro de um widget Expanded para ocupar o espaço disponível.

Criação Dinâmica:
  - Usa um ListView.builder para gerar widgets da lista de forma dinâmica, com base nos itens da lista fases.
  - O método itemBuilder é chamado para cada item da lista.
 
Aparência dos Itens:
- Cada fase é exibida dentro de um Container:
  - Fundo preto semitransparente.
  - Bordas arredondadas.
  - Texto centralizado estilizado (dourado e em negrito).

Interatividade:
- Usa GestureDetector para detectar cliques.
- Navega para a tela de detalhes (FaseDetalhesScreen) ao clicar em um item:
  - Passa o nome da fase como argumento (faseNome).

***

![image](https://github.com/user-attachments/assets/c3535b05-e83f-4def-ba79-f8ecff8816b6)

Aparência:
- Fundo marrom, texto dourado.
- Bordas arredondadas.
- Padding interno para ajustar o tamanho do botão.

Funcionalidade:
- Usa Navigator.pop(context) para retornar à tela anterior.

***