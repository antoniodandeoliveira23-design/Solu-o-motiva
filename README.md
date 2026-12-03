# Centro Inteligente de Monitoramento Rodoviário (CMA)

Solução conceitual e arquitetural desenvolvida no âmbito da **Sprint 1** para centralizar a telemetria de equipamentos rodoviários de pista (ITS), calcular o **Índice de Saúde do Ativo (AHI — *Asset Health Index*)** e priorizar a manutenção preventiva/preditiva na operação rodoviária da **Motiva**.

- **Autor:** Antônio Dan de Oliveira (RM: 575172)
- **Etapa / Entrega:** Sprint 1 — Relatório Técnico e Especificação do CMA (com plano de implementação para a Sprint 2)

---

## Sumário

1. [Contexto e Problema](#contexto-e-problema)
2. [Proposta de Solução (CMA)](#proposta-de-solução-cma)
3. [Equipamentos ITS, Falhas e Estratégia de Manutenção](#equipamentos-its-falhas-e-estratégia-de-manutenção)
4. [Organização dos Dados e Modelagem do AHI](#organização-dos-dados-e-modelagem-do-ahi)
5. [Arquitetura da Plataforma e Priorização](#arquitetura-da-plataforma-e-priorização)
6. [Painel Operacional, Análise Preditiva e RUL](#painel-operacional-análise-preditiva-e-rul)
7. [Requisitos, Como Usar e Estrutura do Projeto](#requisitos-como-usar-e-estrutura-do-projeto)
8. [Plano para a Sprint 2 e Referências](#plano-para-a-sprint-2-e-referências)

---

## Contexto e Problema

Na operação rodoviária da Motiva, a segurança viária, a fluidez do tráfego e o tempo de resposta a ocorrências dependem de dispositivos eletrônicos distribuídos ao longo de centenas de quilômetros. Embora esses equipamentos gerem telemetria e registros contínuos, os dados ficam fragmentados entre plataformas de diferentes fabricantes, logs locais e planilhas de manutenção.

Sem uma visão unificada no Centro de Controle Operacional (CCO), destacam-se dois gargalos principais:

- **Excesso de alertas sem contexto (ruído de alarmes):** uma oscilação elétrica ou falha momentânea de rede pode gerar diversos avisos secundários, dificultando identificar o que exige ação imediata.
- **Degradação silenciosa:** um ativo pode continuar online e respondendo a testes básicos de rede, mas apresentar aumento gradual de temperatura ou queda lenta de tensão que levará à falha em horários de pico ou chuva intensa.

---

## Proposta de Solução (CMA)

O **Centro Inteligente de Monitoramento de Ativos (CMA)** centraliza a telemetria dos equipamentos de pista, calcula continuamente o **Índice de Saúde do Ativo (AHI)** e cruza esse indicador com a criticidade operacional do trecho. Na prática, apoia o operador a responder: **qual equipamento precisa de manutenção primeiro, antes de parar?**

---

## Equipamentos ITS, Falhas e Estratégia de Manutenção

### Principais Equipamentos de Pista (ITS)

- **CFTV (Câmeras de Circuito Fechado de TV):** visualização contínua da via para o CCO, apoiando detecção de acidentes, veículos parados no acostamento e análise de fluxo.
- **PMV (Painéis de Mensagens Variáveis):** avisos em tempo real aos motoristas sobre obras, neblina, bloqueios de faixa ou tempo estimado de percurso.
- **SAT (Sistemas de Análise de Tráfego):** sensores/laços para medir volume de veículos, velocidade média e classificação por eixos.
- **SCA (Estações Meteorológicas Rodoviárias):** monitoramento de chuva, vento, temperatura do pavimento e visibilidade na pista.
- **Callbox (Telefones de Emergência):** comunicação VoIP/SIP ao longo da rodovia para contato direto com a concessionária em emergências.

### Diagnóstico Técnico de Falhas (Ativos Críticos)

| Equipamento | Papel na Operação | Modos de Falha Recorrentes | Variáveis Monitoradas | Impacto da Indisponibilidade |
| :--- | :--- | :--- | :--- | :--- |
| **CFTV (Câmera PTZ / Panorâmica)** | Monitoramento visual contínuo e apoio à detecção automática de incidentes (DAI) | Perda de fluxo de vídeo, travamento do motor PTZ, superaquecimento interno, sujeira na lente | Corrente elétrica (A), temperatura interna (°C), status da porta RTSP, perda de pacotes, latência de rede | Ponto cego no CCO e atraso na identificação e envio de socorro em acidentes graves |
| **PMV (Painel de Mensagem Variável)** | Sinalização dinâmica e alerta preventivo aos motoristas | Falha em módulos de LED, travamento da controladora de comunicação, queda de tensão na fonte chaveada | Estado dos módulos LED (pixels inoperantes), tensão da fonte (V), resposta a comandos, temperatura interna (°C) | Motoristas sem aviso prévio sobre bloqueios ou neblina, aumentando o risco de colisões traseiras |
| **SCA (Estação Meteorológica)** | Monitoramento ambiental para gestão de risco climático | Obstrução do pluviômetro, descalibração do sensor de visibilidade óptica, falha de transmissão remota | Índice pluviométrico (mm/h), visibilidade (m), velocidade do vento (km/h), temperatura da pista (°C), tensão da bateria solar (V) | Falta de dados para alertas de aquaplanagem ou fechamento de trechos com neblina densa |

### Evolução da Manutenção e Cenários de Referência

O CMA promove a **manutenção preditiva baseada na condição real**, superando as limitações da manutenção corretiva (após a quebra) e da manutenção preventiva apenas por calendário.

1. **Operação Normal (ex.: `PMV-KM-120`):** fonte estabilizada em `24,1 V`, temperatura interna de `38 °C`, `100%` dos módulos LED ativos e latência `< 15 ms`. Risco nulo; registro passivo de telemetria.
2. **Estado de Atenção (ex.: `CFTV-KM-045`):** temperatura interna em `58 °C` (próxima ao limite de `60 °C`), oscilação de corrente no motor PTZ e perda de `3` pacotes/min. Risco médio de travamento em horário de pico; gera alerta preventivo e entra na rota de inspeção da semana seguinte.
3. **Estado Crítico (ex.: `SCA-KM-088`):** leituras nulas repetidas do sensor de visibilidade e bateria em `10,5 V` (abaixo de `11,5 V`) em trecho com neblina frequente. Risco alto; dispara Ordem de Serviço (OS) emergencial para a equipe mais próxima.

---

## Organização dos Dados e Modelagem do AHI

### Estrutura Padronizada de Cadastro e Telemetria

Cada equipamento possui um registro estruturado com identificação, localização, especificações técnicas, telemetria atual, AHI e status operacional:

```json
{
  "id_equipamento": "CFTV-SERRA-KM-042-SUL",
  "tipo": "CFTV_PTZ_IP",
  "localizacao": {
    "rodovia": "BR-101",
    "km": 42.5,
    "sentido": "SUL",
    "coordenadas": [-23.5505, -46.6333]
  },
  "especificacoes": {
    "fabricante": "Axis Communications",
    "modelo": "Q6075-E",
    "data_instalacao": "2023-03-15"
  },
  "criticidade_operacional": "ALTA",
  "telemetria_atual": {
    "temperatura_c": 58.2,
    "tensao_v": 23.8,
    "latencia_ms": 120,
    "uptime_horas": 1420
  },
  "indice_saude_ahi": 64.5,
  "status_operacional": "ATENCAO"
}
```
### Estruturas de Dados e Algoritmos Aplicados

Para lidar com leituras contínuas de centenas de sensores sem comprometer o tempo de resposta do painel, o núcleo de processamento utiliza estruturas clássicas adequadas a cada operação:

- **Tabelas Hash (Hash Maps):** permitem localizar em tempo constante, `O(1)`, o estado atual de qualquer equipamento a partir do seu identificador único.
- **Fila de Prioridade (Binary Heap):** mantém os alertas ordenados pela combinação entre menor AHI e maior criticidade viária, garantindo inserção e extração do item mais urgente em `O(log N)`.
- **Ordenação (`O(N log N)`):** usada na geração de listas de inspeção e relatórios gerenciais ordenados por taxa de desgaste.
- **Busca Binária:** aplicada sobre séries temporais ordenadas por *timestamp* para recuperar janelas específicas de histórico durante diagnósticos.

#### Formulação Matemática do Índice de Saúde — AHI (Aprofundamento — Opção C)

Tomando como referência os princípios de gestão de ativos da norma ABNT NBR ISO 55000, o AHI expressa a condição do equipamento em uma escala contínua de 0 a 100, onde 100 representa operação plena e 0 indica falha crítica. O cálculo pondera três dimensões:

$$\text{AHI} = w_1 \cdot I_{\text{telemetria}} + w_2 \cdot I_{\text{alarmes}} + w_3 \cdot I_{\text{idade}}$$

Os pesos definidos para esta etapa são $w_1 = 0,50$, $w_2 = 0,35$ e $w_3 = 0,15$ (somando 1,00), priorizando o comportamento elétrico e térmico observado em tempo real, seguido pelo histórico recente de ocorrências e pelo desgaste natural de vida útil:

- **Sub-índice de Telemetria ($I_{\text{telemetria}}$):** mede o quanto cada variável monitorada se afasta do valor nominal dentro da faixa operacional esperada, ponderada pelo peso $p_i$ de cada sensor:

$$I_{\text{telemetria}} = 100 - \sum_{i=1}^{n} p_i \cdot \left( \frac{|V_{\text{medido},i} - V_{\text{ideal},i}|}{V_{\text{max},i} - V_{\text{min},i}} \right) \times 100$$

- **Sub-índice de Alarmes ($I_{\text{alarmes}}$):** desconta pontos conforme a quantidade e a gravidade dos alertas registrados nos últimos 30 dias (limitado ao piso zero):

$$I_{\text{alarmes}} = \max\left(0,\; 100 - \left(10 \cdot N_{\text{leves}} + 25 \cdot N_{\text{graves}} + 50 \cdot N_{\text{críticos}}\right)\right)$$


A tabela abaixo ilustra o comportamento da fórmula em três simulações distintas:

| Ativo Simulado | Condição Observada | Sub-índices | Cálculo do AHI | Classificação |
| :--- | :--- | :--- | :--- | :--- |
| **PMV-KM-015** | Telemetria nominal, zero alarmes nos últimos 30 dias e 20% da vida útil consumida. | $I_{\text{tel}} = 100$, $I_{\text{alm}} = 100$, $I_{\text{ida}} = 80$ | $(0,50 \times 100) + (0,35 \times 100) + (0,15 \times 80) =$ **97,0** | Normal |
| **CFTV-KM-080** | Aquecimento moderado no gabinete, 2 alarmes leves e 50% da vida útil decorrida. | $I_{\text{tel}} = 65$, $I_{\text{alm}} = 80$, $I_{\text{ida}} = 50$ | $(0,50 \times 65) + (0,35 \times 80) + (0,15 \times 50) =$ **68,0** | Atenção |
| **Callbox-KM-104** | Queda acentuada de bateria, 1 alarme crítico + 2 graves e 90% da vida útil atingida. | $I_{\text{tel}} = 20$, $I_{\text{alm}} = 0$, $I_{\text{ida}} = 10$ | $(0,50 \times 20) + (0,35 \times 0) + (0,15 \times 10) =$ **11,5** | Crítico |

---

### Frente 3: Arquitetura da Plataforma e Priorização

#### Organização em Camadas (Aprofundamento — Opção C)

A arquitetura do CMA foi estruturada em quatro camadas desacopladas para separar a coleta de campo do processamento analítico e da visualização no CCO:

1. **Camada 1 — Aquisição e Dispositivos ITS:** reúne os equipamentos de pista (CFTV, PMV, SAT, SCA e Callbox) que expõem métricas via protocolos industriais e de rede (Modbus, SIP, RTSP e HTTP/JSON).
2. **Camada 2 — Mensageria e Armazenamento:** um broker MQTT (Eclipse Mosquitto) recebe as mensagens publicadas pelos dispositivos em campo. Os dados de séries temporais seguem para o InfluxDB (ou banco local equivalente na fase de protótipo), enquanto cadastros, regras e ordens de serviço ficam no PostgreSQL.
3. **Camada 3 — Processamento e Inteligência (CMA Core):** serviço responsável por consumir as leituras, atualizar o AHI, cruzar o resultado com a matriz de criticidade e rodar a regressão de tendência de falha.
4. **Camada 4 — Apresentação e Decisão:** interface web (Grafana / React ou Streamlit) integrada ao fluxo de abertura e acompanhamento de Ordens de Serviço.

#### Matriz de Priorização Operacional (Aprofundamento — Opção A)

Um mesmo valor de AHI não representa o mesmo risco em pontos diferentes da rodovia. Uma câmera degradada em um trecho sinuoso de serra, com histórico elevado de acidentes, exige resposta muito mais rápida do que um equipamento semelhante em uma reta de baixo fluxo. Por isso, a decisão final combina a faixa do AHI com a criticidade geográfica do ponto:

| Faixa de Condição (AHI) | Criticidade Baixa (Trecho em Reta) | Criticidade Média (Trecho Urbano) | Criticidade Alta (Serra / Túnel) |
| :--- | :--- | :--- | :--- |
| **Normal (80 a 100)** | Prioridade 4 — Monitoramento contínuo | Prioridade 4 — Monitoramento contínuo | Prioridade 4 — Monitoramento contínuo |
| **Atenção (50 a 79)** | Prioridade 4 — Monitoramento contínuo | Prioridade 3 — Inspeção programada | Prioridade 2 — Manutenção preventiva |
| **Crítico (0 a 49)** | Prioridade 3 — Inspeção programada | Prioridade 2 — Manutenção preventiva | Prioridade 1 — OS emergencial imediata |

---

### Visão do Painel Operacional e Papel da Análise Preditiva

#### Recursos do Painel do CCO

Para apoiar decisões rápidas sem sobrecarregar o operador, a interface proposta concentra quatro recursos principais: um **mapa georreferenciado da rodovia** com marcadores por status (verde, amarelo e vermelho) para identificar *clusters* de falha por trecho; **gráficos de evolução do AHI** ao longo do tempo com a curva projetada de degradação; um **quadro Kanban de Ordens de Serviço** ordenado pela matriz de priorização; e **filtros dinâmicos** por tipo de ativo, rodovia, quilômetro e severidade.

De forma complementar, modelos de análise correlacionam eventos simultâneos em equipamentos vizinhos — por exemplo, queda conjunta de tensão em um CFTV e falha de comunicação em uma SCA no mesmo quilômetro — para diferenciar um defeito pontual de hardware de uma interrupção externa de energia ou fibra óptica no trecho.

#### Estimativa de Vida Útil Restante (RUL) e Apoio Diagnóstico

Além de retratar o estado atual, o CMA aplica uma regressão linear simples sobre a série histórica do AHI dos últimos 60 dias para estimar o tempo restante de vida útil operacional (RUL — *Remaining Useful Life*):

$$y = \beta_0 + \beta_1 \cdot x$$

Nessa relação, $y$ representa o AHI projetado, $x$ corresponde ao tempo em dias e $\beta_1$ indica a taxa diária de variação do índice. Quando $\beta_1$ apresenta inclinação negativa persistente, o sistema calcula em quantos dias o equipamento cruzará o limiar de 50 pontos, permitindo agendar o reparo antes da parada.

---

### Plano de Implementação para a Sprint 2

Na próxima etapa do projeto, o foco deixa de ser apenas a especificação conceitual e passa para a construção de um protótipo funcional capaz de simular telemetria e calcular o AHI em tempo real:

- **Stack selecionada:** Python 3.12 no núcleo de cálculo e simulação; FastAPI ou Flask para exposição da API REST; Eclipse Mosquitto como broker MQTT; PostgreSQL e InfluxDB (com opção de SQLite para testes locais) na persistência; e Streamlit ou Grafana para visualização do painel.
- **Cronograma previsto (4 semanas):**
  - **Semana 1:** modelagem do banco de dados e desenvolvimento dos simuladores de telemetria MQTT para CFTV, PMV e SCA.
  - **Semana 2:** implementação do motor de cálculo do AHI e da rotina de regressão linear de tendência em Python.
  - **Semana 3:** integração completa entre broker MQTT, persistência de dados e regras da matriz de priorização.
  - **Semana 4:** construção do dashboard operacional, testes com cenários de falha simulada e ajustes finais.

---

### Referências Consultadas

1. ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. **ABNT NBR ISO 55000: Gestão de ativos — Visão geral, princípios e termos.** Rio de Janeiro: ABNT.
2. WRITESYS; SV GUIA. **Soluções de dispositivos ITS para monitoramento de rodovias (CFTV, PMV, Callbox e SAT).** Disponível em: <https://svguia.com.br>.
3. ROMIOTTO INSTRUMENTAÇÃO. **Estação meteorológica para rodovias (SCA): princípios de funcionamento e monitoramento.** Disponível em: <https://romiotto.com.br>.
4. PUMATRONIX. **Monitoramento climático e soluções inteligentes em rodovias concessionadas.** Disponível em: <https://pumatronix.com>.
```[cite: 2]
