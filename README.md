# Análise de Dados: Fast Food US (2019)

## Informações Acadêmicas
* **Instituição:** ESPM - Escola Superior de Propaganda e Marketing
* **Matéria:** Lógica de Programação
* **Professor:** Sergio
* **Integrantes do Grupo:** João Vitor e João Pedro

## Descrição do Projeto
Este projeto tem como objetivo realizar uma análise exploratória de dados sobre as 50 maiores redes de Fast Food dos Estados Unidos, baseada em métricas de 2019. O foco principal foi investigar a estrutura operacional das empresas, especificamente a relação entre unidades franqueadas e unidades próprias, e como essa configuração se relaciona com o crescimento da rede.

## Tecnologias Utilizadas
* **Linguagem:** Python
* **Ambiente de Desenvolvimento:** Google Colab
* **Bibliotecas de Análise e Visualização:**
    * `pandas` (Manipulação e estruturação de dados)
    * `matplotlib` (Geração de gráficos)
    * `seaborn` (Visualização estatística)

## Principais Conclusões
* **Modelo de Negócio:** Observou-se uma variação significativa na estratégia das redes. Enquanto marcas como *Chick-fil-A* operam com 100% de franquias, a *Starbucks* apresenta um modelo com maior foco em unidades próprias (55%).
* **Crescimento:** A análise de correlação entre o percentual de franquias e a mudança no número de unidades de 2018 para 2019 indicou uma relação fraca. Isso sugere que o crescimento das unidades de uma marca de fast food não é determinado linearmente apenas pelo modelo de franquia, sendo influenciado por outros fatores estratégicos de mercado.

## Como Reproduzir o Projeto
Para reproduzir esta análise, siga os passos abaixo:

1. **Acesso ao Notebook:**
   * Certifique-se de ter o arquivo do código fonte (`.ipynb`) disponível.
   * Abra o [Google Colab](https://colab.research.google.com/).
   * Vá em **Arquivo > Abrir notebook** e selecione o arquivo do projeto no seu GitHub ou faça o upload do arquivo.

2. **Preparação dos Dados:**
   * O projeto utiliza o dataset `top_50_fast_food_US-1.csv`.
   * No ambiente do Colab, carregue o arquivo para a pasta `sample_data` ou ajuste o caminho do arquivo na célula de leitura de dados (`pd.read_csv`).

3. **Execução:**
   * Execute as células sequencialmente para processar as colunas, calcular os percentuais de franquias e gerar o gráfico de dispersão.

4. **Salvamento:**
   * Para salvar alterações no seu GitHub, utilize a opção **Arquivo > Salvar uma cópia no GitHub** diretamente no menu do Google Colab.
