# Sistema de Solicitação de Vagas - Análise de ROI

Sistema web completo para solicitação de novas vagas com análise financeira automatizada de ROI (Return on Investment) e Payback.

## 🎯 Funcionalidades

### 📋 Informações Básicas
- Título da vaga e área/departamento
- Dados do solicitante
- Justificativa detalhada da contratação

### ⚠️ Diagnóstico do Problema
- Identificação de KPIs comprometidos (com campo descritivo)
- Análise de sobrecarga de trabalho
- Campo detalhado para análise de workload atual e previsto

### 💰 Dados Financeiros
- Salário mensal bruto
- Benefícios mensais
- Encargos trabalhistas (%)
- Custos de onboarding
- Data prevista de início

### 📊 Projeção de Retorno
- Tipo de retorno: Receita, Economia (Saving) ou Misto
- Valores mensais estimados
- Período de ramp-up (adaptação)
- Produtividade durante período de adaptação

### 🎯 KPIs Estratégicos (Pré-definidos)
1. **TTV (Total de Vendas)** - Valor atual vs Previsão
2. **Take Rate** - % atual vs Previsão
3. **Margem de Contribuição I** - % atual vs Previsão
4. **Margem de Contribuição II** - % atual vs Previsão

### 📊 KPIs Operacionais
- Adicionar KPIs operacionais customizados
- Sistema dinâmico de adição/remoção
- Campos para situação atual, meta e impacto esperado

### 📝 Racionalização Financeira
- Campo para análise financeira detalhada
- Premissas e justificativas dos cálculos
- Cenários e riscos considerados

## 💡 Cálculos Automáticos

O sistema calcula automaticamente:

- ✅ **Custo Total Mensal** (salário + benefícios + encargos)
- ✅ **Custo Anual**
- ✅ **Retorno Mensal Projetado**
- ✅ **Resultado Mensal Líquido**
- ✅ **Payback** (tempo para recuperar investimento)
- ✅ **ROI 12 meses** (retorno sobre investimento em 1 ano)
- ✅ **ROI 24 meses** (retorno sobre investimento em 2 anos)
- ✅ **Retorno Acumulado** (12 meses)

### 📈 Análise de Viabilidade

O sistema gera automaticamente um **resumo executivo** com:
- Avaliação da viabilidade financeira
- Análise do período de payback
- Interpretação dos indicadores de ROI
- Recomendações baseadas nos resultados

## 🎨 Interface

- Design moderno e profissional
- Totalmente responsivo (funciona em desktop, tablet e mobile)
- Campos com prefixos R$ e sufixos % visualmente destacados
- Validação em tempo real
- Feedback visual imediato

## 📤 Exportação

- **PDF**: Exportar relatório completo (via impressão do navegador)
- **JSON**: Exportar todos os dados estruturados para integração com outros sistemas

## 🚀 Como Usar

### Hospedagem Local

1. Faça o download do arquivo `sistema-rh-vagas.html` ou `index.html`
2. Abra o arquivo em qualquer navegador moderno
3. Não requer instalação ou servidor

### GitHub Pages

1. Crie um repositório no GitHub
2. Faça upload do arquivo `index.html`
3. Ative o GitHub Pages nas configurações do repositório
4. Acesse via: `https://seu-usuario.github.io/nome-do-repo/`

### Uso do Sistema

1. Preencha todos os campos obrigatórios (marcados com *)
2. Adicione os KPIs estratégicos com valores atuais e projetados
3. Adicione KPIs operacionais adicionais se necessário
4. Forneça a racionalização financeira detalhada
5. Clique em "📊 Calcular ROI e Payback"
6. Analise os resultados no painel de viabilidade financeira
7. Exporte em PDF ou JSON conforme necessário

## 🔧 Tecnologias

- HTML5
- CSS3 (com variáveis CSS)
- JavaScript puro (sem dependências)
- Fontes: IBM Plex Sans e JetBrains Mono (via Google Fonts)

## 📱 Compatibilidade

- ✅ Chrome/Edge (versões recentes)
- ✅ Firefox (versões recentes)
- ✅ Safari (versões recentes)
- ✅ Opera (versões recentes)
- ✅ Dispositivos móveis (iOS e Android)

## 🎯 Casos de Uso

- Solicitação formal de novas vagas
- Apresentação para comitê de aprovação de headcount
- Análise de viabilidade de expansão de equipe
- Justificativa financeira para contratações
- Planejamento orçamentário de RH
- Documentação de processos seletivos

## 📊 Exemplo de Cálculo

**Entrada:**
- Salário: R$ 8.000,00
- Benefícios: R$ 1.500,00
- Encargos: 80%
- Onboarding: R$ 5.000,00
- Receita Mensal: R$ 25.000,00
- Tempo de Ramp-up: 3 meses
- Produtividade no Ramp-up: 50%

**Saída:**
- Custo Mensal: R$ 15.900,00
- Payback: ~8 meses
- ROI 12 meses: +47%
- ROI 24 meses: +147%

## 📝 Estrutura de Dados JSON

```json
{
  "titulo": "Analista de Vendas Sênior",
  "area": "vendas",
  "solicitante": "João Silva",
  "email": "joao@empresa.com",
  "kpisEstrategicos": {
    "ttv": {
      "atual": "1000000",
      "previsao": "1300000"
    },
    "takeRate": {
      "atual": "15",
      "previsao": "18"
    }
  },
  "diagnostico": {
    "comprometimentoKPI": "sim",
    "kpiComprometido": "Taxa de conversão está abaixo da meta...",
    "sobrecargaTrabalho": "sim",
    "workloadAnalise": "Equipe atual trabalha 120% da capacidade..."
  },
  "resultados": {
    "custoMensal": "R$ 15.900,00",
    "payback": "8 meses",
    "roi12": "47,17%",
    "roi24": "147,17%"
  }
}
```

## 🤝 Contribuindo

Sugestões de melhorias são bem-vindas! Sinta-se à vontade para:
- Reportar bugs
- Sugerir novas funcionalidades
- Melhorar a documentação
- Enviar pull requests

## 📄 Licença

Este sistema é fornecido "como está", sem garantias de qualquer tipo.

## 👨‍💻 Suporte

Para dúvidas ou suporte, entre em contato através das issues do GitHub.

---

**Desenvolvido com ❤️ para otimizar processos de RH**
