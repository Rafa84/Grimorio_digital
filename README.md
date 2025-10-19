# 🧙 Grimório Digital

### Sistema Autônomo de Curadoria de Conhecimento com IA

> Transforme suas conversas com múltiplas IAs (ChatGPT, Claude, Gemini) em um grimório digital pesquisável, classificado semanticamente e organizado automaticamente via LLM local.

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![Ollama](https://img.shields.io/badge/Ollama-Qwen_2.5:14b-green.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-production-success.svg)

---

## 🌟 O Problema

Depois de meses usando ChatGPT, Claude e Gemini para:
- Brainstorming de projetos
- Resolução de problemas técnicos
- Planejamento de sistemas
- Desenvolvimento de ideias

Você acaba com:
- ❌ JSONs gigantes desorganizados
- ❌ HTMLs difíceis de navegar (Gemini)
- ❌ Formatos diferentes por IA
- ❌ Conhecimento valioso perdido no tempo
- ❌ Impossível encontrar aquela conversa de 3 meses atrás

---

## 🎯 A Solução: Grimório Digital

Um **sistema enterprise de knowledge management** que:

```mermaid
graph LR
    A[Multi-Source] --> B[Padronização]
    B --> C[Classificação IA]
    C --> D[Markdown + YAML]
    D --> E[Organização Temática]
    E --> F[Resumos Automáticos]
    F --> G[Obsidian Graph]
```

### ✨ **Pipeline Completo:**

1. **00_Padronizar_Bases** → Converte JSON/HTML → Formato universal
2. **01_Conversas_Unificadas** → Consolida tudo → Base única
3. **02_Classificar_Qwen** → IA local analisa → Tema + Sentimento + Tags
4. **03_Exportar_MD** → Gera Markdowns → YAML + conteúdo formatado
5. **04_Revisao_Fallback** → Organiza por tema → Pastas estruturadas
6. **05_Resumo_Tematico** → IA gera síntese → Resumo por tema

---

## 🛠️ Stack Técnica

- **Python 3.11+** - Pipeline ETL modular
- **Ollama + Qwen 2.5:14b** - LLM local (privacidade total)
- **BeautifulSoup4 + lxml** - Parse HTML (Gemini)
- **PyYAML** - Frontmatter estruturado
- **Obsidian** - Visualização em knowledge graph
- **Zero dependências pesadas** - Leve e rápido

---

## 📁 Estrutura do Projeto

```
GrimorioDigital/
├── base_raw/                    # 📦 Dados originais 
│   ├── GPT/
│   ├── Claude/
│   └── Gemini/
│
├── base_padronizada/            # 📊 JSONs uniformes
│   ├── GPT/
│   ├── Claude/
│   └── Gemini/
│
├── resultados/
│   ├── base_unificada.json      # 🔗 Base consolidada
│   ├── base_classificada.json   # 🧠 Com análise IA
│   ├── conversas_md/            # 📄 Markdowns individuais
│   ├── temas/                   # 📂 Organizado por tema
│   │   ├── inteligencia_artificial/
│   │   │   ├── Resumo_Inteligencia_Artificial.md
│   │   │   ├── 001_Agentes_Autonomos.md
│   │   │   └── 042_Pipeline_ETL.md
│   │   ├── engenharia_dados/
│   │   └── outros/
│   └── index_conversas.json     # 📋 Índice global
│
├── logs/                        # 📝 Logs de execução
│   ├── padronizacao.log
│   ├── unificacao.log
│   ├── classificacao_qwen.log
│   ├── exportacao_md_qwen.log
│   ├── revisao_fallback_titulos.log
│   └── resumo_tematico_qwen.log
│
├── processamento/
│   ├── adaptadores/             # 🔌 Conversores modulares
│   │   ├── adapta_gpt.py
│   │   ├── adapta_claude.py
│   │   ├── adapta_gemini.py
│   │   └── README.md
│   ├── 00_Padronizar_Bases.py
│   ├── 01_Conversas_Unificadas_Grimorio.py
│   ├── 02_Classificar_Qwen.py
│   ├── 03_Exportar_MD_Grimorio.py
│   ├── 04_Revisao_Fallback_Titulos.py
│   └── 05_Resumo_Tematico_Qwen.py
│
├── README.md
├── ARCHITECTURE.md
├── CONTRIBUTING.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

## 🚀 Como Usar

### 1️⃣ **Pré-requisitos**

```bash
# Python 3.11+
python --version

# Ollama instalado e rodando
ollama --version

# Baixar modelo Qwen
ollama pull qwen2.5:14b
```

### 2️⃣ **Instalação**

```bash
# Clone o repositório
git clone https://github.com/Rafa84/grimorio_digital.git
cd grimorio_digital

# Instale dependências
pip install -r requirements.txt

# Configure os caminhos (edite os scripts conforme sua estrutura)
```

### 3️⃣ **Exportar Conversas**

**ChatGPT:**
1. Settings → Data Controls → Export data
2. Baixe o `conversations.json`
3. Coloque em `base_raw/GPT/`

**Claude:**
1. Settings → Export conversations
2. Salve os JSONs em `base_raw/Claude/`

**Gemini:**
1. Export como HTML (ou JSON se disponível)
2. Coloque em `base_raw/Gemini/`

### 4️⃣ **Executar Pipeline**

```bash
# 1. Padronizar (converte tudo para formato universal)
python processamento/00_Padronizar_Bases.py

# 2. Unificar (consolida em base única)
python processamento/01_Conversas_Unificadas_Grimorio.py

# 3. Classificar (análise semântica via Qwen local)
python processamento/02_Classificar_Qwen.py

# 4. Exportar (gera Markdowns com YAML)
python processamento/03_Exportar_MD_Grimorio.py

# 5. Organizar (cria pastas por tema)
python processamento/04_Revisao_Fallback_Titulos.py

# 6. Resumir (gera síntese de cada tema)
python processamento/05_Resumo_Tematico_Qwen.py
```

### 5️⃣ **Abrir no Obsidian**

1. Open folder as vault → Selecione `resultados/temas/`
2. Ative o **Graph View** (Ctrl/Cmd + G)
3. 🎉 Seu knowledge graph está pronto!

---

## 📊 Exemplo de Output

### **Markdown Gerado:**

```markdown
---
id: conv_0045
source: gpt
arquivo_origem: 2025_10_19_conversations.json
data: 2025-10-19 10:22:00
title: "Pipeline ETL com Airflow"
tema: engenharia_de_dados
sentimento: positivo
tags: [python, airflow, etl, automacao]
---

**👤 Miranda:**
Preciso criar um pipeline ETL que processa dados diários...

**🤖 Sage:**
Perfeito! Vamos montar isso com Airflow...
```

### **Resumo Temático (Auto-gerado):**

```markdown
# 🧭 Resumo do Tema: Engenharia de Dados

Este tema concentra discussões sobre pipelines de dados,
automação de ETL, ferramentas como Airflow, Pandas e 
integração com bancos de dados. As conversas abordam
desde conceitos básicos até implementações complexas
de sistemas de processamento em larga escala.

## 📜 Conversas relacionadas:

- [[001_Pipeline_ETL_Airflow.md]]
- [[023_Dashboard_Streamlit.md]]
- [[067_Integracao_Databricks.md]]
```

---

## 🧠 Arquitetura e Decisões de Design

### **1. Por que Formato Universal?**

```json
{
  "source": "gpt|claude|gemini",
  "version": "1.0",
  "conversations": [
    {
      "id": "unique_id",
      "title": "Título",
      "timestamp": 1698765432.0,
      "messages": [
        {
          "role": "user|assistant",
          "author": "Miranda|Sage|Claude|Gemini",
          "content": "texto",
          "metadata": {"type": "text|audio|file"}
        }
      ]
    }
  ]
}
```

✅ **Consistência** - Uma estrutura, múltiplas fontes  
✅ **Extensibilidade** - Fácil adicionar nova IA  
✅ **Versionamento** - Suporta evolução do formato  
✅ **Rastreabilidade** - Sempre sabe a origem  

### **2. Por que Adaptadores?**

```python
ADAPTADORES = {
    "GPT": adapta_gpt.converter,
    "Claude": adapta_claude.converter,
    "Gemini": adapta_gemini.converter
}
```

✅ **Separação de responsabilidades**  
✅ **Testabilidade** isolada  
✅ **Manutenção** localizada  
✅ **Novo adaptador** = 1 arquivo  

### **3. Por que Qwen Local?**

- ✅ **Privacidade total** - Dados não saem da máquina
- ✅ **Sem custos** de API
- ✅ **Classificação semântica** precisa
- ✅ **Controle total** do modelo

---

## 🎓 Aprendizados Técnicos

### **Desafios Superados:**

1. **Parse de 3 formatos diferentes**
   - GPT: JSON com estrutura `mapping` aninhada
   - Claude: JSON com `chat_messages`
   - Gemini: HTML com divs customizadas

2. **Classificação semântica confiável**
   - Timeout e retry automáticos
   - Checkpoints de segurança
   - Fallback para casos de erro

3. **Organização escalável**
   - Sistema de temas dinâmico
   - Índice global consolidado
   - Links bidirecionais automáticos

4. **Resiliência**
   - Logs completos por etapa
   - Validação de integridade
   - Remoção de duplicatas

---

## 🔮 Roadmap Futuro

### 🟢 **Fase 1 (Atual)**
- ✅ Multi-source ETL (GPT, Claude, Gemini)
- ✅ Classificação via Qwen local
- ✅ Organização temática automática
- ✅ Resumos por tema
- ✅ Integração Obsidian

### 🟡 **Fase 2 (Próxima)**
- [ ] Busca semântica com embeddings (ChromaDB)
- [ ] Dashboard Streamlit (analytics)
- [ ] API REST (consulta programática)
- [ ] Export para Notion
- [ ] Agendamento automático (Airflow)

### 🔴 **Fase 3 (Futuro)**
- [ ] Plugin Obsidian nativo
- [ ] Mobile app (consulta)
- [ ] Multi-user (vários grimórios)
- [ ] Sincronização cloud
- [ ] Agente consultor (Q&A sobre conteúdo)

---

## 🤔 FAQ

**P: Por que não usar ChatGPT para classificação?**  
R: Privacidade! Qwen roda 100% local. Seus dados nunca saem da máquina.

**P: Funciona com outras IAs além de GPT/Claude/Gemini?**  
R: Sim! Basta criar um novo adaptador. Veja `adaptadores/README.md`.

**P: Quanto espaço em disco ocupa?**  
R: ~50-100MB para base_unificada. ~200-300MB com todos os Markdowns.

**P: Precisa de GPU?**  
R: Recomendado para Qwen, mas funciona em CPU (mais lento).

**P: Qwen 14B é muito pesado?**  
R: Use `qwen2.5:7b` se tiver RAM limitada. Resultados ainda são bons.

**P: Como adicionar nova fonte de dados?**  
R: Crie adaptador em `adaptadores/adapta_nova_ia.py` seguindo o padrão.

---

## 🏆 Por Que Este Projeto é Diferente

| Projeto Comum | Grimório Digital |
|---------------|------------------|
| Dataset estático | Dados pessoais vivos |
| Uma fonte | Multi-source (3 IAs) |
| Classificação manual | IA semântica local |
| Sem organização | Temas + resumos automáticos |
| API comercial | 100% local e privado |
| Resultado isolado | Knowledge graph navegável |
| Portfólio fake | Uso diário real |

---

## 📝 Citação

Se usar este projeto, cite:

```
Miranda, R. L. (2025). Grimório Digital: Sistema Autônomo de Curadoria
de Conhecimento Multi-IA com Classificação Semântica Local.
GitHub: https://github.com/Rafa84/grimorio_digital
```

---

## 📄 Licença

MIT License - Sinta-se livre para usar, modificar e distribuir.

---

## 🙏 Agradecimentos

- **ChatGPT, Claude, Gemini** - Pelas conversas que geraram conhecimento
- **Ollama + Qwen** - Por democratizar LLMs locais
- **Obsidian** - Pelo melhor knowledge management tool
- **Comunidade Python** - Pela stdlib incrível

---

## 📬 Contato

**Rafael Lintener Miranda**  
🌐 [LinkedIn]([https://www.linkedin.com/in/miranda-rafael/])  
📧 rafael.mirandaeq@gmail.com  
🐙 [GitHub](https://github.com/Rafa84)

---

<div align="center">

**⭐ Se este projeto te ajudou, considere dar uma estrela!**

*Construído com 🧙 por alguém que acredita que conhecimento deve ser organizado, não perdido.*

**"Um diário neural técnico e emocional, criado por engenheiro e movido por IA local."**

</div>
