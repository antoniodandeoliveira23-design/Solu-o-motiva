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
