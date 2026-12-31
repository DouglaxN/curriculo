# Currículo e Portfólio - Douglas Nunes da Silva

Repositório do meu currículo em página única A4 (em português e inglês) e do meu portfólio web publicado no GitHub Pages.

- **Portfólio web:** [douglaxn.github.io/curriculo](https://douglaxn.github.io/curriculo/)
- **Currículo PDF (Português):** [curriculo_douglas_nunes.pdf](./curriculo_douglas_nunes.pdf)
- **Resume PDF (English):** [curriculo_douglas_nunes_en.pdf](./curriculo_douglas_nunes_en.pdf)

## Sobre

Sou estudante do Bacharelado em Tecnologia da Informação no Instituto Metrópole Digital (IMD/UFRN) e formado como Técnico em Tecnologia da Informação pelo IFRN.

Atualmente atuo em duas frentes:

- **Projeto HUBBI-IA (IMD/UFRN, Hubbi Tecnologia e FUNPEC):** Engenheiro de Dados Júnior na coleta, tratamento, padronização e validação de catálogos automotivos, implementação de conectores e pipelines ETL, estruturação de bases para modelos de autodiagnóstico veicular e geração de indicadores de qualidade de dados.
- **SEFAZ-RN (COTIN):** Estagiário em Ciência de Dados e Inteligência Artificial no desenvolvimento e manutenção de microsserviços em Python e Node.js, agentes em LangGraph integrados via FastMCP, pipelines de classificação fiscal com BERT/MLflow e automações integradas ao Oracle Database (PL/SQL).

Também atuei como bolsista de Iniciação Científica (PIBIC/PROPESQ) no Centro Multiusuário de Bioinformática (BioME/UFRN), trabalhando com análise de transcriptômica (RNA-seq), modelagem de redes gênicas em R e administração de servidores Linux de alto desempenho.

## Tecnologias utilizadas

| Área | Ferramentas |
| :--- | :--- |
| **Linguagens** | Python, SQL, PL/SQL, R, Shell Script (Bash), JavaScript (Node.js) |
| **Engenharia de Dados e ETL** | Pandas, NumPy, Regex, RapidFuzz, Apache Airflow, Qualidade de Dados, Jupyter, Matplotlib, Seaborn |
| **Machine Learning e MLOps** | PyTorch, Hugging Face (BERT), Scikit-Learn, LightGBM, XGBoost, Sentence-Transformers, Otimização Bayesiana, MLflow |
| **NLP e Sistemas Inteligentes** | LangGraph, FastMCP (SSE), ChromaDB, RAG, Busca Semântica, NLTK, Anonimização LGPD |
| **Bancos, Filas e APIs** | PostgreSQL, Oracle Database (PL/SQL), Redis, RabbitMQ (AMQP), SQLite, FastAPI, Flask-RESTX (Swagger), Pydantic, SQLAlchemy, Streamlit, Plotly |
| **DevOps, Testes e Bioinformática** | Docker, Docker Compose, Kubernetes, Git, GitLab CI/CD, Linux, pytest, Ruff, Selenium, RNA-seq |

## Estrutura do repositório

```text
curriculo/
├── index.html                      # Portfólio web (GitHub Pages)
├── curriculo_douglas_nunes.html    # Código-fonte do currículo A4 em português
├── curriculo_douglas_nunes.pdf     # PDF compilado em português (1 página A4)
├── curriculo_douglas_nunes_en.html # Código-fonte do currículo A4 em inglês
├── curriculo_douglas_nunes_en.pdf  # PDF compilado em inglês (1 página A4)
└── README.md                       # Documentação do repositório
```

## Requisitos e geração dos PDFs

Os arquivos `curriculo_douglas_nunes.html` e `curriculo_douglas_nunes_en.html` são páginas estáticas (HTML e CSS puro, sem build ou dependências externas além da fonte `Plus Jakarta Sans` carregada via Google Fonts) calibradas para caber em uma única folha A4.

### Pelo navegador

1. Abra [curriculo_douglas_nunes.html](./curriculo_douglas_nunes.html) ou [curriculo_douglas_nunes_en.html](./curriculo_douglas_nunes_en.html) no Google Chrome ou Microsoft Edge.
2. Clique em **Imprimir / Salvar PDF** (ou pressione `Cmd + P` / `Ctrl + P`).
3. Escolha **Salvar como PDF**, tamanho **A4**, com a opção **Gráficos de segundo plano** ativada.

### Pela linha de comando (macOS com Google Chrome)

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --no-pdf-header-footer \
  --print-to-pdf="curriculo_douglas_nunes.pdf" \
  "file://$(pwd)/curriculo_douglas_nunes.html"

"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --no-pdf-header-footer \
  --print-to-pdf="curriculo_douglas_nunes_en.pdf" \
  "file://$(pwd)/curriculo_douglas_nunes_en.html"
```

## Contato

- **E-mail:** [douglas.nunes.132@ufrn.edu.br](mailto:douglas.nunes.132@ufrn.edu.br)
- **LinkedIn:** [linkedin.com/in/douglas-nunes-da-silva-78a95319b](https://www.linkedin.com/in/douglas-nunes-da-silva-78a95319b/)
- **GitHub:** [github.com/DouglaxN](https://github.com/DouglaxN)
- **Lattes:** [lattes.cnpq.br/8276138975780850](http://lattes.cnpq.br/8276138975780850)

## Status do projeto

Em manutenção contínua conforme novas experiências e projetos.
