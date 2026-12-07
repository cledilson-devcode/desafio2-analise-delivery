# Análise Exploratória de Dados — Operação de Delivery (*SaborExpress*)

Repositório desenvolvido para o **Desafio 2 de Ciência de Dados (Trilhas Inova)** — *Investigue uma pergunta com Python*.

O projeto conduz uma Análise Exploratória de Dados (EDA) ponta a ponta em Python sobre três meses de operação de um serviço de *delivery* multi-categoria, abrangendo diagnóstico e limpeza defensiva de dados, estatística descritiva, visualizações analíticas e testes formais de hipótese.

---

## Integrantes da Equipe

* **Cledilson** *(adicione o nome completo e demais integrantes da equipe, se aplicável)*
* `[Integrante 2 — opcional]`
* `[Integrante 3 — opcional]`

---

## Estrutura do Repositório

```text
.
├── dados/
│   └── pedidos_delivery.csv            # Base de dados original bruta (sem alterações)
├── analise_exploratoria_delivery.ipynb # Notebook principal documentado e modularizado
├── requirements.txt                    # Dependências Python do projeto
└── README.md                           # Documentação, perguntas e conclusões
```

---

## Sobre a Base de Dados

O arquivo `dados/pedidos_delivery.csv` contém **615 registros brutos e 12 colunas** referentes a pedidos realizados entre **setembro e novembro de 2026** na operação fictícia *SaborExpress Delivery*.

A base original foi mantida intacta na pasta `dados/` e contempla variáveis temporais (`data_hora_pedido`), comerciais (`categoria`, `valor_pedido`, `taxa_entrega`, `usou_cupom`, `forma_pagamento`), logísticas (`bairro`, `distancia_km`, `clima`, `tempo_entrega_min`) e de experiência (`avaliacao_cliente`).

Durante a etapa de preparação no notebook, o pipeline identificou e tratou:
* **10 registros duplicados** (removidos);
* **Formatação monetária mista** (`"R$ 106,60"` vs. `65.41`) e conversão de timestamps;
* **Padronização textual** de capitalização e espaços em `clima`, `usou_cupom` e `categoria`;
* **5 registros corrompidos / fora de domínio** (`valor_pedido <= 0` ou `tempo_entrega_min <= 0`, removidos);
* **Valores ausentes** em `bairro` (6 preenchidos como `"Não informado"`), `tempo_entrega_min` (8 mantidos como `NaN` para não distorcer a variância do teste de hipótese) e `avaliacao_cliente` (47 pedidos não avaliados pelo consumidor), resultando em **600 pedidos válidos**.

---

## Perguntas Investigadas

1. **Demanda e Escala Operacional:** *Em quais dias da semana e faixas de horário o delivery concentra o maior volume de pedidos e faturamento?*
2. **Mix Comercial e Receita:** *Quais categorias de produto geram maior volume de pedidos e quais apresentam maior ticket médio e participação no faturamento?*
3. **Logística sob Chuva (Comparação de 2 Grupos + Teste de Hipótese Principal):** *As entregas demoram significativamente mais em dias de chuva do que em dias sem chuva? E como esse atraso afeta a nota do cliente?*
4. **Eficiência Promocional (Comparação Complementar):** *Clientes que utilizam cupom de desconto gastam mais por pedido do que clientes sem cupom?*

---

## Principais Conclusões

* **1. Forte concentração no fim de semana e no jantar:**
  * **Sábado (23,7%)**, **Domingo (20,2%)** e **Sexta-feira (17,3%)** concentram **61,2% de todos os pedidos (367 de 600)** e **R$ 24.913,75 em receita (61,4%)**, enquanto Segunda-feira representa apenas **6,7% (40 pedidos)**.
  * O turno do **Jantar (18h–23h)** responde por **57,7% do volume** e possui ticket médio **32% maior que o almoço** (**R$ 75,73** vs. **R$ 57,38**). A janela crítica das **19h às 21h59** concentra sozinha **43,8% de toda a demanda**.

* **2. Volume vs. Faturamento por categoria:**
  * **Hambúrguer** lidera em quantidade de pedidos (**177 pedidos; 29,5%**), mas **Pizza** lidera em faturamento bruto (**R$ 12.814,22; 31,6% da receita total**) graças ao ticket médio superior (**R$ 90,24** vs. **R$ 59,32**).
  * **Japonesa** detém o maior ticket médio da operação (**R$ 110,52**), gerando **19,1% da receita** com apenas **11,7% dos pedidos**.

* **3. Chuva eleva o tempo de entrega de forma real e severa (Teste de Hipótese):**
  * Pedidos **Sem Chuva** (`n = 449`) levam em média **32,43 min** (mediana **32,30 min**), enquanto pedidos **Com Chuva** (`n = 143`) saltam para **45,01 min** (mediana **44,80 min**) — um acréscimo médio de **+12,59 minutos (+38,8%)**.
  * O **Teste t de Welch** ($t = 16,14$; $\text{valor-p} = 9,17 \times 10^{-41}$) e o **Teste U de Mann-Whitney** ($\text{valor-p} < 0,0001$) rejeitam $H_0$ com tamanho de efeito muito grande ($d\text{ de Cohen} = 1,50$).
  * Quando a entrega ultrapassa **45 minutos**, a avaliação média do cliente cai de **4,61 estrelas** (entregas $\le 35$ min) para **3,18 estrelas**, justificando ajuste dinâmico de SLA no app e incentivo financeiro a entregadores em dias chuvosos.

* **4. Resultado inesperado — Cupons não aumentam o ticket e canibalizam o pico:**
  * Pedidos **Com Cupom** (`n = 161`, média **R$ 64,77**) não apresentaram gasto superior aos pedidos **Sem Cupom** (`n = 439`, média **R$ 68,65**), com **$\text{valor-p} = 0,1275 > 0,05$** no Teste t de Welch (diferença compatível com o acaso).
  * Além disso, **68,3% dos cupons** foram resgatados entre **sexta e domingo**, subsidiando horários já saturados. Recomenda-se restringir cupons a segunda–quarta com valor mínimo de pedido de **R$ 75,00**.

---

## Como Executar o Projeto

### Opção 1 — Localmente (VS Code ou Jupyter Lab)

1. Instale o Python 3.10+ e instale as dependências na raiz do projeto:
   ```bash
   pip install -r requirements.txt
   ```
2. Abra o arquivo `analise_exploratoria_delivery.ipynb` no **VS Code** (extensão Jupyter) ou execute `jupyter notebook` a partir da raiz do repositório.
3. Clique em **"Reiniciar e executar tudo"** (*Restart and Run All*) para executar todas as células em sequência e salvar as saídas e gráficos no notebook.

### Opção 2 — Google Colab

1. Faça upload do arquivo `analise_exploratoria_delivery.ipynb` no Google Colab.
2. No painel lateral de arquivos do Colab, crie a pasta `dados` e envie `dados/pedidos_delivery.csv` para dentro dela (mantendo o caminho relativo `dados/pedidos_delivery.csv`).
3. No menu superior, selecione **Ambiente de execução → Reiniciar sessão e executar tudo**, e depois baixe o `.ipynb` já executado (`Arquivo → Fazer download → Fazer download do .ipynb`) para subir no GitHub.
