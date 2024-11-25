# Menu.Dart
Aqui estará presente o desenvolvimento da tela Menu.Dart

![image](https://github.com/user-attachments/assets/d8d85b07-1879-4252-ac72-70f7f3896714)
![image](https://github.com/user-attachments/assets/4b1bd9e4-750a-4086-8430-0b4a2b8314e7)
![image](https://github.com/user-attachments/assets/2fa6601b-d9f2-408e-9464-b61de48f95ac)
![image](https://github.com/user-attachments/assets/04d1338d-df4e-4a9d-8302-59cbdd579624)
![image](https://github.com/user-attachments/assets/b9afcf6e-f182-4cfb-8c12-2a8605c0e608)

***

![image](https://github.com/user-attachments/assets/7db08cd1-54d2-4656-84d1-b3b964977bed)

O fundo da tela é configurado com um Container que tem uma decoração (BoxDecoration):
  -A imagem de fundo vem do arquivo imagens/fundo.png.
  - fit: BoxFit.cover ajusta a imagem para preencher toda a tela, mantendo as proporções.

***

![image](https://github.com/user-attachments/assets/376007c4-15a3-4de7-beb1-c2afe7f96b99)

- Positioned posiciona o logo no canto superior esquerdo:
  - top: -25.0: Move a imagem para cima.
  - left: 10.0: Alinha à esquerda com margem.
- Image.asset:
  - Carrega a imagem do arquivo imagens/Logo.png.
  - height: 200: Define uma altura fixa para o logo.
  - errorBuilder: Exibe um ícone de erro caso a imagem não seja carregada.

***

![image](https://github.com/user-attachments/assets/527e12a5-71d8-4265-85a4-82db3e603375)

- Center:
   - Centraliza o conteúdo da Column.
- Column:
   - Organiza os widgets verticalmente:
   - SizedBox(height: 180.0): Adiciona espaço acima do título.
- Text:
   - Mostra o título "Lei do Aço e Vapor".
   - Usa uma fonte grande (fontSize: 32.0) e negrito.
   - A cor é configurada como um cinza escuro semitransparente (Color(0x7b000000)).

***

![image](https://github.com/user-attachments/assets/d0649e44-8b18-401a-b7e9-75e5c7e2ed99)
- Positioned:
  - Posiciona os botões no rodapé da tela (bottom: 140.0).
- Column:
  - Organiza os botões verticalmente com espaçamento entre eles (SizedBox(height: 20.0)).

Cada botão é criado usando o método _buildMenuButton.

***

![image](https://github.com/user-attachments/assets/ac761d29-8dcd-45db-a5ca-d8324209d07e)


- Parâmetros:
  - context: Necessário para navegação.
  - text: Texto exibido no botão.
  - route: Nome da rota para onde o botão levará.
- Ação (onPressed):
  - Usa o Navigator.pushNamed para navegar para a rota especificada (route).

- Estilo do Botão:
  - backgroundColor: Fundo marrom.
  - foregroundColor: Texto e ícone âmbar.
  - shape: Bordas arredondadas.
  - padding: Espaçamento interno.
  - textStyle: Fonte grande e negrito.
- Ícone:
  - Usa Icons.stars para exibir uma estrela ao lado do texto.
***