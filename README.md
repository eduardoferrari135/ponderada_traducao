# Análise sobre Pré-processamento de Dados para Tradução Automática

Este repositório contém um notebook (`main.ipynb`) que explora as etapas de preparação de dados para um modelo de tradução automática neural (NMT), utilizando o dataset Inglês-Francês.

O notebook implementa funções para carregar, pré-processar, tokenizar e converter os dados textuais em tensores que podem ser consumidos por um modelo de aprendizado de máquina. A seguir, são apresentadas as respostas aos exercícios propostos na seção 9.5.7, baseadas na execução e análise do código.

## Seção 9.5.7: Exercícios

### 1. Efeito do `num_examples` no Tamanho do Vocabulário

> Tente valores diferentes do argumento `num_examples` na função `load_data_nmt`. Como isso afeta os tamanhos do vocabulário do idioma de origem e do idioma de destino?

**Resposta:** Aumentar o número de exemplos (`num_examples`) utilizados para o treinamento resulta em um **aumento direto no tamanho dos vocabulários** de origem e destino.

**Resultados da Execução no Notebook:**

Os testes executados no notebook `main.ipynb` demonstram claramente essa relação:

| `num_examples` (Amostra) | Vocabulário Origem (Inglês) | Vocabulário Destino (Francês) |
| :----------------------- | :-------------------------- | :---------------------------- |
| 400                      | 130                         | 125                           |
| 600                      | 184                         | 201                           |
| 800                      | 229                         | 250                           |

**Justificativa:**

Isso ocorre porque o vocabulário é construído a partir das palavras únicas (*tokens*) presentes na amostra de dados selecionada. Uma amostra maior de texto (`num_examples` mais alto) tem uma probabilidade maior de conter uma variedade mais ampla de palavras, expandindo assim o dicionário de *tokens* conhecidos pelo modelo.

### 2. Tokenização em Idiomas sem Espaçamento

> O texto em alguns idiomas, como chinês e japonês, não tem indicadores de limite de palavras (por exemplo, espaço). A tokenização em nível de palavra ainda é uma boa ideia para esses casos? Por que ou por que não?

**Resposta:** Não, a tokenização em nível de palavra baseada em espaços **não é uma abordagem adequada** para idiomas como chinês e japonês.

**Justificativa:**

O método de tokenização implementado no notebook (`parts[0].split(' ')`) depende explicitamente do caractere de espaço para segmentar as frases em palavras. Em idiomas aglutinantes ou sem delimitadores claros, como o japonês e o chinês, uma frase inteira poderia ser interpretada como um único token, o que é inútil para o aprendizado do modelo.

Para esses idiomas, são necessárias estratégias diferentes e mais eficazes:

* **Tokenização com Segmentadores Linguísticos:** Utiliza ferramentas específicas para cada idioma (ex: *Jieba* para chinês, *MeCab* para japonês) que aplicam regras morfológicas e dicionários para segmentar o texto de forma inteligente. É uma abordagem robusta, mas que depende de ferramentas externas e conhecimento linguístico específico.

* **Tokenização de Subpalavras (Subword Tokenization):** Esta é a abordagem mais moderna e eficaz, sendo o padrão em modelos de linguagem avançados como BERT e GPT.
    * **Como funciona:** Algoritmos como **Byte Pair Encoding (BPE)** ou **SentencePiece** analisam o corpus para encontrar as unidades de texto (subpalavras) que ocorrem com mais frequência.
    * **Vantagens:**
        1.  **Independência de Idioma:** Não depende de regras linguísticas ou da presença de espaços, funcionando bem para qualquer idioma.
        2.  **Gerenciamento de Palavras Raras:** Palavras comuns podem ser representadas como um único token, enquanto palavras raras ou desconhecidas são quebradas em subunidades menores e significativas. Isso evita o problema de *tokens desconhecidos* (out-of-vocabulary).
        3.  **Eficiência:** Equilibra de forma eficiente o tamanho do vocabulário e o comprimento da sequência, otimizando o processamento pelo modelo.

### Referências

[1] Devlin, J., Chang, M. W., Lee, K., & Toutanova, K. (2018). BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding. *arXiv preprint arXiv:1810.04805*.

[2] Kudo, T., & Richardson, J. (2018). SentencePiece: A simple and language independent subword tokenizer and detokenizer for Neural Text Processing. *arXiv preprint arXiv:1808.06226*.
