# WIDGETS e CLASSES

## Tela inicial
![image](https://github.com/user-attachments/assets/e8064d7d-4394-4188-a661-ce72447c8172)

1. Cabeçalho Superior:

   AppBar: Um widget AppBar que contém o logotipo do NBB à esquerda e ícones de navegação (como o menu de hambúrguer e o ícone de perfil). Esse widget ajuda a definir a identidade visual da aplicação e facilita a navegação.

2. Seção de Jogos:

   CarouselSlider: Um CarouselSlider que exibe os próximos jogos, permitindo que o usuário deslize entre as partidas. Cada item pode ser um Container ou 
Card com widgets Row, Text e ícones para representar as equipes e o horário do jogo. Ele também possui a data (data_jogo - método VerificarDia) no canto superior esquerdo

   Contêiner: Dentro de cada contêiner serão exibidos as logos (ImageAsset(i)), os nomes (nomeEquipeCasa e nomeEquipeFora - Classe JogosDoDia) e o horário do jogo (horarioJogo- método verificarHoras())

3. Tabela de Classificação:

   DataTable: Um widget DataTable para exibir a tabela de classificação com colunas como "Equipes", "Vitórias", "Derrotas", "Pontos" e "AP(%)" que são itens da classe . Esse widget permite um layout organizado e facilita a leitura das estatísticas das equipes. 

   Cada DataRow possui os dados separados em suas colunas: Equipe (NomeEquipe - Classe Classificação), Vitórias (NumVitoria - Classe Classificação), Derrotas ( NumDerota- Classe Classificação), Pontos (NumPontos - Classe Classificação) e AP(Junta o atributo aprovietamento com o método CalcularAproveitamento)

4. Navegação entre Equipes: 

   PageView ou CarouselSlider: Um widget PageView ou CarouselSlider que permite deslizar entre diferentes equipes. Cada item exibe o logotipo da equipe e o nome dela. Para a navegação, são utilizados ícones de seta (provavelmente IconButton) para avançar e retroceder entre as equipes.
Rodapé:

5. Footer:

   (Text): Um simples Text widget para exibir o texto de copyright, com o estilo ajustado para ficar no centro e garantir que seja visível no rodapé da tela.

## Tela das equipes:
![image](https://github.com/user-attachments/assets/9fdc5779-d720-45eb-9d2d-52fe586fe18c)

1. Cabeçalho Superior:

   AppBar: O AppBar exibe o logotipo do NBB à esquerda e os ícones de navegação à direita (perfil e menu de hambúrguer), ajudando na identidade visual e navegação do app.
Seção de Equipes:

   GridView: Um GridView organizado em duas colunas, exibindo as equipes. Cada item representa uma equipe, composto por um Container ou Card com widgets de imagem e texto.

2. Imagem e Nome da Equipe:

   Image.asset: Para exibir o logotipo de cada equipe (atributo logoEquipe na classe Equipe).
   Text: Exibe o nome da equipe (atributo nomeEquipe na classe Equipe), alinhado abaixo do logotipo.
   Classe Equipe: Contém atributos logoEquipe e nomeEquipe, representando o logotipo e nome de cada equipe.

3. Rodapé:

  Text: Exibe o texto de copyright no rodapé, com o estilo centralizado.

## Tela das Estatísticas:
![image](https://github.com/user-attachments/assets/1f6c3747-0f2f-4790-8662-720b8f86bf54)

1. Cabeçalho Superior:

   AppBar: Um AppBar contendo o logotipo do NBB à esquerda e os ícones de perfil e menu de hambúrguer à direita, ajudando a definir a identidade visual da aplicação e a navegação.

2. Título da Seção:

   Text: Um widget Text posicionado logo abaixo do cabeçalho, exibindo o título "Estatísticas da Temporada" em um estilo destacado.
3. Tabela de Classificação:

   DataTable: Um DataTable para exibir as estatísticas das equipes. A tabela possui as seguintes colunas: "Equipes", "Vit" (Vitórias), "Der" (Derrotas), "Pon" (Pontos) e "AP(%)" (Aproveitamento).

   DataColumn: Cada coluna da tabela é definida por um DataColumn, representando os dados de cada equipe.

   DataRow: Cada linha da tabela é um DataRow, contendo as informações específicas de cada equipe.

4. Colunas e Dados:

   Equipe: Exibe o nome da equipe (atributo nomeEquipe na classe Classificacao) e o logotipo (logoEquipe) usando um Row com um Image.asset para a logo e um Text para o nome da equipe.

   Vitórias (Vit): Atributo numVitoria da classe Classificacao.

   Derrotas (Der): Atributo numDerrota da classe Classificacao.

   Pontos (Pon): Atributo numPontos da classe Classificacao.

   Aproveitamento (AP%): Atributo aproveitamento da classe Classificacao, com o valor calculado pelo método calcularAproveitamento().

5. Rodapé:

   Text: Um widget Text para exibir o texto de copyright no rodapé, centralizado e estilizado para boa visibilidade.

## Tela dos Jogos
![image](https://github.com/user-attachments/assets/6bf9d1f6-ba19-47d1-9c67-853a5e0ea7e0)

1. Cabeçalho Superior:

   AppBar: Um AppBar contendo o logotipo do NBB à esquerda e os ícones de perfil e menu de hambúrguer à direita, ajudando a definir a identidade visual da aplicação e a navegação.

2. Título da Seção:

   Text: Um widget Text posicionado logo abaixo do cabeçalho, exibindo o título "Estatísticas da Temporada" em um estilo destacado.

3. Tabela de Classificação:

   DataTable: Um DataTable para exibir as estatísticas das equipes. A tabela possui as seguintes colunas: "Equipes", "Vit" (Vitórias), "Der" (Derrotas), "Pon" (Pontos) e "AP(%)" (Aproveitamento).

   DataColumn: Cada coluna da tabela é definida por um DataColumn, representando os dados de cada equipe.

   DataRow: Cada linha da tabela é um DataRow, contendo as informações específicas de cada equipe.

4. Colunas e Dados:

   Equipe: Exibe o nome da equipe (atributo nomeEquipe na classe Classificacao) e o logotipo (logoEquipe) usando um Row com um Image.asset para a logo e um Text para o nome da equipe.

   Vitórias (Vit): Atributo numVitoria da classe Classificacao.

   Derrotas (Der): Atributo numDerrota da classe Classificacao.

   Pontos (Pon): Atributo numPontos da classe Classificacao.

   Aproveitamento (AP%): Atributo aproveitamento da classe Classificacao, com o valor calculado pelo método calcularAproveitamento().

5. Rodapé:

Text: Um widget Text para exibir o texto de copyright no rodapé, centralizado e estilizado para boa visibilidade.

## Tela das Equipes:
![image](https://github.com/user-attachments/assets/35719c4f-ec7b-4cb2-86b8-2187d60223a4)

1. Cabeçalho Superior:

   AppBar: Para exibir o cabeçalho com o logo, ícone de busca e ícone de menu.

   Row (dentro do AppBar): Organiza os ícones do logo, busca e menu em uma linha.

   Image.asset: Para o logo do NBB Caixa.

   IconButton: Para o ícone de busca.

   IconButton: Para o ícone de menu hambúrguer.

2. Imagem do Ginásio:

   Container com BoxDecoration (ou diretamente um Image widget) para mostrar a imagem do ginásio.

   Image.asset: Exibe a imagem da quadra ocupando a largura da tela.

3. Seção de Identificação da Equipe:

   Column: Organiza o logotipo e o nome da equipe verticalmente.

   Image.asset: Para exibir o logotipo do Corinthians.

   Text: Para o nome "Sport Club Corinthians Paulista", com estilo personalizado.

4. Seção dos Principais Jogadores:

   Column: Para o título e lista dos jogadores.

   Text: Exibe "Principais Jogadores" como título.

   Row: Organiza os cards dos jogadores em uma linha.

   Expanded (para cada jogador): Envolve o card de cada jogador, ocupando uma fração igual do espaço horizontal.

   Card: Para criar o estilo visual do card de cada jogador.

   Column (dentro do Card): Organiza as informações verticalmente.

   Text: Exibe a posição, altura e idade.

   Text: Exibe o nome do jogador.

   Image.asset: Mostra a foto do jogador.

5. Informações da Equipe:

   Column: Para organizar as diferentes seções.

   Text: Exibe o título "Informações da Equipe".

   Row (ou Column, dependendo do layout desejado): Para organizar as informações do técnico e da comissão técnica.

   Column (para o técnico): Contém uma Image.asset para a foto do técnico e um Text para o nome.

   Column (para a comissão técnica): Lista de membros, cada um com Text widgets para os nomes e funções.

   Container ou Column: Para informações sobre o ginásio e contato.

   Text: Exibe o endereço do ginásio e a capacidade.

   Text: Exibe informações de contato, como site, telefone e e-mail.
