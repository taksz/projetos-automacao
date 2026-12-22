# Projetos de Automação

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI" />
</p>

Robôs em Python que fazem sozinhos tarefas repetitivas: coletam dados da web, guardam o histórico e avisam quando algo muda.

Cada pasta é um submódulo que aponta para o repositório próprio do projeto. Clique na pasta para abrir o código.

## Projetos

1. **[radar-vagas](https://github.com/taksz/radar-vagas)**: todo dia o GitHub Actions coleta vagas de estágio e júnior em Dados, Automação, Python e TI (Gupy e repositórios de vagas no GitHub), filtra por nível e área, guarda o histórico e publica uma página com busca e filtros. [Demonstração ao vivo](https://taksz.github.io/radar-vagas/).
2. **[rastreador-precos](https://github.com/taksz/rastreador-precos)**: monitora preços com web scraping, guarda o histórico em SQLite, alerta quando o preço cai abaixo de um limite e mostra gráficos de evolução em um painel web.
3. **[gestor-anuncios](https://github.com/taksz/gestor-anuncios)**: MVP para revendas de veículos. Coleta os anúncios por adaptadores de plataforma, junta o mesmo carro pela placa e classifica cada um (vendido, parado, preço fora da referência FIPE) com sugestão de preço, agendador, alertas e painel FastAPI.

## Como baixar

```bash
git clone --recurse-submodules https://github.com/taksz/projetos-automacao.git
```

Outros projetos: [dados](https://github.com/taksz/portfolio-dados) e [sites](https://github.com/taksz/projetos-web).
