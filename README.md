<div align="center">

# Web Scraping Study (Python)

Português | [English](README.en.md)

Scraper em Python que coleta nomes e preços de livros, salva em JSON e **avisa por notificação do Windows quando algum preço muda**.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Beautiful Soup](https://img.shields.io/badge/Beautiful_Soup-4B8BBE?style=for-the-badge&logoColor=white)

</div>

## Sobre

Trabalho 1 da disciplina de Análise de Dados e Extração de Conhecimento. O alvo é o site de testes [books.toscrape.com](https://books.toscrape.com/), feito para praticar scraping.

## Como funciona

1. `connect_web` baixa a página com `urllib` (com cabeçalho `User-Agent`) e trata `HTTPError` e `URLError`.
2. O Beautiful Soup encontra os cards de produto; expressões regulares validam o título e localizam a classe do preço.
3. `json_builder` monta a lista de livros e, se já existir um `data.json`, compara com a coleta anterior. Para cada preço diferente, dispara uma notificação. Há uma simulação de mudança de preço no primeiro item para demonstrar o aviso.
4. Erros de arquivo, permissão e decodificação de JSON também geram notificações, via `win10toast`.

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Python | Organização em módulos (`connection`, `utils`) |
| urllib | Requisição HTTP e tratamento de erros |
| Beautiful Soup (bs4) | Leitura e navegação no HTML |
| Regex (`re`) | Validação de elementos e seleção de classes |
| json | Persistência e comparação entre coletas |
| win10toast | Notificações nativas no Windows |

## Como executar

```bash
pip install beautifulsoup4 win10toast
python __main__.py
```

As notificações dependem do Windows.

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
