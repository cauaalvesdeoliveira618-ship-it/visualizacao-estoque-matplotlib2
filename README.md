# visualizacao-estoque-matplotlib2
Atividade de visualização de dados de estoque com Matplotlib. Cauã Alves de Oliveira- 42787815
import matplotlib.pyplot as plt
import numpy as np

# --- Configuração Inicial do Matplotlib ---
# Define uma fonte que suporta caracteres acentuados (comum em instalações do Matplotlib)
# Isso ajuda a evitar problemas de exibição com "ç", "ã", "ó", etc.
plt.rcParams['font.family'] = 'DejaVu Sans'
plt.rcParams['axes.unicode_minus'] = False  # Garante que o sinal de menos seja exibido

# Cria a figura e a grade de subplots (2 linhas, 2 colunas)
# Ajustamos o figsize para que os gráficos não fiquem apertados
fig, axs = plt.subplots(2, 2, figsize=(16, 12))

# Adiciona um título geral à figura
fig.suptitle('Análise Visual de Dados de Estoque com Matplotlib', fontsize=20, y=1.03)

# -----------------------------------------------------------------
# Gráfico 1: Tendência de Estoque Diário (Gráfico de Linha)
# -----------------------------------------------------------------
dias = [1, 2, 3, 4, 5, 6, 7]
estoque_diario = [100, 95, 110, 105, 120, 115, 130]

axs[0, 0].plot(dias, estoque_diario, marker='o', linestyle='-', color='b', label='Estoque do Produto X')
axs[0, 0].set_title('1. Tendência de Estoque Diário (1 Semana)', fontsize=14)
axs[0, 0].set_xlabel('Dia')
axs[0, 0].set_ylabel('Quantidade em Estoque')
axs[0, 0].set_xticks(dias) # Garante que todos os dias sejam mostrados no eixo X
axs[0, 0].grid(True, linestyle=':', alpha=0.7)
axs[0, 0].legend()

# -----------------------------------------------------------------
# Gráfico 2: Comparação de Produtos (Gráfico de Barras)
# -----------------------------------------------------------------
produtos = ['Teclado', 'Mouse', 'Monitor', 'Webcam']
quantidades = [50, 75, 30, 60]

# Gera cores para as barras
cores_barras = ['#1f77b4', '#ff7f0e', '#2ca02c', '#d62728']
barras = axs[0, 1].bar(produtos, quantidades, color=cores_barras)

axs[0, 1].set_title('2. Comparação de Produtos em Estoque', fontsize=14)
axs[0, 1].set_xlabel('Produto')
axs[0, 1].set_ylabel('Quantidade')
axs[0, 1].set_ylim(0, max(quantidades) * 1.15) # Adiciona espaço no topo

# Adiciona os rótulos de valor acima de cada barra
for barra in barras:
    yval = barra.get_height()
    axs[0, 1].text(barra.get_x() + barra.get_width()/2.0, yval + 1.5, int(yval), ha='center', va='bottom')

# -----------------------------------------------------------------
# Gráfico 3: Proporção de Categorias (Gráfico de Pizza)
# -----------------------------------------------------------------
categorias = ['Eletrônicos', 'Vestuário', 'Alimentos']
valores = [15000, 8000, 5000]

# Destaca a maior fatia (Eletrônicos)
explode = (0.05, 0, 0) 

axs[1, 0].pie(valores,
              labels=categorias, 
              autopct='%1.1f%%', # Formato da porcentagem
              startangle=90,     # Inicia a 90 graus
              shadow=True, 
              explode=explode,
              colors=['#1f77b4', '#2ca02c', '#ff7f0e'])
axs[1, 0].set_title('3. Proporção do Valor de Estoque por Categoria', fontsize=14)
axs[1, 0].axis('equal')  # Garante que a pizza seja um círculo

# -----------------------------------------------------------------
# Gráfico 4: Preço vs. Quantidade (Gráfico de Dispersão)
# -----------------------------------------------------------------
precos = [50, 120, 300, 80, 20]
estoque_itens = [80, 25, 10, 70, 150]

axs[1, 1].scatter(precos, estoque_itens, c='red', alpha=0.7, s=80) # s=80 aumenta o tamanho dos pontos
axs[1, 1].set_title('4. Relação Preço vs. Quantidade em Estoque', fontsize=14)
axs[1, 1].set_xlabel('Preço Unitário (R$)')
axs[1, 1].set_ylabel('Quantidade em Estoque')
axs[1, 1].grid(True, linestyle=':', alpha=0.7)

# --- Finalização e Exibição ---

# Ajusta o layout para evitar sobreposição de títulos e rótulos
plt.tight_layout(pad=3.0)

# Exibe o gráfico
plt.show()
