# Sistema de Solicitação de Vagas - Análise de ROI

Sistema web completo para solicitação de novas vagas com análise financeira automatizada de ROI (Return on Investment), Payback e correlação com KPIs estratégicos.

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
- **Layout otimizado**: Prefixos R$ e sufixos % em caixas separadas (não sobrepõem os números)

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

## 📈 Correlação de KPIs Estratégicos (NOVO!)

O sistema agora mostra automaticamente a **correlação e impacto** nos KPIs estratégicos:

- **Comparação Visual**: Valor atual → Valor previsto
- **Variação Absoluta**: Quanto vai aumentar/diminuir
- **Variação Percentual**: % de mudança
- **Indicadores Visuais**: Setas (↗ crescimento, ↘ redução) e cores (verde positivo, vermelho negativo)
- **Cards Profissionais**: Design intuitivo para apresentações

### Exemplo de Correlação:
```
TTV - Total de Vendas
Atual: R$ 1.000.000,00  →  Previsão: R$ 1.300.000,00
+R$ 300.000,00 (+30,00%)

Take Rate
Atual: 15%  →  Previsão: 18%
+3,00 p.p. (+20,00%)
```

## 🧮 Memória de Cálculo Detalhada

O relatório apresenta **todas as contas passo a passo**:

### 1. Custo Mensal Total
```
Salário Bruto: R$ 8.000,00
+ Benefícios: R$ 1.500,00
+ Encargos (80%): R$ 8.000,00 × 80% = R$ 6.400,00
= Custo Mensal Total: R$ 15.900,00
```

### 2. Custo Anual
```
R$ 15.900,00 × 12 meses
= R$ 190.800,00
```

### 3. ROI em 12 meses
```
Custo Total (12m): R$ 5.000,00 (onboarding) + R$ 190.800,00 = R$ 195.800,00
Retorno Total (12m): R$ 262.500,00
Fórmula: ((Retorno - Custo) ÷ Custo) × 100
= ROI 12 meses: 34,07%
```

### 4. Payback
```
Tempo necessário para o retorno acumulado igualar o custo acumulado
= 8 meses
```

## 📊 Análise de Viabilidade

O sistema gera automaticamente um **resumo executivo** com:
- Avaliação da viabilidade financeira
- Análise do período de payback
- Interpretação dos indicadores de ROI
- Recomendações baseadas nos resultados

## 🎨 Interface

- Design moderno e profissional
- Totalmente responsivo (funciona em desktop, tablet e mobile)
- Campos com prefixos R$ e sufixos % em caixas separadas (não sobrepõem)
- Validação em tempo real
- Feedback visual imediato
- Animações suaves

## 📤 Exportação

- **PDF**: Exportar relatório completo (via impressão do navegador - Ctrl+P)
- **JSON**: Exportar todos os dados estruturados para integração com outros sistemas

## 🚀 Como Usar

### Hospedagem Local

1. Faça o download do arquivo `index.html`
2. Abra o arquivo em qualquer navegador moderno
3. Não requer instalação ou servidor

### GitHub Pages

1. Crie um repositório no GitHub
2. Faça upload do arquivo `index.html`
3. Ative o GitHub Pages nas configurações do repositório
4. Acesse via: `https://seu-usuario.github.io/nome-do-repo/`

### Uso do Sistema

1. Preencha todos os campos obrigatórios (marcados com *)
2. Preencha os KPIs estratégicos com valores atuais e projetados
3. Adicione KPIs operacionais adicionais se necessário
4. Forneça a racionalização financeira detalhada
5. Clique em "📊 Calcular ROI e Payback"
6. Analise os resultados:
   - Indicadores financeiros (ROI, Payback, Custos)
   - **Correlação de KPIs** (valores atuais vs previstos)
   - Memória de cálculo completa
   - Resumo executivo
7. Exporte em PDF ou JSON conforme necessário

## 🔧 Tecnologias

- HTML5
- CSS3 (com variáveis CSS e animações)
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
- **Demonstração de impacto em KPIs estratégicos**

## 📊 Exemplo de Cálculo Completo

**Entrada:**
- Salário: R$ 8.000,00
- Benefícios: R$ 1.500,00
- Encargos: 80%
- Onboarding: R$ 5.000,00
- Receita Mensal: R$ 25.000,00
- Tempo de Ramp-up: 3 meses
- Produtividade no Ramp-up: 50%

**KPIs Estratégicos:**
- TTV Atual: R$ 1.000.000,00 → Previsão: R$ 1.300.000,00
- Take Rate Atual: 15% → Previsão: 18%

**Saída:**
- Custo Mensal: R$ 15.900,00
- Payback: 8 meses
- ROI 12 meses: +34,07%
- ROI 24 meses: +45,51%
- **Impacto TTV: +R$ 300.000,00 (+30%)**
- **Impacto Take Rate: +3 p.p. (+20%)**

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
    },
    "margemContribuicaoI": {
      "atual": "25",
      "previsao": "30"
    },
    "margemContribuicaoII": {
      "atual": "18",
      "previsao": "22"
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
    "roi12": "34,07%",
    "roi24": "45,51%"
  }
}
```

## ✨ Novidades da Versão Atual

- ✅ **Correlação automática de KPIs** estratégicos com variação absoluta e percentual
- ✅ **Layout otimizado** para campos monetários (R$ não sobrepõe mais)
- ✅ **Memória de cálculo completa** passo a passo
- ✅ **Cards visuais** para impacto em KPIs
- ✅ **Validação robusta** com mensagens de erro claras
- ✅ **Exportação completa** em JSON incluindo KPIs e diagnóstico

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

**Desenvolvido com ❤️ para otimizar processos de RH e análise de investimento em talentos**

**Versão:** 2.0  
**Última atualização:** 2025
