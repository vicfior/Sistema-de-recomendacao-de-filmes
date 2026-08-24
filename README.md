# 🎬 Sistema de Recomendação de Filmes

Sistema de recomendação baseado em conteúdo (*content-based filtering*) que sugere filmes similares a partir da sinopse, gêneros, palavras-chave, elenco e diretor.

Este é o **Projeto 1** da pós-graduação em Data Science da **DSA (Data Science Academy)**, módulo de **Matemática e Estatística Aplicada à Ciência de Dados** — *Vetores e Espaço Vetorial em Sistemas de Recomendação*.

## Dataset

- **Fonte:** TMDB 5000 Movie Dataset (The Movie Database)
- **Arquivos:** dataset de filmes + dataset de elenco/equipe, unidos pelo título
- **Colunas utilizadas:** `movie_id`, `title`, `overview`, `genres`, `keywords`, `cast` (5 primeiros atores), `crew` (diretor)

## Como funciona o pipeline

1. **União dos dados** — merge entre o dataset de filmes e o de elenco, pelo título.
2. **Limpeza** — remoção de nulos e duplicatas.
3. **Parsing com AST** — os campos `genres`, `keywords`, `cast` e `crew` vêm como strings no formato JSON (ex: `[{"id":28,"name":"Action"}]`); `ast.literal_eval` converte isso em listas Python de verdade.
4. **Extração direcionada** — do elenco, pega os 5 primeiros nomes; da equipe, extrai só o diretor.
5. **Engenharia de tags** — sinopse, gêneros, palavras-chave, elenco e diretor são combinados numa única coluna `tags`.
6. **Normalização de texto** — espaços dentro de nomes compostos (ex: `Science Fiction`) são removidos, virando um único token (`ScienceFiction`), para não se fragmentar na vetorização.
7. **Stemming** — redução das palavras à raiz (`PorterStemmer`).
8. **Vetorização** — `CountVectorizer` (bag-of-words, 5000 features, stop words em inglês removidas).
9. **Cálculo de similaridade** — três métricas comparadas: cosseno, Manhattan e Euclidiana.
10. **Recomendação** — para um filme de entrada, retorna os mais próximos no espaço vetorial.

## Tecnologias

- Python
- Pandas / NumPy
- Scikit-learn (`CountVectorizer`, `cosine_similarity`, `manhattan_distances`, `euclidean_distances`)
- NLTK (`PorterStemmer`)
- Jupyter Notebook / Google Colab

## Como rodar

```bash
git clone <link-do-seu-repositorio>
cd <nome-da-pasta>
pip install pandas numpy scikit-learn nltk
jupyter notebook Sistema_de_recomendacao.ipynb
```

## Exemplo de uso

```python
sistema_recomendacao('Spectre')
```

```
Quantum of Solace
Skyfall
Never Say Never Again
From Russia with Love
Octopussy
```

## Parte de uma série de projetos

Este é o projeto-base de uma série de sistemas de recomendação baseados em conteúdo, todos construídos sobre o mesmo pipeline — engenharia de tags, vetorização e cálculo de similaridade — adaptado para domínios diferentes:

- 🎬 Sistema de Recomendação de Filmes — dataset TMDB *(este projeto)*
- 🌸 [Sistema de Recomendação de Perfumes](<https://github.com/vicfior/Sistema-de-recomendacao-de-perfumes>) — dataset Fragrantica.com

## Contexto acadêmico

Desenvolvido como parte da pós-graduação em Data Science da [DSA - Data Science Academy](https://www.datascienceacademy.com.br/), no módulo de Matemática e Estatística Aplicada à Ciência de Dados.
