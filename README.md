# 🐜 Rota Formiga

![Rota Formiga](assets/banner.svg)

**Otimização e reotimização dinâmica de rotas urbanas com Colônia de Formigas (MAX-MIN ACO)**, aplicada à malha viária do centro de Jundiaí-SP. Projeto desenvolvido como Trabalho de Conclusão de Curso (TCC).

Um veículo sai de um ponto de partida (depósito), precisa visitar várias paradas e retornar, ou terminar em um destino escolhido. O sistema encontra a melhor ordem de visita, uma versão **assimétrica** do Problema do Caixeiro Viajante, já que a cidade tem ruas de mão única. Quando um evento de trânsito acontece no meio do trajeto (acidente, lentidão, interdição), o sistema **reotimiza a rota a partir da posição atual do veículo**, reaproveitando o feromônio aprendido pelas formigas.

![Interface – roteamento](prints/02_rota.png)

---

## ✨ Funcionalidades

- **Roteamento com múltiplas paradas**
  - Paradas sorteadas (por semente) ou escolhidas clicando no mapa.
  - **Ponto de partida (depósito) escolhido pelo usuário** no mapa, ou automático.
  - **Destino final**: retorno à partida (rota fechada) ou outro ponto do mapa (rota aberta).
  - Otimização por **ACO**, **Algoritmo Genético** ou comparação entre os dois.
  - **Ótimo exato (Held-Karp)** e *gap* para instâncias de até 10 paradas.
  - Trilhas de feromônio, evolução da melhor rota iteração a iteração e itinerário detalhado exportável em CSV.
- **Trânsito dinâmico**: simula eventos (horário de pico, lentidão, acidente, interdição parcial) em um raio, mostra as vias afetadas e compara quatro estratégias: sem sistema, recálculo de caminhos, ACO reiniciado e ACO com reaproveitamento de feromônio.
- **Ponto a ponto**: compara **Dijkstra × A\*** em custo, tempo e nós expandidos.
- **Experimentos e validação**: benchmark ACO × AG, resultados do TCC e bateria de testes automáticos de corretude.

![Interface – trânsito dinâmico](prints/03_dinamico.png)

---

## 🗺️ Malhas viárias

| Malha | Descrição |
|---|---|
| **Sintética (Jundiaí)** | Malha georreferenciada que reproduz as características do centro de Jundiaí: 1.583 vértices, 3.980 arcos e 46% de arcos de mão única. Funciona offline e é a usada nos resultados do TCC. |
| **OpenStreetMap (real)** | Malha real do centro de Jundiaí obtida via OSMnx. Fica salva em `cache/` e abre offline depois do primeiro uso. Sem internet, o sistema volta automaticamente para a malha sintética. |

---

## 🚀 Como executar

**Requisito:** [Python 3](https://www.python.org/downloads/) (experimentos executados com Python 3.13)

### Opção 1: duplo clique
- **Windows:** `iniciar.bat`
- **Linux/Mac:** `./iniciar.sh`

Na primeira execução as bibliotecas são instaladas, o que leva de 2 a 5 minutos e precisa de internet. Depois o sistema abre direto, inclusive offline, em **http://localhost:8501**.

### Opção 2: manual
```bash
pip install -r requirements.txt
pip install -r requirements-osm.txt   # opcional: suporte ao OpenStreetMap
python -m streamlit run app.py
```

---

## 🧪 Reproduzir os experimentos

```bash
python experimentos.py sintetico   # resultados/*.csv (30 execuções por cenário)
python experimentos.py osm         # mesmos experimentos no mapa real
python graficos.py                 # figuras em figuras/
python testes.py                   # testes de validação (13 testes)
```

---

## 🧩 Arquitetura

![Arquitetura](figuras/fig_arquitetura.png)

| Arquivo | Módulo |
|---|---|
| `grafo.py` | Malha viária (OSM ou sintética) como dígrafo ponderado |
| `caminho_minimo.py` | Dijkstra, A\* (heurística Haversine / velocidade máxima) e matriz de custos |
| `transito.py` | Simulador de eventos de trânsito |
| `aco.py` | Colônia de Formigas (MAX-MIN, elitista) |
| `dinamico.py` | Reotimização dinâmica com reaproveitamento de feromônio |
| `ag.py` | Algoritmo Genético (torneio, Order Crossover, inversão, elitismo) |
| `exato.py` | Força bruta e Held-Karp (referência de ótimo) |
| `experimentos.py` / `graficos.py` | Execução dos experimentos e geração das figuras |
| `testes.py` | Testes de validação |
| `app.py` | Interface gráfica (Streamlit + Plotly) |

Pastas: `resultados/` (dados dos experimentos), `figuras/` (gráficos do TCC), `prints/` (capturas da interface) e `cache/` (malha OSM salva para uso offline).

---

## 🛠️ Tecnologias

Python · NumPy · pandas · NetworkX · OSMnx · Streamlit · Plotly · Matplotlib
