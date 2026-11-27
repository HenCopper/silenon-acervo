# Como contribuir com o Acervo Silenon

Toda ajuda para revisar questões, corrigir formatação ou adicionar novos cadernos é bem-vinda.

## Regras básicas para novos cadernos

1. **Organização de pastas:** coloque provas oficiais em `bancos/oficiais/<banca>/<ano>/` e listas temáticas em `bancos/comunidade/<tema>/`. Nunca solte arquivos `.zip` na raiz.
2. **Formato interno do `.zip`:** todo pacote deve seguir o `schema_version: 2.0.0`, contendo `manifest.json`, `question_bank.json` e a pasta `questoes/<codigo>/questao.json` com imagens leves em `.webp` ou `.svg`.
3. **Fontes e direitos:** inclua sempre a referência da prova oficial e nunca envie material protegido por direitos autorais comerciais privados (como apostilas pagas de cursinhos).
4. **Atualização de catálogo:** registre o novo pacote em `catalog.json` e no índice correspondente dentro de `indices/` usando caminho relativo em `zipUrl`.

## Validação automática

Ao abrir um Pull Request, o workflow `.github/workflows/validar-acervo.yml` verifica automaticamente se os JSONs são válidos, se todos os caminhos em `catalog.json` existem e se cada `.zip` abre sem erros.
