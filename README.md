# ⚖️ ComparaGuai

> **Nota sobre este repositório:** este é o repositório público de apresentação e portfólio do **ComparaGuai**. Aqui você encontra a documentação técnica, a arquitetura e a estrutura de diretórios do projeto. O código-fonte completo e o motor de comparação operam em um repositório privado (`comparaguai-core`). Acesse a demonstração hospedada online em **[comparaguai.vercel.app](https://comparaguai.vercel.app)** (no primeiro acesso após inatividade, o servidor gratuito leva cerca de 30 a 50 segundos para iniciar). Para dúvidas, demonstrações ou contato profissional, envie um e-mail para **andreluizar@yahoo.com**.

---

> **Compare + Paraguai**: plataforma de **inteligência de compras** entre **Paraguai (Ciudad del Este)** e **Brasil**, projetada para identificar produtos equivalentes, calcular o custo real por **meio de pagamento** e justificar tecnicamente cada recomendação.

---

## 🎯 Por que este projeto existe?

Hoje, o [Compras Paraguai](https://www.comprasparaguai.com.br/) já é referência para consultar cotação do dólar, localização de lojas e preços no Paraguai. Porém, na hora de decidir se a compra realmente compensa, existem lacunas críticas:

1. **Comparação direta com o Brasil:** o preço no Paraguai não é colocado lado a lado com o valor do **mesmo produto** (mesma marca, submarca, modelo, variante e capacidade) em lojas confiáveis do Brasil.
2. **Impacto real da forma de pagamento:** cotações simples refletem apenas **dólar em espécie**. Na prática, lojas aceitam **Pix**, **cartão de débito internacional** (Revolut, Wise, Nomad, etc.) e **cartão de crédito**, cada um com cotações, spreads e encargos distintos.
3. **Visão consolidada e custos de entrada:** quem monta uma lista precisa saber a **economia total da compra**, quais itens compensam no Paraguai ou no Brasil e qual o impacto de **cotas de isenção aduaneira** e deslocamento.

O **ComparaGuai** responde com precisão e rastreabilidade: **"Vale a pena comprar cada item (ou esta lista inteira) no Paraguai ou no Brasil considerando como eu vou pagar?"**

### 🚀 Propósito e Visão do Projeto

1. **Produto real, confiável e escalável:** priorizar precisão financeira, tolerância a falhas de coleta, transparência nos cálculos e experiência de uso para publicação web, portfólio técnico e futura comercialização.
2. **Laboratório prático de Engenharia de Software:** aplicar arquitetura modular (*monólito modular*), precisão monetária (`Decimal`), especificações formais (**SDD**), desenvolvimento guiado por testes (**TDD**) e automação assistida por agentes de IA.

---

## 💡 Como funciona

1. **Monte sua lista no Paraguai:** no [Compras Paraguai](https://www.comprasparaguai.com.br/), adicione os produtos desejados à sua lista de desejos e gere o **link público de compartilhamento** (ex.: `https://www.comprasparaguai.com.br/lista-desejos/compartilhada/...`) ou salve o arquivo pelo botão **"Imprimir / Salvar PDF"**.
2. **Envie no ComparaGuai:** na tela inicial, cole a URL pública na aba **Link da lista** ou envie o arquivo gerado na aba **Enviar PDF da lista**.
3. **Coleta, normalização, validação e cálculo:** o sistema extrai os itens, busca ofertas equivalentes no Brasil, aplica filtros *fail-closed* e apresenta o comparativo detalhado:

### 🛍️ No Paraguai (menor valor encontrado entre as lojas)
Exibe os **4 cenários de pagamento** para cada item da lista:

| Forma de pagamento | Variáveis consideradas |
| :--- | :--- |
| 💵 **Dólar em espécie (dinheiro vivo)** | Preço base em USD convertido pela cotação efetiva sem taxas de intermediação |
| ⚡ **Pix** | Cotação praticada para Pix e eventual taxa aplicada pela loja |
| 💳 **Cartão de débito internacional** | Contas globais (Revolut, Wise, Nomad, etc.) com câmbio, spread e IOF |
| 💳 **Cartão de crédito** | Cotação do cartão, spread bancário e impostos/encargos da operação |

### 🏪 No Brasil (varejo nacional)
Compara cada item lado a lado com os valores praticados no mercado brasileiro:

| Forma de pagamento | Observação |
| :--- | :--- |
| ⚡ **Pix / à vista** | Menor valor à vista em lojas confiáveis do Brasil |
| 💳 **Cartão de crédito** | Valor no cartão/parcelado no Brasil |

---

## 🛡️ Confiabilidade, Matching e Regras de Negócio

O diferencial do **ComparaGuai** não é apenas encontrar o menor preço, mas **provar que a oferta é válida, o produto é equivalente e o cálculo é auditável**.

### 1. Implementado atualmente (Coleta Resiliente e Filtro *Fail-Closed*)
- **Ingestão resiliente (URL + PDF com OCR):** leitura direta de URLs compartilhadas utilizando `curl_cffi` com impersonação de assinatura TLS/HTTP2 de navegador para evitar bloqueios em ambientes de nuvem, além de contingência via upload de PDF (`PyMuPDF` / `fitz`) com fallback automático de **Tesseract OCR** (`pytesseract` + `Pillow`) para arquivos gerados pelo navegador com fontes em curvas ou imagem.
- **Recuperação de imagens controlada por flag:** reaproveita a foto da oferta brasileira quando válida; quando ausente ou marcada como placeholder de imagem indisponível, aciona busca secundária com validação semântica de marca e modelo sem interferir nos preços.
- **Normalização determinística via Autocomplete BR:** consulta sugestões públicas do **Mercado Livre** e **Amazon Brasil** (persistidas em cache no banco de dados) para converter títulos internacionais do Paraguai nos termos reais buscados no Brasil, sem depender de cotas externas de LLMs.
- **Filtro rigoroso (*fail-closed*):** exige correspondência de **marca**, **submarca** (evitando colisões como *Xiaomi* vs. *Redmi*) e **modelo**, descarta acessórios, itens usados e domínios de lojas paraguaias com `.com.br`. Quando não há evidência suficiente ou ocorre bloqueio na fonte, exibe **"A confirmar"**.
- **Fontes consultadas no Brasil:** Mercado Livre, Amazon Brasil, Buscapé / Zoom, Promobit, Google Shopping, Shopee Brasil e metabusca local via **SearXNG**. *(A confirmação de disponibilidade em estoque depende dos metadados expostos por cada fonte.)*

### 2. Em evolução na arquitetura (Fases 2 e 3)
- **Ciclo de estados explícitos da oferta:** toda coleta passará por estados auditáveis antes de ser exibida como recomendação:
  `Encontrado` (preço localizado) → `Identificado` (produto reconhecido) → `Validado` (aprovado nas regras de matching e reputação) → `Disponível` (estoque confirmado quando suportado pela fonte), além de `Desatualizado` (TTL expirado) e `Rejeitado`.
- **Atributos críticos por categoria e políticas configuráveis:** validação específica por tipo de produto (ex.: *notebooks* exigem CPU, GPU, RAM, armazenamento e tela; *smartphones* exigem capacidade, RAM, versão regional e conectividade) com critérios objetivos e documentados de reputação de loja e nível de confiança do match.
- **Execução assíncrona resiliente:** consultas paralelas com limites de concorrência (`asyncio.Semaphore`), timeouts individuais por fonte e isolamento de falhas para que uma loja indisponível não interrompa a comparação da lista.
- **Motor financeiro determinístico (`Decimal`) e módulo aduaneiro:** precisão decimal controlada, regras explícitas de arredondamento, memória de cálculo auditável em cada item e módulo separado para simulação de cota de isenção alfandegária e tributação sobre excedente.

---

## 🏗️ Arquitetura (Atual vs. Alvo)

O sistema adota uma arquitetura de **monólito modular** conteinerizado (Docker local e deploy em nuvem na **Vercel**, **Render** e **Neon**), evoluindo da estrutura inicial concentrada para camadas desacopladas por responsabilidade:

```text
┌──────────────────────────────────────────────────────────┐
│                         Frontend                         │
│               React + TypeScript (Vercel)                │
└────────────────────────────┬─────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────┐
│                           API                            │
│        FastAPI · Rotas · Schemas · Auth (Render)         │
└────────────────────────────┬─────────────────────────────┘
                             │
             ┌───────────────┴───────────────┐
             ▼                               ▼
┌─────────────────────────┐     ┌──────────────────────────┐
│        Serviços         │     │     Motor Financeiro     │
│  Comparação · Matching  │     │ Decimal · Câmbio · Taxas │
│     · Normalização      │     │       · Tributos         │
└────────────┬────────────┘     └────────────┬─────────────┘
             │                               │
             ▼                               ▼
┌─────────────────────────┐     ┌──────────────────────────┐
│     Fontes de Dados     │     │       Persistência       │
│  Scrapers PY/BR · OCR   │     │ SQLite / PostgreSQL Neon │
│   (Módulos Isolados)    │     │   · Histórico Auditável  │
└─────────────────────────┘     └──────────────────────────┘
```
*(Diagrama conceitual da arquitetura modular alvo em implementação nas Fases 2 e 3.)*

---

## 🐳 Como rodar com Docker

Com o **Docker** e o **Docker Compose** instalados, execute na raiz do projeto:

```powershell
docker compose up --build -d
```

- **Front-end:** `http://localhost:5173`
- **Back-end (API / Swagger):** `http://localhost:8000/docs`
- **Persistência local:** salva em SQLite no volume `comparaguai_data` (`/app/data/comparaguai.db`), com criação automática das tabelas na primeira execução (em nuvem, utiliza PostgreSQL serverless via `DATABASE_URL` no Neon).
- **Parar os containers:** `docker compose down`

---

## 🛠️ Stack Tecnológica e Papéis de Desenvolvimento

| Camada / Ferramenta | Tecnologia | Status / Papel no Projeto |
| :--- | :--- | :--- |
| **Front-end** | React, TypeScript, Vite, Tailwind CSS | **Implementado:** interface direta com abas para link ou PDF e cards comparativos |
| **Back-end & Coleta** | Python 3.12, FastAPI, Uvicorn, `curl-cffi`, `PyMuPDF`, `Tesseract OCR`, `pytesseract`, `Pillow`, `httpx`, `bs4`, `lxml` | **Implementado:** API REST, scraping resiliente com impersonação TLS, parser de PDF com fallback OCR e normalização via Autocomplete |
| **Persistência & Busca** | SQLite (local), PostgreSQL / Neon (nuvem), SearXNG | **Implementado:** cache de normalizações, reputação de lojas e metabusca local |
| **Infraestrutura** | Docker, Docker Compose, Nginx, Vercel, Render, Git/GitHub | **Implementado:** orquestração local de containers e hospedagem online em produção |
| **Precisão & Testes** | `decimal.Decimal`, Pytest / `unittest`, Jest, GitHub Actions | **Parcial / Fase 2:** testes unitários de parser PDF/OCR e imagens implementados; `Decimal` e CI em andamento |
| **Especificação & IA** | GitHub Spec Kit (SDD), Google Antigravity, Superpowers, MCP | **Fases 2 a 4:** especificações formais, execução assistida e integração de ferramentas |

---

## 🧭 Roadmap de Evolução

O plano de evolução está dividido em fases sequenciais abrangendo **Engenharia**, **Produto** e **Operação**:

### Fase 1: Fundação, Coleta Resiliente e Deploy Inicial (Concluído)
- [x] Estrutura full-stack (`FastAPI` + `React/TypeScript`) conteinerizada com Docker Compose
- [x] Importação resiliente de listas do Compras Paraguai via URL (`curl_cffi`) e upload de PDF (`PyMuPDF` + fallback `Tesseract OCR` para PDFs em curvas) com recuperação de imagens por flag
- [x] Cálculo comparativo **Paraguai (4 meios)** × **Brasil (2 meios)**
- [x] Normalização via Autocomplete BR e filtro *fail-closed* inicial
- [x] Deploy em nuvem com front-end na **Vercel**, back-end no **Render** e banco **PostgreSQL (Neon)**

### Fase 2: Fundação de Engenharia, Testes e Modularização (Em andamento)
- [ ] **Especificação formal (SDD):** definir regras de negócio e critérios de aceite com **GitHub Spec Kit**
- [ ] **Motor financeiro com `Decimal`:** eliminar `float` em câmbio, spreads e arredondamentos, retornando a memória de cálculo completa
- [ ] **Suíte de testes automatizados (TDD) + CI:** expandir a cobertura atual (parser PDF/OCR e fallback de imagens) para cálculos financeiros e matching *fail-closed* via **Pytest**, **Jest** e **GitHub Actions**
- [ ] **Modularização por fontes:** desacoplar `scraper.py` em provedores isolados (`sources/paraguay/` e `sources/brazil/`) com interface padronizada e timeouts individuais

### Fase 3: Rastreabilidade, Inteligência de Compra e UX
- [ ] **Auditoria e histórico imutável:** registrar fonte exata, data/hora da coleta, estado da oferta (`Validado`, `Desatualizado`, etc.), cotação utilizada e histórico de preços
- [ ] **Atributos críticos por categoria:** regras específicas de equivalência para categorias como notebooks e smartphones + nível de confiança mensurável
- [ ] **Economia consolidada da lista inteira:** calcular a estratégia combinada ótima (quais itens comprar no Paraguai e quais comprar no Brasil), economia total e filtros na interface
- [ ] **Simulador tributário e planejamento de viagem:** módulo separado para cota de isenção alfandegária, tributação excedente e custo de deslocamento

### Fase 4: Hardening e Escala Comercial
- [ ] Resiliência operacional (TTL configurável de cache, semáforo de concorrência, observabilidade e monitoramento de falhas por scraper)
- [ ] Autenticação de usuários, sincronização de listas salvas e estrutura comercial

---

## 📁 Estrutura de Diretórios

```text
ComparaGuai/
├── backend/
│   ├── tests/
│   │   └── test_pdf_ocr_parser.py  # Testes unitários do parser PDF/OCR e fallback de imagens
│   ├── calculations.py             # Cálculos de câmbio, spreads e meios de pagamento (em refatoração para Decimal)
│   ├── database.py                 # Conexão, auto-inicialização e persistência (SQLite / PostgreSQL)
│   ├── main.py                     # Rotas e API FastAPI (importação por URL e upload de PDF)
│   ├── models.py                   # Modelos e schemas de dados
│   ├── scraper.py                  # Scrapers PY/BR (curl_cffi), parser PDF/OCR, Autocomplete e matching
│   ├── requirements.txt            # Dependências Python
│   ├── Dockerfile                  # Imagem do back-end (Python 3.12 + Tesseract OCR + Uvicorn)
│   └── .dockerignore
├── frontend/
│   ├── src/
│   │   ├── assets/                 # Imagens e recursos visuais
│   │   ├── App.tsx                 # Interface principal, abas de link/PDF e cards comparativos
│   │   ├── api.ts                  # Cliente de integração com a API
│   │   ├── theme.css               # Estilização e tema
│   │   └── types.ts                # Tipagens TypeScript
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   ├── Dockerfile                  # Build React/Vite + servidor Nginx
│   └── .dockerignore
├── searxng/                        # Configuração do motor de metabusca local (SearXNG)
├── docker-compose.yml              # Orquestração dos serviços (frontend, backend, searxng) e volume do banco
├── .gitignore
└── README.md
```

---

## 📄 Propriedade Intelectual e Licença

© 2026 André Luiz Araújo Ramos. Todos os direitos reservados. Este repositório destina-se exclusivamente à apresentação documental e avaliação de portfólio, não sendo autorizada a cópia, redistribuição ou exploração comercial sem permissão expressa do autor.