# Análise de Métricas de Negócio e Eficiência de Marketing: LTV, CAC e ROI

## Descrição do Projeto
Este projeto foi desenvolvido com foco em Inteligência de Negócios e Auditoria de Funis de Conversão para otimizar o desempenho financeiro de uma plataforma digital. O objetivo central foi analisar a rentabilidade das campanhas de aquisição através da avaliação de métricas fundamentais como CAC (Custo de Aquisição de Cliente), LTV (Lifetime Value) e ROMI (Retorno sobre Investimento em Marketing). A análise permitiu diagnosticar gargalos na retenção, segmentar o desempenho por dispositivos e fontes de tráfego, e oferecer recomendações estratégicas para a alocação eficiente do orçamento de marketing.

---

## Tecnologias e Ferramentas Utilizadas
* **Linguagem:** Python
* **Análise e Manipulação de Dados:** Pandas e NumPy
* **Análise Estatística e Métricas de Negócio:** Análise de Coortes (ROMI por Coorte)
* **Ambiente de Desenvolvimento:** Jupyter Notebook

---

## Pipeline de Dados e Metodologia

### 1. Auditoria de Funis de Conversão e Métricas Financeiras
* Processamento e saneamento de grandes volumes de logs de eventos e transações, garantindo a integridade dos dados para o cálculo de métricas críticas.
* Mapeamento da jornada do usuário desde a primeira visita (Source Id) até a conclusão da compra, segmentando os dados por períodos mensais para a criação de coortes.

### 2. Análise de Coortes e Rentabilidade (ROMI)
* Cálculo detalhado do LTV (Lifetime Value) por coorte, identificando o tempo necessário para que o investimento em aquisição de clientes seja recuperado.
* Aplicação de análise de coortes para avaliar o Retorno sobre o Investimento em Marketing (ROMI), diferenciando o desempenho de diferentes grupos de usuários ao longo do tempo de vida na plataforma.

### 3. Segmentação e Comportamento de Usuário
* Análise comparativa entre diferentes dispositivos (Desktop vs. Mobile), revelando diferenças significativas na propensão de conversão e valor médio gasto.
* Investigação do comportamento de conversão (tempo entre primeiro acesso e primeira compra), identificando a velocidade de entrada do usuário no funil de vendas.

---

## Principais Insights & Impacto de Negócio
* **Otimização de Dispositivo:** A análise de LTV evidenciou que usuários de Desktop apresentam um valor de vida útil superior. Recomendou-se, portanto, a realocação de fatias orçamentárias de campanhas mobile para desktop, visando aumentar o retorno sobre cada usuário adquirido.
* **Conversão Rápida:** O tempo mediano entre o primeiro acesso e a primeira compra é baixo, indicando que a estratégia de marketing deve focar em mensagens de conversão direta e urgência, evitando o desperdício de investimento em etapas longas de consideração.
* **Fricção na Recorrência:** O fator de adesão mensal (recorrência) apresentou índices abaixo das metas corporativas. Sugeriu-se o fortalecimento de estratégias de CRM (e-mail marketing e notificações push) para elevar o LTV e tornar o serviço um hábito, não apenas uma transação pontual.
* **Blindagem de Decisão:** O uso de ROMI por coorte evitou conclusões equivocadas que poderiam surgir de uma análise rasa apenas no primeiro mês de compra, garantindo que o orçamento de marketing seja investido apenas em fontes de tráfego que comprovem retorno sustentável a longo prazo.

---

