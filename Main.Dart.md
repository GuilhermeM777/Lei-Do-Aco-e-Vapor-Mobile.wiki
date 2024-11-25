# Main.Dart
Aqui estará o desenvolvimento da tela main. 

## Main.Dart
![image](https://github.com/user-attachments/assets/8bf12afb-39c9-46b2-ab99-de2ad6ccee1d)

***

![image](https://github.com/user-attachments/assets/bf352658-bbe9-451f-8ac9-f48b7d270167)

A função main() é o ponto de entrada para qualquer aplicativo Flutter (e em Dart, de forma geral).
O método runApp() recebe um widget e o inicializa como a raiz da árvore de widgets do aplicativo. Aqui, o widget passado é MyApp.
const MyApp() cria uma instância constante do widget MyApp. Usar o modificador const ajuda no desempenho porque permite que o Flutter otimize a reconstrução de widgets imutáveis.

***

![image](https://github.com/user-attachments/assets/0a6feea4-2180-482e-8e8a-1d4a1c98ec1b)

A classe MyApp estende StatelessWidget, o que significa que ela é imutável e não contém estado dinâmico (não muda enquanto o aplicativo está em execução).
O construtor const MyApp({Key? key}) permite criar instâncias constantes. Ele também chama o construtor da classe StatelessWidget usando super(key: key), o que é útil para identificadores únicos de widgets.

***

![image](https://github.com/user-attachments/assets/67e97e20-7195-4ec9-bd05-e8a202d7af35)
![image](https://github.com/user-attachments/assets/7f6148d2-308a-4adb-9e19-478820127c6b)

***

![image](https://github.com/user-attachments/assets/a4fc20dc-cacc-4d3a-8179-144f954c99cb)

O método build é chamado para renderizar a interface do widget.
MaterialApp é o widget raiz que fornece recursos do Material Design, como temas, navegação, e gerenciamento de rotas.

***

![image](https://github.com/user-attachments/assets/f93aa614-77d6-45ba-80ab-5b803e361fc7)

- ThemeData define o tema global do aplicativo.
- brightness: Configura o tema para escuro (Brightness.dark).
- primaryColor: Define a cor primária como marrom.
- colorScheme: Configura o esquema de cores do aplicativo.
- secondary: Define a cor de destaque como âmbar.
- brightness: Reforça o tema escuro.
- surface: Define a cor das superfícies como cinza escuro.
- textTheme: Configura o estilo de texto padrão. Aqui, o texto médio (bodyMedium) será colorido com âmbar.
- buttonTheme: Configura os botões:
- buttonColor: Define a cor do botão como marrom.
- textTheme: Aplica o tema do texto nos botões.

***

![image](https://github.com/user-attachments/assets/e961bb58-ecf3-4d8f-b19d-26ffe94e635f)

- initialRoute: Define a rota inicial que será carregada ao abrir o aplicativo. Neste caso, é '/', que leva ao MenuScreen.
- routes: É um mapa que associa nomes de rotas a widgets.
Cada entrada associa uma string ('/rota') a uma função que retorna o widget correspondente.
- Exemplos:
  - '/': Rota inicial que carrega o widget MenuScreen.
  - '/personagens': Rota que leva ao widget PersonagensScreen.
  - Outras rotas (/fases, /historia, /dicas, /musica) levam a widgets relacionados.

***