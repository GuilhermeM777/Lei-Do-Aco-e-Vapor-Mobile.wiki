# Dicas_Screen.Dart
Aqui estará armazenado o desenvolvimento da tela de dicas.

***

![image](https://github.com/user-attachments/assets/5f23940e-8d8c-4542-a3df-86c45dcece12)
![image](https://github.com/user-attachments/assets/46e4727a-7f34-41d1-a48a-562ae826a512)
![image](https://github.com/user-attachments/assets/ca341616-d0be-43ae-ba54-ca1025dc0a23)
![image](https://github.com/user-attachments/assets/3061e455-9a9c-41af-9f4c-fa31505f6d05)

***

![image](https://github.com/user-attachments/assets/6ffeb605-12a1-458e-a23a-cc648af3a77f)

- Usa um Scaffold, que é o esqueleto básico para telas em Flutter.
- O corpo da tela é composto pelo widget DicaContent, que contém todo o conteúdo detalhado.

***

![image](https://github.com/user-attachments/assets/14f2a4ea-4afb-4851-8062-3f153c818468)

- Container com imagem de fundo:
  - Aplica um fundo estilizado com a imagem imagens/fundo.png.
  - Usa BoxFit.cover para ajustar a imagem ao tamanho da tela.

- SingleChildScrollView:
  - Permite que o conteúdo seja rolável, útil caso as dicas excedam o tamanho da tela.
- Padding e Column:
  - Adiciona espaçamento interno com padding.
  - Usa Column para organizar o conteúdo verticalmente.

- Widgets organizados:
  - Títulos estilizados (um para cada fase).
  - Listas de dicas (agrupadas por fase).
  - Botão para voltar ao menu.

***

![image](https://github.com/user-attachments/assets/e7cc3ca4-9c01-450e-9e52-4b717b75e567)

- Exibe o título de cada fase.
- Usa um Container com:
   - Fundo preto semitransparente.
   - Bordas arredondadas com contorno dourado.

- Aplica um texto estilizado com:
   - Fonte grande (36).
   - Negrito e cor dourada.
   - Alinhamento centralizado.

***

![image](https://github.com/user-attachments/assets/c4a09a93-a7b1-43d4-add8-c36add453348)


Lista de Dicas:
   - Recebe uma lista de strings (List<String> dicas).
   - Usa map para transformar cada dica em um widget Text.

Estilo da Lista:
- Envolve o texto em um Container com:
   - Fundo preto semitransparente.
   - Bordas arredondadas e douradas.
   - Padding interno.
- Cada dica:
   - Possui espaçamento inferior (Padding com bottom: 10.0).
   - É estilizada com texto dourado e tamanho moderado (16).

Textos alinhados:
- Alinhamento justificado para melhor legibilidade

***

![image](https://github.com/user-attachments/assets/c1f222e3-1349-42e7-ba18-aec940b83a9c)

- Botão Estilizado:
  - Fundo marrom e texto dourado.
  - Bordas arredondadas e padding interno.
  - Texto grande (18) e negrito.
- Funcionalidade:
  - Usa Navigator.pop(context) para voltar à tela anterior.
***