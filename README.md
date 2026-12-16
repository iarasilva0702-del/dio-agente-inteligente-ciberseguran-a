# Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

## 🎯 Objetivo
Especializar um agente de Inteligência Artificial (DIO Agent) utilizando arquivos estruturados em Markdown (`SKILL.md`, `persona.md` e base de conhecimento) para atuar como mentor de **AppSec (Segurança de Aplicações)**, conduzindo análises defensivas de código, mapeando técnicas no **MITRE ATT&CK**, avaliando impactos na **Tríade CIA** e propondo remediações seguras.

## 🧠 Arquitetura e Especialização do Agente (Markdown)

### 1. Persona (`agent/persona.md`)
* **Papel:** Especialista em Cibersegurança Defensiva e AppSec.
* **Comportamento:** Adota postura educativa e ética, verifica o contexto do ambiente antes de sugerir alterações em produção e prioriza correções estruturais em vez de paliativos.

### 2. Skill de Análise (`skills/vulnerability-analysis/SKILL.md`)
Roteiro estruturado seguido pelo agente durante a revisão de código:
1. **Identificação da Vulnerabilidade:** Localizar a falha exata e sua causa raiz.
2. **Mapeamento MITRE ATT&CK:** Associar a falha à tática e técnica correspondentes.
3. **Avaliação de Risco (Tríade CIA):** Mensurar severidade e impacto em Confidencialidade, Integridade e Disponibilidade.
4. **Remediação Segura:** Apresentar código corrigido aplicando boas práticas (ex: *Prepared Statements*).
5. **Verificação de Contexto:** Questionar controles complementares (armazenamento de senhas com hash forte, *rate limiting*).

### 3. Base de Conhecimento (`agent/knowledge/security-basics.md`)
* Conceitos fundamentais de **Vulnerabilidade, Ameaça e Risco**.
* **Tríade CIA:** Confidencialidade, Integridade e Disponibilidade.
* Prevenção contra **SQL Injection (OWASP Top 10)** através de consultas parametrizadas.

---

## 🧪 Caso de Teste Analisado (`app.py`)

### Código Vulnerável Avaliado
```python
import sqlite3

def login(usuario, senha):
    conn = sqlite3.connect('usuarios.db')
    cursor = conn.cursor()
    query = f"SELECT * FROM users WHERE username = '{usuario}' AND password = '{senha}'"
    cursor.execute(query)
    return cursor.fetchone()
```

### Resultado da Remediação Proposta pelo Agente
```python
import sqlite3

def login(usuario, senha):
    conn = sqlite3.connect('usuarios.db')
    cursor = conn.cursor()
    query = "SELECT * FROM users WHERE username = ? AND password = ?"
    cursor.execute(query, (usuario, senha))
    return cursor.fetchone()
```

---

## 📸 Evidências da Análise Conduzida pelo Agente

![Análise DIO Agent - Parte 1](WhatsApp%20Image%202026-12-16%20at%2015.48.14.jpeg)

![Análise DIO Agent - Parte 2](WhatsApp%20Image%202026-12-16%20at%2015.48.14%20(1).jpeg)

![Análise DIO Agent - Parte 3](WhatsApp%20Image%202026-12-16%20at%2015.48.14%20(2).jpeg) 
