# Configuração Easypanel / Nixpacks - Versão Final v3

Esta versão foi otimizada para remover o `ddddocr`, eliminando erros de build e dependências pesadas de sistema.

## 1. Configurações no Painel do Easypanel (Aba General/Build)

Preencha os campos exatamente assim:
- **Pacotes APT**: `tor`
- **Comando de Instalação**: `pip install -r requirements.txt`
- **Comando de Início**: `python main.py`

## 2. Variáveis de Ambiente (Aba Environment)

Copie e cole este bloco:
```env
PORT=8000
API_KEY_2CAPTCHA=ec722dea728475be0087f0666ca83772
TRIBUNAL_URL_BASE=https://pje.trt2.jus.br/pje-consulta-api/api/processos
NIXPACKS_PYTHON_VERSION=3.11
USE_TOR=true
PYTHONUNBUFFERED=1
```

## 3. Deploy
- Clique em **Save**.
- Clique em **Deploy** com a opção **"Clear Cache"** marcada.
