# Fases_Detalhse_Screen.Dart
Aqui estará armazenado o desenvolvimento da tela de detalhes das fases. 
***

![image](https://github.com/user-attachments/assets/878c02e2-1f7c-4e7f-a756-ece00072592c)
![image](https://github.com/user-attachments/assets/14829be8-fab2-4747-8e7d-f70e21f33b79)
![image](https://github.com/user-attachments/assets/1aafeb55-9b5b-460b-b261-dc59373b1c07)
![image](https://github.com/user-attachments/assets/bbea816e-4fe6-436c-bd11-f2b0179f92d2)
![image](https://github.com/user-attachments/assets/3231a457-6498-452e-9f43-bad4a47a387a)
![image](https://github.com/user-attachments/assets/37d994df-2429-4147-8a20-cae7e652fcbb)
![image](https://github.com/user-attachments/assets/b91a411a-b5c6-4338-8739-ca9e10628418)

***

*Classe FaseDetalhesScreen*
- Descrição: Representa uma tela específica para exibir detalhes de uma fase selecionada do jogo.
-Construtor:
  - Recebe faseNome, que identifica a fase a ser exibida.
- Chama o construtor da classe base BaseScreen, passando:
  - O título (title) como o nome da fase.
  - O conteúdo (content) gerado pela função estática _buildFaseContent.

*Método estático _buildFaseContent*
- Descrição: Retorna o conteúdo específico de cada fase com base no nome da fase (faseNome).
- Estrutura:
  - Implementado como uma estrutura condicional (if-else) para diferentes valores de faseNome.
- Para cada fase:
  - Imagens: Um Row centraliza imagens relacionadas à fase.
  - Usa Flexible para ajustar automaticamente as imagens à tela.
  - Cada imagem é carregada de um arquivo usando Image.asset.
  - Descrição: Um texto explicando a fase, criado pelo método auxiliar _buildDescription.
- Caso não encontre uma fase:
  - Retorna um widget vazio (SizedBox.shrink).

*Método auxiliar _buildDescription*
- Descrição: Cria um container estilizado para exibir a descrição detalhada da fase.
- Elementos:
  - SingleChildScrollView: Permite rolar o conteúdo, útil para textos longos.
  - Container: Adiciona padding e um fundo com opacidade para o texto.
- Text: Estiliza o texto com:
  - Fonte com tamanho 16.
  - Cor amberAccent (amarelo-âmbar).
  - Alinhamento justificado.

*Organização do código para diferentes fases*
- Cada fase (Fase 1 a Fase 6) possui:
  - Uma galeria de imagens (2-4 imagens por fase).
  - Um texto descritivo detalhado.
- Contextos únicos, como:
  - Localizações fictícias (ex.: bar na Fase 1, departamento de segurança na Fase 4).
  - Estilos visuais e narrativos (ex.: estética Steampunk no Zepelim da Fase 6).

*Relacionamento com BaseScreen*
- O FaseDetalhesScreen parece integrar com uma estrutura maior onde:
- BaseScreen encapsula elementos comuns de todas as telas, como título e conteúdo.
***