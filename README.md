# ♻️ EcoGestão Alimentar — Campanha Cabazes de Natal (Banco Alimentar de Viseu)

Aplicação web desenvolvida como **Atividade Extensionista V** do curso de **Engenharia de Software** (Gran Faculdade), concebida para apoiar em paralelo as atividades de voluntariado na campanha de recolha de alimentos do **Banco Alimentar Contra a Fome (Banco Alimentar de Viseu)** para a montagem dos **Cabazes de Natal** (cestas básicas) destinados a famílias em situação de carência alimentar.

## 🎯 Alinhamento com a Agenda 2030 (ONU)
* **ODS 12 — Consumo e Produção Responsáveis (Meta 12.3):** Combate ao desperdício alimentar por meio da triagem digital por data de validade (método FEFO — *First Expired, First Out*) e monitorização em quilogramas dos alimentos recuperados.
* **ODS 2 — Fome Zero e Agricultura Sustentável:** Apoio logístico e organizacional à distribuição de cabazes alimentares essenciais para famílias vulneráveis durante o período natalício.

## 🚀 Funcionalidades Principais
* **Registo Rápido de Lotes Arrecadados:** Cadastro por alimento, categoria, peso total (kg), data de validade e prioridade de expedição.
* **Painel de Indicadores e Estimativa de Cabazes:** Contabilização em tempo real do total de lotes, peso total arrecadado (kg), lotes prioritários e estimativa automática de **Cabazes de Natal** (~15 kg por família).
* **Gráfico Analítico em Tempo Real:** Visualização gráfica da distribuição dos alimentos arrecadados por categoria (Chart.js).
* **Exportação para Planilha Excel (`.xlsx`) e Ficha Impressa/PDF:** Geração instantânea de planilha Excel com duas abas (*Inventário Campanha* e *Resumo Validação*) para auditoria, validação junto à coordenação e impressão de relatórios.

## 🛠️ Tecnologias Utilizadas
* **HTML5**, **CSS3** (com folha de estilo dedicada para impressão) e **JavaScript (ES6+)**
* **Web Storage API (`localStorage`)** para persistência local sem custos de servidor
* **SheetJS (`xlsx`)** para exportação nativa de planilhas Excel
* **Chart.js** para geração de gráficos dinâmicos
* **GitHub & GitHub Pages** para versionamento e hospedagem gratuita