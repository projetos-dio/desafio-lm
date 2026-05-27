# desafio-lm
# 📈 StockWise AI — Análise Inteligente de Ações Brasileiras

> Um projeto desenvolvido para auxiliar investidores na escolha de boas ações da bolsa brasileira através da análise de indicadores fundamentalistas utilizando links do Status Invest.

---

# 🎯 Contexto e Objetivos

O objetivo deste projeto é facilitar análises de investimentos em ações brasileiras utilizando informações públicas disponíveis no site [Status Invest](https://statusinvest.com.br).

O funcionamento do sistema é simples:

O usuário fornece o link de uma ação no Status Invest, como por exemplo:

```bash
https://statusinvest.com.br/acoes/taee11
```

A partir disso, o modelo realiza análises baseadas em:

- 📊 Indicadores fundamentalistas
- 💰 Dividendos
- 📈 Saúde financeira
- 🏦 Setor da empresa
- 🛡️ Qualidade da gestão
- ⚡ Eficiência operacional
- 🎯 Preço teto e margem de segurança

O foco principal é ajudar investidores a tomarem decisões mais racionais e menos emocionais utilizando critérios técnicos e estratégias de longo prazo.

---

# ✨ Principais Funcionalidades

✅ Análise automática de ações via link do Status Invest  
✅ Avaliação de dividendos e preço teto  
✅ Identificação de empresas perenes  
✅ Comparação entre empresas do mesmo setor  
✅ Interpretação de indicadores fundamentalistas  
✅ Análise de endividamento e geração de caixa  
✅ Veredito automatizado sobre qualidade da empresa  
✅ Auxílio educacional para investidores iniciantes  

---

# 🧠 Tecnologias Utilizadas

| Tecnologia | Descrição |
|---|---|
| Python 🐍 | Backend e automações |
| FastAPI ⚡ | API principal |
| Pandas 📑 | Manipulação de dados |
| BeautifulSoup 🌐 | Extração de informações |
| Requests 🔗 | Requisições HTTP |
| OpenAI API 🤖 | Inteligência Artificial |
| Docker 🐳 | Containerização |

---

# 📂 Estrutura do Projeto

```bash
stockwise-ai/
│
├── backend/
│   ├── analyzers/
│   ├── prompts/
│   ├── services/
│   ├── utils/
│   └── api/
│
├── database/
│
├── docs/
│
├── docker/
│
└── README.md
```

---

# ⚙️ Como Funciona

O usuário envia um link do Status Invest:

```bash
https://statusinvest.com.br/acoes/bbas3
```

O sistema coleta os indicadores financeiros da empresa e aplica critérios fundamentalistas para determinar:

- 📈 Qualidade da empresa
- 💵 Potencial de dividendos
- 🛡️ Segurança financeira
- 🎯 Preço teto ideal
- ⭐ Potencial de investimento no longo prazo

---

# 🚀 Instalação

## 🔧 Pré-requisitos

- Python 3.11+
- Docker
- Pip

---

## 📥 Clone o projeto

```bash
git clone https://github.com/seu-usuario/stockwise-ai.git
```

---

## ▶️ Execute localmente

```bash
cd backend

pip install -r requirements.txt

uvicorn main:app --reload
```

---

## 🐳 Executando com Docker

```bash
docker-compose up --build
```

---

# 📚 Curadoria de Fontes

As seguintes fontes foram utilizadas como base de conhecimento e construção dos critérios de análise utilizados pelo projeto:

- [Vídeo 1 — YouTube](https://www.youtube.com/watch?v=VPWAN5QPXJw)
- [Vídeo 2 — YouTube](https://www.youtube.com/watch?v=zA_tgMjP32Q)
- [Vídeo 3 — YouTube Shorts](https://www.youtube.com/shorts/4HkK0kmZHzc)
- [Vídeo 4 — YouTube](https://www.youtube.com/watch?v=bkcMlHEtXsI)
- [Vídeo 5 — YouTube](https://www.youtube.com/watch?v=ZdZGlLF6HM8)
- [Vídeo 6 — YouTube](https://www.youtube.com/watch?v=WXtJxRozku0)
- [Vídeo 7 — YouTube](https://www.youtube.com/watch?v=qpTVQ616wok)
- [Vídeo 8 — YouTube](https://www.youtube.com/watch?v=R2NiLXTvk4s)
- [Vídeo 9 — YouTube](https://www.youtube.com/watch?v=fTItG6aLUbc)

---

# 🧩 Engenharia de Prompts e “Cicatrizes”

Os prompts abaixo foram utilizados com sucesso durante o desenvolvimento e refinamento das análises do modelo:

---

## ✅ Prompt 1

```text
Como escolher as melhores ações da bolsa brasileira
```

---

## ✅ Prompt 2

```text
Baseado nestes criterios, analise a ação através do link https://statusinvest.com.br/acoes/bbas3 e pontue se é ou não uma boa empresa
```

---

## ✅ Prompt 3

```text
Qual seria o preço teto para BBAS3? Em respostas futuras sempre forneça o preço teto adequado para uma ação!
```

---

## ✅ Prompt 4

```text
seguindo os mesmos critérios de análise, analise a ação do link: https://statusinvest.com.br/acoes/taee11 e dê seu veredito
```

---

# 📖 Miniguia de Estudo

```text
1. Resumos Estruturados do Assunto
A Filosofia de Investimento
Mentalidade de Sócio: Investir em ações não é uma aposta, mas sim tornar-se sócio de empresas reais com funcionários, lucros e negócios físicos
.
Foco no Longo Prazo: O investidor de sucesso prioriza a geração de renda passiva (dividendos) e a manutenção de boas empresas enquanto seus resultados forem sólidos, ignorando as oscilações de curto prazo do mercado
.
Reinvestimento: A diferença de rentabilidade entre quem gasta os dividendos e quem os reinveste para comprar mais ações é "colossal" no longo prazo, criando o efeito "bola de neve"
.
A Estratégia ARCA e Diversificação
Ações (25%): Foco em empresas brasileiras (B3) com lucros consistentes
.
Real Estate (25%): Imóveis através de Fundos Imobiliários (FIIs) pela baixa correlação com ações e renda mensal isenta
.
Caixa (25%): Renda fixa para reserva de oportunidade e proteção contra a inflação
.
Ativos Internacionais/Alternativos (25%): Proteção em dólar (ações nos EUA), Ouro e Bitcoin para descorrelacionar a carteira do risco Brasil
.
Critérios de Seleção de Empresas
Setores Perenes (BEST): Focar em Bancos, Energia (Transmissão), Saneamento e Seguros, que possuem demandas previsíveis e lucros constantes
.
Análise Qualitativa (Escudo, Motor e Pessoas): Avaliar barreiras contra concorrência (escudo), como a empresa gera dinheiro (motor) e se a gestão respeita o acionista minoritário (pessoas)
.

--------------------------------------------------------------------------------
2. Glossário de Conceitos Chave
P/L (Preço sobre Lucro): Indica quantos anos levaria para o investimento retornar em forma de lucro
.
P/VP (Preço sobre Valor Patrimonial): Mostra se a ação está barata em relação aos ativos físicos da empresa; abaixo de 1 indica "desconto"
.
Dividend Yield (DY): Percentual de lucro pago em dinheiro diretamente na conta do investidor em relação ao preço da ação
.
ROE (Retorno sobre Patrimônio): Mede a eficiência da gestão em gerar lucro com o capital dos sócios
.
EBITDA: Lucro operacional (antes de juros, impostos, depreciação e amortização), usado para medir a geração de caixa
.
CAGR (Crescimento Composto): Taxa de crescimento anual de lucros ou receitas nos últimos 5 anos
.
Preço Teto: Valor máximo a pagar por uma ação para garantir uma rentabilidade mínima desejada em dividendos
.

--------------------------------------------------------------------------------
3. Conjunto de Prompts Reutilizáveis para Revisão
Para que as análises abaixo sejam precisas, você deve sempre fornecer o link da ação no Status Invest, permitindo que o modelo acesse os resultados técnicos e indicadores atualizados da empresa.
Prompt 1: Análise Fundamentalista Rápida
"Atue como um analista fundamentalista. Analise a ação através do link [INSERIR LINK DO STATUS INVEST] e pontue os indicadores de P/L, P/VP, ROE e Dividend Yield. Com base nisso, avalie se a empresa possui margens saudáveis e se é uma boa pagadora de dividendos conforme a estratégia de setores perenes."
Prompt 2: Cálculo de Preço Teto e Margem de Segurança
"Utilizando os dados de proventos pagos nos últimos 12 meses disponíveis no link [INSERIR LINK DO STATUS INVEST], calcule o Preço Teto para que eu receba yields de 6%, 8% e 10%. Compare o preço teto com a cotação atual e diga se há margem de segurança para compra."
Prompt 3: Avaliação de Saúde Financeira e Dívida
"Analise o endividamento da empresa no link [INSERIR LINK DO STATUS INVEST]. Verifique a relação Dívida Líquida/EBITDA e a liquidez corrente. Explique se a empresa está alavancada demais ou se sua geração de caixa suporta suas obrigações financeiras de forma segura."
Prompt 4: Comparação Setorial
"Com base no setor da empresa apresentada em [INSERIR LINK DO STATUS INVEST], compare-a com seus principais concorrentes listados na mesma página. Identifique qual delas possui o melhor ROE e o menor P/L, justificando qual seria a escolha mais racional para uma carteira de dividendos."
Acompanhar estes passos e utilizar os prompts garantirá que suas decisões sejam baseadas em dados técnicos e não em emoções de mercado
. A inserção do link do Status Invest é fundamental para que a análise reflita o momento atual dos indicadores da companhia
```

---

# 🔒 Aviso Importante

> Este projeto possui finalidade exclusivamente educacional e informativa.  
> Nenhuma análise fornecida deve ser considerada recomendação de investimento.

---

# 🤝 Contribuição

Contribuições são bem-vindas!

1. Faça um fork 🍴
2. Crie uma branch
3. Commit suas alterações
4. Envie um Pull Request 🚀

---

# 📜 Licença

Este projeto está sob a licença MIT.

---

# ⭐ Se este projeto foi útil, considere deixar uma estrela no repositório!
````
