# 🤖 IA Multi-Modelos

Uma forma **super fácil** de usar diferentes modelos de IA (OpenAI, Claude, Google Gemini, Ollama) em um único projeto Python.

## ✨ Características

- ✅ Suporte para **múltiplos modelos de IA**
- ✅ Interface web **bonita e intuitiva**
- ✅ Uso **fácil e direto**
- ✅ Suporte para IA **local (Ollama)**
- ✅ Chat com **todos os modelos ao mesmo tempo**

## 📋 Modelos Suportados

| Modelo | Descrição | Chave Necessária |
|--------|-----------|-----------------|
| **OpenAI** | GPT-3.5, GPT-4 | `OPENAI_API_KEY` |
| **Claude** | Anthropic Claude | `ANTHROPIC_API_KEY` |
| **Google Gemini** | Google Generative AI | `GOOGLE_API_KEY` |
| **Ollama** | IA Local (grátis) | Nenhuma* |

*Ollama requer instalação local

## 🚀 Início Rápido

### 1. Clonar e configurar ambiente

```bash
# Clonar repositório
git clone <seu-repo>
cd LINO-MILENGO-MINGW64

# Criar ambiente virtual
python -m venv venv

# Ativar ambiente (Windows/Git Bash)
source venv/Scripts/activate

# Ativar ambiente (PowerShell)
venv\Scripts\Activate.ps1

# Instalar dependências
pip install -r requirements.txt
```

### 2. Configurar chaves de API

```bash
# Copiar arquivo de exemplo
cp .env.example .env

# Editar .env e adicionar suas chaves
# OPENAI_API_KEY=sk-...
# ANTHROPIC_API_KEY=sk-ant-...
# GOOGLE_API_KEY=...
```

### 3. Rodar a aplicação web

```bash
python app.py
```

Abra no navegador: **http://localhost:5000**

## 💻 Como Usar no Código

### Uso Simples

```python
from ia_models import ia

# Usar OpenAI
resposta = ia("Olá, como você está?", modelo="openai")
print(resposta)

# Usar Claude
resposta = ia("Qual é a capital do Brasil?", modelo="claude")
print(resposta)

# Usar Google Gemini
resposta = ia("Explique Python", modelo="gemini")
print(resposta)

# Usar Ollama (local)
resposta = ia("Oi!", modelo="ollama")
print(resposta)
```

### Uso Avançado

```python
from ia_models import AIModels

ai_models = AIModels()

# Um modelo específico
resposta = ai_models.chat_openai("Sua pergunta aqui")
print(resposta)

# Múltiplos modelos ao mesmo tempo
respostas = ai_models.chat_multiplo(
    "Qual é 2+2?",
    modelos=['openai', 'claude', 'gemini']
)

for modelo, resposta in respostas.items():
    print(f"{modelo}: {resposta}")
```

## 🔧 Instalação do Ollama (Opcional)

Para usar IA **totalmente offline**:

### Windows/macOS/Linux

1. Baixar em https://ollama.ai
2. Instalar normalmente
3. Rodar um modelo:
   ```bash
   ollama run llama2
   ```

4. Agora você pode usar no código:
   ```python
   resposta = ia("Seu prompt", modelo="ollama")
   ```

### Modelos disponíveis no Ollama

- `llama2` - Modelo base rápido
- `mistral` - Modelo eficiente
- `neural-chat` - Otimizado para chat
- `wizard-math` - Bom para matemática

```bash
# Usar modelo diferente
ollama run mistral
```

## 📁 Estrutura do Projeto

```
LINO-MILENGO-MINGW64/
├── ia_models.py          # 🔧 Módulo principal com os modelos
├── app.py                # 🌐 Aplicação Flask web
├── exemplo_uso.py        # 📚 Exemplos de uso
├── requirements.txt      # 📦 Dependências
├── .env.example         # ⚙️  Arquivo de configuração exemplo
├── .gitignore           # 🚫 Arquivos ignorados
├── templates/
│   └── index.html       # 🎨 Interface web
└── README.md            # 📖 Este arquivo
```

## 🎨 Interface Web

A interface web oferece:

- 🎯 Seletor de modelos
- 💬 Chat em tempo real
- 🚀 Suporte para múltiplos modelos simultâneos
- 📱 Design responsivo
- ⚡ Carregamento rápido

**Acesso:** http://localhost:5000

## 🔑 Como Obter as Chaves de API

### OpenAI
1. Ir para https://platform.openai.com
2. Criar conta ou fazer login
3. Ir em API Keys
4. Criar nova chave

### Claude (Anthropic)
1. Ir para https://console.anthropic.com
2. Fazer login/criar conta
3. Obter chave de API

### Google Gemini
1. Ir para https://makersuite.google.com/app/apikey
2. Criar chave de API
3. Ativar Generative AI API

## 📝 Exemplos

### Exemplo 1: Pergunta Simples

```python
from ia_models import ia

resultado = ia("Qual é a resposta para tudo?")
print(resultado)
```

### Exemplo 2: Comparar Respostas

```python
from ia_models import AIModels

ai = AIModels()
pergunta = "Explique Python em uma frase"

print("OpenAI:", ai.chat_openai(pergunta))
print("Claude:", ai.chat_claude(pergunta))
print("Gemini:", ai.chat_gemini(pergunta))
```

### Exemplo 3: Usar Ollama Local

```python
from ia_models import ia

# Sem custo! Rodando localmente
resposta = ia("Me conte uma história curta", modelo="ollama")
print(resposta)
```

## 🛠️ Troubleshooting

### Erro: "API key not found"
```
✅ Solução: Adicione a chave no arquivo .env
```

### Erro: "Connection refused" (Ollama)
```
✅ Solução: Certifique-se que Ollama está rodando
   Terminal: ollama serve
```

### Erro ao instalar dependências
```bash
# Atualizar pip primeiro
pip install --upgrade pip

# Depois instalar dependências
pip install -r requirements.txt
```

## 📊 Performance

| Modelo | Velocidade | Custo | Qualidade |
|--------|-----------|-------|-----------|
| GPT-3.5 | Rápido | $ | Muito Boa |
| GPT-4 | Lento | $$$ | Excelente |
| Claude 3 Sonnet | Rápido | $ | Muito Boa |
| Claude 3 Opus | Lento | $$$ | Excelente |
| Gemini Pro | Rápido | Livre | Boa |
| Ollama (local) | Lento | Grátis | Boa |

## 🤝 Contribuindo

Quer melhorar? Faça um fork, crie uma branch e envie um Pull Request!

## 📄 Licença

MIT License - sinta-se livre para usar!

## 🎓 Aprenda Mais

- [OpenAI Docs](https://platform.openai.com/docs)
- [Anthropic Claude](https://www.anthropic.com/)
- [Google Gemini](https://ai.google.dev/)
- [Ollama](https://ollama.ai)

---

**Feito com ❤️ para facilitar o uso de IA**

Alguma dúvida? Abra uma issue! 🚀
