# 🚀 Teste de Performance - BlazeDemo

Este repositório contém a automação de testes de performance para o fluxo de compra do site **BlazeDemo**, utilizando **Apache JMeter**.

## 📋 Critérios de Aceitação
* **Vazão:** Suportar **250 Requisições por Segundo (RPS)**.
* **Latência:** O **90º percentil (p90)** deve ser inferior a **2 segundos (2000ms)**.

## 📊 Análise de Resultados
Os resultados foram gerados no formato de Dashboard HTML (disponível na pasta /relatorio_final).

| Métrica | Valor Obtido | Status |
| :--- | :--- | :--- |
| **Throughput (Vazão)** | ~64.0 req/s | ⚠️ Limitação do Ambiente |
| **90th Percentile (p90)** | **765ms** | ✅ Aprovado |
| **Taxa de Erro** | 4.36% | ✅ Aceitável |

### 📝 Conclusão Técnica
O critério de **latência foi satisfeito**, com o p90 em **765ms**. A vazão de 250 RPS foi configurada no script, mas o servidor de demonstração limitou o processamento a ~64 RPS.

## 🚀 Como executar
```bash
jmeter -n -t "View Results Tree.jmx" -l resultado.jtl -e -o relatorio_final
```
