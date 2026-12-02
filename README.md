# dados

## In English

Monthly open data on the Portuguese news media: the owner of each of 66 outlets, with a dated history of ownership records and the public source of each record, and the articles those outlets published since 7 August 2026, grouped into stories about the same event. One folder per month, CSV in UTF-8 compressed with gzip. Column descriptions are in each version's `esquema.json`, checksums in `SHA256SUMS`. Headlines and article text are not included; article URLs are. Licence: CC BY 4.0. Contact: contacto@oespectro.eu.

O registo do espectro, oespectro.eu, em ficheiros mensais. O espectro lê os feeds de 66 órgãos de informação portugueses, junta numa história os artigos sobre o mesmo acontecimento e guarda quem publicou o quê e quando, desde 7 de agosto de 2026. Mantém também o registo dos órgãos, com o proprietário de cada título e as fontes dessa leitura. Este repositório tem tudo isso em CSV, uma pasta por mês, para quem queira contar, conferir ou estudar.

![Artigos por grupo proprietário, novembro de 2026](https://oespectro.eu/medicoes/2026-11/grafico/proprietarios.png)

## Ficheiros de cada versão

| Ficheiro | Conteúdo |
|---|---|
| `orgaos.csv.gz` | Os órgãos do registo no dia em que a versão foi gerada, com o proprietário de cada um. |
| `proprietarios.csv.gz` | Os proprietários e os títulos que detêm. Até à versão 2026-09 chamava-se `donos.csv.gz`. |
| `historico-propriedade.csv.gz` | Cada leitura registada da propriedade de um órgão, com a data. |
| `feeds.csv.gz` | As fontes lidas em cada órgão e o estado da leitura. |
| `historias.csv.gz` | As histórias com primeiro artigo no mês, com datas e contagens de artigos, órgãos e redações. |
| `artigos.csv.gz` | Os artigos recolhidos no mês, com órgão, história, datas, endereço, secções e países. |
| `texto-partilhado.csv.gz` | Os órgãos de cada história agrupados pelo texto que partilharam. |
| `versoes-de-titulo.csv.gz` | Cada troca de título de um artigo, quando e por que ordem, sem o texto. |
| `esquema.json` | As colunas de cada tabela, com tipo e descrição. |
| `manifest.json` | Bytes, linhas e SHA-256 de cada ficheiro, o período e a data de geração. |
| `SHA256SUMS` | As mesmas somas, para `sha256sum -c SHA256SUMS`. |

CSV em UTF-8 sem BOM, comprimido com gzip. Instantes em ISO 8601, UTC. Listas separadas por `|`. A descrição de cada coluna está no `esquema.json` da versão e em https://oespectro.eu/dados#tabelas.

## Ler uma versão

```python
import pandas as pd

artigos = pd.read_csv("2026-11/artigos.csv.gz")
orgaos = pd.read_csv("2026-11/orgaos.csv.gz")
# Até à versão 2026-09 a coluna chama-se "dono".
por_proprietario = artigos.merge(orgaos[["orgao", "proprietario"]], on="orgao").groupby("proprietario").size()
print(por_proprietario.sort_values(ascending=False).head(10))
```

Antes de ler, `sha256sum -c SHA256SUMS` dentro da pasta da versão confere os ficheiros.

## O que não está aqui

Os títulos e os textos dos artigos pertencem aos órgãos que os publicaram e não se distribuem em bloco. Os ficheiros trazem os endereços; o texto lê-se na fonte. Também não estão as posições editoriais, que só se mostram no sítio ao lado das fontes que as sustentam.

## Versões

| Versão | Período | Gerada a | Esquema | Notas |
|---|---|---|---|---|
| `2026-08` | 7 a 31 de agosto de 2026 | 24 de setembro de 2026 | 1 | [erratas](2026-08/ERRATA.md) |
| `2026-09` | 1 a 30 de setembro de 2026 | 2 de outubro de 2026 | 2 | |
| `2026-10` | 1 a 31 de outubro de 2026 | 2 de novembro de 2026 | 3 | |
| `2026-11` | 1 a 30 de novembro de 2026 | 2 de dezembro de 2026 | 4 | |

Uma versão fecha depois de o mês acabar e os ficheiros não voltam a mudar. Um erro encontrado depois fica numa errata, na pasta da versão, com a forma de o corrigir. A versão seguinte sai no dia 2 de cada mês.

## Licença e citação

CC BY 4.0, texto integral em `LICENSE`. Cite a versão e não o repositório, por exemplo «espectro, oespectro.eu/dados/2026-11, gerada a 2 de dezembro de 2026». O `CITATION.cff` tem a citação da versão mais recente. A versão 2026-08 está também no Zenodo, com o DOI [10.5281/zenodo.23396490](https://doi.org/10.5281/zenodo.23396490); o DOI [10.5281/zenodo.23396489](https://doi.org/10.5281/zenodo.23396489) leva sempre à versão mais recente que lá está.

## Contacto

contacto@oespectro.eu, para erros e para campos que faltem. Um campo pedido por um projeto com nome entra na versão seguinte.
