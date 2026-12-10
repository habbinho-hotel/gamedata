# Habbinho gamedata

Este repositório contém as configurações, os móveis, as roupas, os efeitos, os sons e as imagens usados pelo Habbinho Hotel, além do script para empacotar esses dados.

## Repositórios do Habbinho Hotel

- [gamedata](https://github.com/habbinho-hotel/gamedata) · Assets e configurações do hotel.
- [client](https://github.com/habbinho-hotel/client) · Cliente Octane.
- [emulator](https://github.com/habbinho-hotel/emulator) · Emulador Polaris.
- [hotel](https://github.com/habbinho-hotel/hotel) · Stack Docker para executar o hotel localmente.
- [nextgen-converter](https://github.com/habbinho-hotel/nextgen-converter) · Fork do conversor de assets.

Consulte também a [lista de repositórios da organização](https://github.com/orgs/habbinho-hotel/repositories).

## Preparar uma versão

O pack brasileiro usa `config/text_translate/ExternalTexts_br.json` para os textos adicionais e `config/furniture_translate/FurnitureData_br.json` para os mobis. Os produtos usam `config/product_translate/ProductData_br.json`. Preserve as chaves de texto, os identificadores e os parâmetros como `%username%` ao editar esses arquivos.

1. Copie para uma pasta vazia fora do checkout os arquivos autorizados para distribuição e uso no hotel. Inclua em `licenses/` as atribuições e os textos exigidos pelas licenças aplicáveis.
2. Organize as pastas `config/`, `clothes/`, `furniture/` e as demais conforme consumidas pelo cliente. Coloque ícones em uma pasta real `icons/` se usados. As configurações exigidas são `EffectMap.json`, `ExternalTexts.json`, `FigureData.json`, `FigureMap.json`, `FurnitureData.json`, `HabboAvatarActions.json`, `ProductData.json` e `UITexts.jsonc`, em `config/`.
3. Gere o pacote com Python 3.9+ e revise a lista de arquivos. A opção `--reviewed` confirma a revisão de procedência e autorização dos arquivos. O comando recusa a raiz de um checkout, links, arquivos ocultos e entradas fora das pastas esperadas. Para a mesma árvore, a ordem e os metadados normalizados permitem comparar builds por SHA-256.

   ```bash
   ./scripts/pack --reviewed /caminho/gamedata-preparado /caminho/releases/gamedata-v0.1.0
   tar -tzf /caminho/releases/gamedata-v0.1.0/gamedata.tar.gz
   (cd /caminho/releases/gamedata-v0.1.0 && sha256sum -c gamedata.tar.gz.sha256)
   ```

4. Valide com as versões de Octane e Polaris selecionadas na stack, incluindo conexão, entrada em um quarto e os assets requeridos pelo avatar e pelo catálogo. A validação do script cobre os caminhos e a sintaxe das configurações. A compatibilidade de IDs, formatos, URLs e o funcionamento do jogo se verificam na stack.
5. Anexe `gamedata.tar.gz` e `gamedata.tar.gz.sha256` à release `gamedata-v0.1.0` e registre a URL versionada e o SHA-256 no repositório `hotel`. Use uma nova tag para qualquer alteração no pacote. Preserve as atribuições exigidas pela licença ao disponibilizar os assets.

Um conjunto pequeno e próprio pode servir como fixture de configuração e entrega local. Use uma pasta preparada separada e siga o mesmo comando. A entrega para jogadores depende de um conjunto autorizado e jogável.
