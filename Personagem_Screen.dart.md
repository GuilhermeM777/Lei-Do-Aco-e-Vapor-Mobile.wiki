# Personagem_Screen.Dart
Aqui estará armazenado o desenvolvimento da tela de personagens

![image](https://github.com/user-attachments/assets/7d3a85e4-f678-45c8-9cdb-c64ab217479c)


Essa classe serve como base para personagens.
 - Possui três propriedades:
   - image: Caminho para a imagem do personagem.
   - name: Nome do personagem.
   - description: Descrição do personagem

***

![image](https://github.com/user-attachments/assets/856732c8-0aa8-4193-9635-1a38c09cf942)

Extende a classe base PersonagemBase, permitindo reutilizar as propriedades e adicionar comportamento no futuro, se necessário.

***

![image](https://github.com/user-attachments/assets/3afbb48b-7511-4ab4-b945-6d6d070e2d4d)

Cria uma lista com os personagens que aparecerão na tela. Cada personagem é instanciado com imagem, nome e descrição.

***

![image](https://github.com/user-attachments/assets/4e3ba4f7-329a-4342-8bd3-e5a29d8e51f4)

- Scaffold: Proporciona a estrutura básica da tela.
- Container:
  - Possui um fundo personalizado usando a imagem imagens/fundo.png.
  - fit: BoxFit.cover ajusta a imagem para preencher o fundo completamente.
- SingleChildScrollView:
  - Permite que o conteúdo seja rolado caso exceda o tamanho da tela.
- Column:
  - Organiza os widgets verticalmente.

***

![image](https://github.com/user-attachments/assets/83942b7b-abe9-4ecb-8dbe-6b54f9722774)

- CarouselSlider: Mostra os personagens em um slider horizontal.
- CarouselOptions:
  - height: 600.0: Define a altura do slider.
  - enlargeCenterPage: true: Destaca o item central.
  - autoPlay: true: Ativa o deslize automático.
  - autoPlayInterval: Intervalo de 3 segundos entre transições.
  - viewportFraction: 0.8: Mostra 80% da largura do item na tela.

***

![image](https://github.com/user-attachments/assets/ac8bd216-7370-4466-8ee5-87436d20db07)
![image](https://github.com/user-attachments/assets/cf06ec74-72c7-457a-b4e4-3f1ea2c2d818)

- Container:
   - Define um fundo escuro semitransparente.
   - Adiciona bordas arredondadas e uma borda dourada.
- Imagem:
   - A imagem do personagem é carregada com Image.asset e ajustada para caber dentro de 200x200.
- Nome e Descrição:
   - Text exibe o nome e a descrição do personagem, com estilos personalizados.

***

![image](https://github.com/user-attachments/assets/de83c048-8886-4086-a6f3-1f08bf7862b4)

- ElevatedButton:
  - Navega de volta para a tela anterior usando Navigator.pop.
- Estilo:
  - Botão marrom com texto dourado.
  - Bordas arredondadas e espaçamento interno.
***