# HerCall — dados e pipeline

O HerCall combina indicadores sobre violência contra mulheres com informações práticas para localizar serviços de apoio. O projeto mantém dois fluxos de dados relacionados, mas com saídas distintas: **análise de indicadores** (Power BI) e **conteúdo de ajuda** (portal multilíngue).

> Este documento descreve o desenho lógico do pipeline e as tabelas identificadas no projeto. A coleta, tradução e publicação ainda dependem de etapas executadas em notebooks/Google Sheets; o fluxo completo não deve ser tratado como automação integral já validada.

![Diagrama do pipeline de dados do HerCall](assets/hercall-data-pipeline.svg)

## Visão geral do fluxo

1. **Fontes:** bases públicas nacionais e internacionais, diretórios de serviços e contribuições enviadas pelo formulário Help Us.
2. **Ingestão:** extração e carga por notebooks Python/Colab para o BigQuery. O diretório NO MORE e a WAVE são usados na coleta de serviços; o formulário alimenta as contribuições da comunidade.
3. **Preparação:** padronização de países por códigos ISO, validação, deduplicação, revisão de registros comunitários e preparação de indicadores. Para conteúdos do portal, nomes de serviços, descrições, horários e títulos de leis podem passar por abas de tradução no Google Sheets.
4. **BigQuery:** tabelas de origem e tabelas prontas para análise ou publicação.
5. **Consumo:** views e tabelas analíticas alimentam os painéis Power BI; tabelas de conteúdo alimentam a exportação JSON do portal estático.

## Inventário das tabelas

Os nomes abaixo correspondem às tabelas e views usados ou documentados no projeto. O conjunto disponível pode variar conforme a etapa do ETL executada.

### Indicadores e análise

| Tabela ou view | Conteúdo e finalidade |
| --- | --- |
| `db_hc_onu_ods` | Indicadores globais dos Objetivos de Desenvolvimento Sustentável relacionados a violência por parceiro, violência sexual por não parceiro e mortalidade por suicídio. |
| `db_hc_homicide` | Registros de homicídios de mulheres por parceiro íntimo ou familiar, usados nas análises globais. |
| `db_hc_physical_violence` | Dados globais de violência física por parceiro íntimo. |
| `db_hc_sexual_violence` | Dados globais de violência sexual por parceiro e/ou por não parceiro, conforme a série de origem. |
| `WPP_2024` | População feminina por país e ano, usada como denominador para cálculos de taxas quando aplicável. |
| `vw_ods_global` | View analítica dos indicadores globais derivados das séries ODS. |
| `vw_homicide` | View analítica dos registros de homicídios. |
| `vw_physical_violence` | View analítica de violência física por parceiro. |
| `vw_sexual_violence` | View analítica de violência sexual. |
| `sinesp_vde` | Registros brasileiros de violência contra mulheres por UF, período e tipo de ocorrência, incluindo feminicídio e outras categorias disponíveis na fonte. |
| `sinan` | Notificações brasileiras de violência interpessoal, incluindo violência doméstica e sexual, conforme os campos disponibilizados. |
| `inss_beneficios` | Benefícios previdenciários usados no recorte de saúde mental/burnout documentado no projeto. |
| `vw_femicide_br` | View brasileira de feminicídio, preparada para análise por UF e período. |

### Referência geográfica do portal

| Tabela ou view | Conteúdo e finalidade |
| --- | --- |
| `dim_paises` | Dimensão de países com códigos ISO alpha-2/alpha-3, nomes em português, inglês e espanhol e coordenadas quando disponíveis. |
| `vw_portal_countries` | Referência de países usada pelo portal, incluindo códigos, nomes e URL de ajuda por país. |

### Contatos, leis e recursos do portal

| Tabela | Conteúdo e finalidade |
| --- | --- |
| `db_contacts` | Registros de serviços e contatos especializados coletados do NO MORE; inclui país, nome do serviço, canal, telefone, categoria e fonte. O exportador usa os campos de nome traduzido quando disponíveis. |
| `db_portal_contacts_translated` | Saída documentada da etapa de tradução dos nomes de serviços de `db_contacts`. É uma tabela intermediária de tradução; confirme a consolidação das colunas traduzidas em `db_contacts` antes da exportação, pois o exportador atual lê `db_contacts`. |
| `db_contact_country_links` | Links oficiais das páginas de apoio por país identificados no diretório NO MORE. |
| `db_laws` | Base de leis e medidas: registros da UN Women e contribuições aprovadas do formulário Help Us, com identificador estável. |
| `db_portal_laws_translated` | Títulos de leis em português, inglês e espanhol prontos para uso no portal. |
| `db_portal_helpus_form` | Snapshot interno das respostas e campos de moderação do formulário. Pode conter e-mail do colaborador; não é tabela pública do portal. |
| `db_portal_helpus_resources` | Recursos aprovados enviados pelo formulário e registros de abrigos consolidados para tradução. Os dados publicados excluem e-mail e metadados privados de moderação. |
| `db_portal_resources_translated` | Recursos de abrigo prontos para o portal, com nomes de serviço traduzidos e campos localizados quando disponíveis. |
| `db_portal_helpus_additional_resources` | Recursos adicionais extraídos do NO MORE e do Help Us antes da etapa de tradução. |
| `db_portal_helpus_additional_resources_translated` | Recursos adicionais preparados para o portal, com `service_name_pt_br`, `service_name_en` e `service_name_es`, além dos campos traduzidos de descrição/horário quando há conteúdo de origem. |

### Arquivos de saída

| Saída | Uso |
| --- | --- |
| `data/hercall.json` | JSON por país consumido pelo portal estático. Reúne contatos, leis, abrigos/recursos e recursos adicionais conforme a consulta do exportador. |
| Relatórios Power BI | Camada de visualização para exploração dos indicadores globais e brasileiros. |

## Fontes de dados representadas

As fontes documentadas incluem UN Women/UNODC, séries ODS da ONU/OMS, estimativas populacionais WPP 2024, OIT/Lloyd's Register Foundation/Gallup, SINESP, SINAN e INSS. Para o diretório de serviços, o projeto usa NO MORE e WAVE, além de contribuições comunitárias submetidas e revisadas pelo Help Us.

A disponibilidade e o último ano variam por indicador e por país. Por isso, comparações devem preservar o ano de referência, a cobertura e a metodologia da fonte; valores ausentes não devem ser interpretados como zero.

## Regras importantes de publicação

- Países são associados por códigos ISO para reduzir divergências de grafia entre fontes.
- Registros enviados pela comunidade passam por revisão antes de serem publicados.
- Informações pessoais e campos de moderação permanecem nas tabelas internas; o exportador deve consumir apenas campos públicos.
- Traduções são mantidas em colunas próprias por idioma. O nome original do serviço é preservado para referência.
- Indicadores com denominadores populacionais usam a população correspondente ao mesmo país e ano sempre que aplicável.
- A imagem representa o fluxo desejado; a execução do GitHub Actions e a exportação JSON precisam estar funcionando para que a publicação seja ponta a ponta.

## Fontes institucionais

- [UN Women — Global Database on Violence against Women](https://data.unwomen.org/global-database-on-violence-against-women)
- [UNODC Data Portal](https://data.unodc.org/)
- [ONU — API de dados dos ODS](https://unstats.un.org/sdgapi/)
- [OMS — Global Health Observatory](https://www.who.int/data/gho)
- [WPP 2024 — UN DESA Population Division](https://population.un.org/wpp/)
- [OIT — Experiences of violence and harassment at work](https://www.ilo.org/publications/major-publications/experiences-violence-and-harassment-work-global-first-survey)
- [SINESP — Ministério da Justiça e Segurança Pública](https://www.gov.br/mj/pt-br/assuntos/sua-seguranca/seguranca-publica/sinesp-1)
- [DATASUS](https://datasus.saude.gov.br/)
- [NO MORE Directory](https://nomoredirectory.org/)
- [WAVE Network — Find Help](https://wave-network.org/find-help/)

## Estrutura sugerida no repositório

```text
README.md
assets/
└── hercall-data-pipeline.svg
```

Copie o conteúdo deste README para a raiz do repositório do HerCall, caso queira que esta documentação seja a página inicial do GitHub. O SVG pode permanecer em `assets/` para que a imagem continue aparecendo no README.
