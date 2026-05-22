# ChargeGrid Intelligence - Gestão Eficiente de Eletropostos Comerciais

## Descrição do Projeto
O **ChargeGrid Intelligence** é uma solução de software e arquitetura lógica desenvolvida para o ecossistema **GoodWe**, focada no gerenciamento inteligente de infraestruturas de recarga de veículos elétricos (VEs) em ambientes comerciais.

O foco central do projeto é otimizar o consumo energético, garantir a sustentabilidade da rede e viabilizar a transição para a eletromobilidade sem sobrecarregar a matriz elétrica local.

---

## Equipe / Integrantes

**Grupo:** Untitled

- **Pedro Arthur Campos Reis** — RM: 569913
- **Eduardo Novaki Campos Coelho** — RM: 572649
- **Gabriel dos Santos Siqueira** — RM: 572200
- **Aline Medri Marcolino** — RM: 569349
- **Luis Fernando de Azevedo** — RM: 574167

---

## Problema e Justificativa

A expansão acelerada da eletromobilidade em frotas e comércios impõe um desafio crítico: o impacto severo na infraestrutura elétrica local durante horários de pico.

### Desafios Identificados

- **Sobrecarga na Rede:** a recarga simultânea de múltiplos veículos pode exceder a capacidade dos transformadores comerciais existentes, exigindo reformas físicas caras (CAPEX elevado).

- **Desperdício Energético:** falta de integração com fontes de energia limpa locais, fazendo com que os veículos sejam alimentados prioritariamente pela rede elétrica pública em horários onde a tarifa de energia é mais alta e poluente.

- **Incompatibilidade de Sistemas:** ausência de padrões abertos de comunicação, gerando barreiras para a escalabilidade dos eletropostos.

A justificativa para o desenvolvimento deste projeto reside na necessidade de transformar um hardware de carregamento passivo em um **ativo inteligente de gestão de energia**, garantindo a viabilidade técnica e financeira da mobilidade verde.

---

## Proposta de Solução

A solução proposta consiste no desenvolvimento de uma plataforma de gerenciamento dividida em dois eixos arquiteturais principais de software:

### 1. Módulo de Gestão de Carga (Controle de Demanda Dinâmico)
Um algoritmo de *Smart Charging* que monitora ativamente a carga total da edificação.

Quando o consumo predial atinge um limite crítico, o sistema reduz ou redistribui temporariamente a potência enviada aos veículos, evitando picos de demanda e multas contratuais com a concessionária.

### 2. Módulo de Interoperabilidade (Protocolos Abertos)
Baseado no protocolo **OCPP 2.0.1**, o ecossistema elimina sistemas proprietários fechados, permitindo uma comunicação unificada, segura e escalável entre a nuvem e os carregadores.

---

## Fundamentos de Energias Renováveis e Sustentabilidade

As escolhas tecnológicas do ChargeGrid Intelligence são justificadas diretamente pelos princípios de sustentabilidade e eficiência energética:

- **Integração Fotovoltaica Real-Time:** o sistema se conecta nativamente aos inversores solares da GoodWe. Com isso, prioriza o carregamento dos veículos nos momentos de máxima geração solar local (geração distribuída), minimizando o uso da energia da rede pública.

- **Peak Shaving (Suavização de Picos):** ao controlar dinamicamente a demanda energética dos eletropostos, o sistema reduz o estresse sobre a rede elétrica coletiva. Isso evita o acionamento de usinas termelétricas complementares durante horários de pico, diminuindo indiretamente as emissões de CO₂.

- **Eficiência do Quilowatt-hora (kWh):** evita desperdícios por dissipação térmica através do balanceamento inteligente de carga, aproveitando o máximo potencial da energia limpa gerada.

---

## Impactos Esperados

- **Econômico (Negócios):** redução da necessidade de investimentos em infraestrutura pesada, como transformadores e cabeamento, além da eliminação de multas por ultrapassagem de demanda contratada.

- **Ambiental (Sustentabilidade):** maximização do uso de energia solar e mitigação da pegada de carbono associada à recarga de frotas comerciais.

- **Operacional (Técnico):** alta disponibilidade dos pontos de recarga (*uptime*) e manutenção preditiva facilitada por telemetria constante.

---

## Tecnologias Utilizadas

- **Protocolos de Comunicação:** OCPP 2.0.1 (*Open Charge Point Protocol*) para interoperabilidade de redes.

- **Linguagem Base de Automação:** Python para algoritmos de simulação e análise de dados de carga.

- **Padrões de Interface:** ISO 15118 para suporte futuro à tecnologia *Plug & Charge*.

- **Arquitetura de Sistemas:** conceitos de Sistemas Distribuídos e Internet das Coisas (IoT) aplicados ao monitoramento energético.
