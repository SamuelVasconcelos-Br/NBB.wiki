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

5. Footer 
(Text): Um simples Text widget para exibir o texto de copyright, com o estilo ajustado para ficar no centro e garantir que seja visível no rodapé da tela.