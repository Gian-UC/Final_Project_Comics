#  Comics Character Analysis Project

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=python&logoColor=white)

##  Sobre o Projeto

Este projeto realiza uma análise exploratória de dados (EDA) sobre personagens de quadrinhos da **DC Comics** e **Marvel Comics**, utilizando dados do Wikia. O objetivo é descobrir padrões, tendências e insights interessantes sobre os universos dos super-heróis mais famosos do mundo.

Através de análise de dados, visualizações e técnicas de Data Science, este projeto explora características como:
- Distribuição de personagens por editora
- Análise de gênero e identidade
- Padrões de alinhamento (heróis vs vilões)
- Correlações entre diferentes atributos
- Tendências ao longo do tempo

##  Objetivos

- Realizar análise exploratória de dados (EDA) em datasets de personagens de quadrinhos
- Identificar padrões e tendências nos universos DC e Marvel
- Aplicar técnicas de limpeza e preparação de dados
- Criar visualizações informativas e insights relevantes
- Praticar habilidades de Data Science com Python

##  Estrutura do Projeto

\\\
Final_Project_Comics/

 data/
    dc-wikia-data.csv      # Dataset de personagens da DC Comics
    marvel-wikia-data.csv  # Dataset de personagens da Marvel Comics

 final_project_comics.ipynb  # Notebook principal com análise
 README.md                   # Este arquivo
\\\

##  Tecnologias Utilizadas

- **Python 3.x** - Linguagem de programação principal
- **Pandas** - Manipulação e análise de dados
- **NumPy** - Computação numérica
- **Matplotlib** - Visualização de dados
- **Seaborn** - Visualizações estatísticas
- **Jupyter Notebook** - Ambiente de desenvolvimento interativo

##  Dataset

Os datasets utilizados contêm informações sobre milhares de personagens:

- **DC Comics Wikia Data**: Personagens do universo DC
- **Marvel Comics Wikia Data**: Personagens do universo Marvel

### Atributos Principais:
- \
ame\: Nome do personagem
- \id\: Identificador único
- \lign\: Alinhamento (Good, Bad, Neutral)
- \eye\: Cor dos olhos
- \hair\: Cor do cabelo
- \sex\: Gênero
- \gsm\: Identidade de gênero e orientação sexual
- \live\: Status (vivo/morto)
- \ppearances\: Número de aparições
- \irst_appearance\: Data da primeira aparição
- \year\: Ano da primeira aparição

### Feature Selection

Although \page_id\ appears as a numeric column, it was excluded from the analysis because it is only a technical identifier and does not carry any meaningful information about the characters.  
Keeping it would introduce noise and misleading correlations.

##  Como Executar

1. **Clone o repositório:**
\\\ash
git clone https://github.com/Gian-UC/Final_Project_Comics.git
cd Final_Project_Comics
\\\

2. **Instale as dependências:**
\\\ash
pip install pandas numpy matplotlib seaborn jupyter
\\\

3. **Abra o Jupyter Notebook:**
\\\ash
jupyter notebook final_project_comics.ipynb
\\\

4. **Execute as células do notebook sequencialmente**

##  Principais Insights

Através da análise dos dados, foram descobertos diversos insights interessantes:

- Distribuição de personagens entre DC e Marvel
- Padrões de representação de gênero ao longo das décadas
- Características mais comuns entre heróis e vilões
- Evolução temporal das publicações
- Correlações entre atributos dos personagens

##  Aprendizados

Este projeto foi desenvolvido como parte do aprendizado em:
- Análise Exploratória de Dados (EDA)
- Manipulação de dados com Pandas
- Visualização de dados
- Limpeza e preparação de datasets
- Storytelling com dados

##  Autor

**Giancarlo Salomone**
- GitHub: [@Gian-UC](https://github.com/Gian-UC)
- LinkedIn: [Giancarlo Salomone](https://www.linkedin.com/in/giancarlo-salomone-61620313a/)

##  Licença

Este projeto é de código aberto e está disponível para fins educacionais.

##  Agradecimentos

- Dados obtidos do [FiveThirtyEight](https://github.com/fivethirtyeight/data/tree/master/comic-characters)
- DC Comics Wikia
- Marvel Comics Wikia

---

 Se este projeto foi útil para você, considere dar uma estrela!
