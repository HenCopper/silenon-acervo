<div align="center">

# Acervo Silenon

**Biblioteca aberta de cadernos de questões formatados para estudo offline no Silenon.**

*Silêncio para pensar. Método para lembrar.*

![Formato](https://img.shields.io/badge/Schema-v2.0.0-254878?style=flat-square)
![Provas](https://img.shields.io/badge/Cadernos_Dispon%C3%ADveis-8-254878?style=flat-square)
![Imagens](https://img.shields.io/badge/M%C3%ADdia-WebP_%2B_SVG-43526b?style=flat-square)
![Uso](https://img.shields.io/badge/Uso-Educacional_Gratuito-2e6f40?style=flat-square)

</div>

## O que tem aqui

Este repositório reúne provas oficiais revisadas e empacotadas no padrão aberto do **Silenon** (`schema_version: 2.0.0`), com textos de apoio estruturados, imagens otimizadas em WebP/SVG, gabaritos conferidos, justificativas por alternativa e calibração TRI oficial do INEP quando já publicada.

Os arquivos `.zip` ficam organizados por escopo, banca e ano para que o acervo possa crescer para milhares de cadernos sem bagunçar a raiz do projeto nem quebrar links antigos.

## Cadernos disponíveis

| Edição | Prova | Questões | TRI oficial | Arquivo |
| :--- | :--- | :---: | :---: | :--- |
| **ENEM 2026** | 1º Dia (Caderno 1 Azul: Linguagens e Humanas) | 95 (Inglês + Espanhol) | Aguardando INEP | [`ENEM_2026_Dia1_Caderno1_Azul.zip`](bancos/oficiais/enem/2026/ENEM_2026_Dia1_Caderno1_Azul.zip) |
| **ENEM 2026** | 2º Dia (Caderno 7 Azul: Natureza e Matemática) | 89 válidas (Q159 anulada) | Aguardando INEP | [`ENEM_2026_Dia2_Caderno7_Azul.zip`](bancos/oficiais/enem/2026/ENEM_2026_Dia2_Caderno7_Azul.zip) |
| **ENEM 2025** | 1º Dia (Caderno 1 Azul: Linguagens e Humanas) | 95 (Inglês + Espanhol) | Calibrado | [`ENEM_2025_Dia1_Caderno1_Azul.zip`](bancos/oficiais/enem/2025/ENEM_2025_Dia1_Caderno1_Azul.zip) |
| **ENEM 2025** | 2º Dia (Caderno 8 Verde: Natureza e Matemática) | 87 válidas | Calibrado | [`ENEM_2025_Dia2_Caderno8_Verde.zip`](bancos/oficiais/enem/2025/ENEM_2025_Dia2_Caderno8_Verde.zip) |
| **ENEM 2024** | 1º Dia (Caderno 1 Azul: Linguagens e Humanas) | 95 (Inglês + Espanhol) | Calibrado | [`ENEM_2024_Dia1_Caderno1_Azul.zip`](bancos/oficiais/enem/2024/ENEM_2024_Dia1_Caderno1_Azul.zip) |
| **ENEM 2024** | 2º Dia (Caderno 7 Azul: Natureza e Matemática) | 89 válidas | Calibrado | [`ENEM_2024_Dia2_Caderno7_Azul.zip`](bancos/oficiais/enem/2024/ENEM_2024_Dia2_Caderno7_Azul.zip) |
| **ENEM 2023** | 1º Dia (Caderno 1 Azul: Linguagens e Humanas) | 95 (Inglês + Espanhol) | Calibrado | [`ENEM_2023_Dia1_Caderno1_Azul.zip`](bancos/oficiais/enem/2023/ENEM_2023_Dia1_Caderno1_Azul.zip) |
| **ENEM 2023** | 2º Dia (Caderno 6 Cinza: Natureza e Matemática) | 89 válidas | Calibrado | [`ENEM_2023_Dia2_Caderno6_Cinza.zip`](bancos/oficiais/enem/2023/ENEM_2023_Dia2_Caderno6_Cinza.zip) |

## Estrutura do repositório

```text
acervo-silenon/
├── catalog.json                  # Catálogo principal consumido pela Biblioteca do Silenon
├── indices/                      # Índices segmentados por banca/área para escalar o catálogo
│   └── enem.json
├── bancos/
│   ├── oficiais/                 # Provas oficiais organizadas por banca e ano
│   │   └── enem/
│   │       ├── 2023/
│   │       ├── 2024/
│   │       ├── 2025/
│   │       └── 2026/
│   └── comunidade/               # Espaço reservado para listas temáticas e cadernos compartilhados
└── .github/
    ├── ISSUE_TEMPLATE/           # Formulários para reportar erros ou sugerir novas provas
    └── workflows/                # Validação automática de integridade dos JSONs e pacotes .zip
```

## Como usar

1. Abra o **Silenon** e acesse a **Biblioteca** para baixar os cadernos diretamente com um clique.
2. Se preferir importar manualmente, baixe qualquer arquivo `.zip` da tabela acima e envie para o aplicativo (ou abra pelo compartilhamento do sistema no celular).

## Como contribuir

Encontrou um erro de digitação, imagem faltando ou gabarito divergente?

* **Sem programar:** abra uma issue usando o modelo [**Reportar erro em questão**](../../issues/new/choose).
* **Enviando correções ou novos cadernos:** leia o guia rápido em [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Direitos e fontes

Os enunciados, textos de apoio, imagens originais, gabaritos e microdados das provas oficiais pertencem às suas respectivas instituições organizadoras (como o **INEP / MEC** no caso do ENEM) e são distribuídos aqui exclusivamente para fins educacionais e de estudo gratuito. A estrutura de empacotamento, índices e fluxos de validação deste repositório seguem a licença [MIT](LICENSE).
