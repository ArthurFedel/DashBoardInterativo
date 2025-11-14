# 📊 Dashboard Interativo de Vendas em Streamlit

Este projeto é um Dashboard de Análise de Vendas construído com Python e a biblioteca Streamlit. Ele permite a visualização e filtragem interativa de dados de vendas para diferentes regiões, períodos e categorias de produtos, além de fornecer uma página dedicada para a exploração e download dos dados brutos.



✨ Funcionalidades Principais
* Dashboard Interativo (Dashboard.py):

* Filtros Dinâmicos: Permite filtrar dados por Região (Brasil, Centro-Oeste, Nordeste, etc.), Ano (2020 a 2023) e Vendedor.

* Visualizações por Abas: Organização em três abas principais:

* Receita: Mostra a receita total, a distribuição geográfica da receita (mapa), receita mensal (linha) e o Top 5 estados/categorias por receita (barras).

* Quantidade de Vendas: Mostra a quantidade total de vendas, distribuição geográfica (mapa), vendas mensais e o Top 5 estados/categorias por quantidade.

* Vendedores: Exibe gráficos de barras dinâmicos dos Top N vendedores (onde N é ajustável) por Receita e por Quantidade de Vendas.

* Métricas: Exibição de métricas formatadas para Receita e Quantidade de Vendas totais.

* Página de Dados Brutos (pages/Dados brutos.py):

* Filtros Detalhados: Oferece filtros completos (Produto, Categoria, Preço, Frete, Data da Compra, Vendedor, Local, Avaliação e Pagamento) para refinar o conjunto de dados.

* Visualização e Seleção de Colunas: Permite escolher quais colunas exibir no dataframe.

* Download: Funcionalidade para baixar o conjunto de dados filtrado em formato CSV.

* Tematização Personalizada: Utiliza um arquivo de configuração (.streamlit/config.toml) para aplicar um esquema de cores personalizado (primaryColor="#556DE8", backgroundColor="#FFFFFF", etc.) à interface.



🛠️ Tecnologias Utilizadas
- Python	Linguagem de programação principal.
- Streamlit	Framework para construção de aplicações web de dados interativas.
- Pandas	Utilizada para manipulação e análise de dados.
- Plotly Express	Criação de gráficos e mapas interativos e responsivos.
- Requests	Para fazer requisições HTTP e buscar os dados da URL externa (https://labdados.com/produtos).



