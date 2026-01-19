## Spell Cards Maker

Aplicativo de desktop para Windows que gera cartas de magia de D&D 5e prontas para impressão, em formato de páginas (frente e, opcionalmente, verso com card backs).  
Este diretório é o mesmo usado pelo executável `Spell_List.exe`.

### Aviso importante sobre imagens e direitos autorais

- **Arte das cartas de magia**: as imagens individuais das cartas **não** são distribuídas neste repositório porque foram baseadas em materiais do site [r-n-w.net](https://www.r-n-w.net) e em edições feitas por mim.  
- **Este repositório contém apenas**:
  - o executável e bibliotecas necessárias para rodar o programa;
  - arquivos de configuração/listas em `Spell Lists`;
  - fundos genéricos (`Spell Cards - Background.png`, etc.);
  - **capturas de tela do software em funcionamento** na pasta `images/`.
- **Não há nenhum arquivo baixado diretamente do site** `r-n-w.net` aqui.  
  Para usar o programa com cartas ilustradas, você precisa ter suas próprias imagens (sejam adquiridas lá ou produzidas por você) e colocá‑las na pasta `Individual Spells`, seguindo a organização do projeto.

---

## Como rodar o aplicativo

- Em Windows, basta executar o arquivo **`Spell_List.exe`** localizado na raiz do projeto.  
- Certifique‑se de manter as DLLs do Qt e as pastas `imageformats`, `platforms`, `Resources`, `styles` etc. no mesmo diretório do executável.

---

## Visão geral do funcionamento

O fluxo geral é:

1. Filtrar quais magias estarão disponíveis (por classe, nível e escola).  
2. Montar a lista de magias desejadas na coluna da direita.  
3. (Opcional) Escolher o card back.  
4. Gerar as páginas com as cartas (com ou sem verso).  
5. Salvar/carregar listas de magias para reutilizar depois.

As subseções abaixo explicam tela a tela, **na mesma ordem das imagens da pasta `images/`**.

---

### 1. Tela principal – lista completa de magias

Imagem:  
![Tela principal](images/ui.png)

- **Coluna da esquerda – “All Spells”**:
  - Lista completa de magias disponíveis, com colunas como nome, nível, escola, tempo de conjuração, alcance, duração e fonte.
  - É possível usar o campo **Search** no topo para filtrar rapidamente por nome de magia.
- **Coluna da direita – “Spell List”**:
  - Lista de magias selecionadas que irão para as cartas.
  - Inicialmente vazia ou carregada de um arquivo salvo.
- **Botões de seta**:
  - **Seta para a direita**: adiciona a magia (ou magias selecionadas) da coluna da esquerda para a coluna da direita.
  - **Seta para a esquerda**: remove da coluna da direita as magias selecionadas, devolvendo a lista para o estado anterior.
- **Botões inferiores**:
  - **Add All Spells**: adiciona **todas** as magias atualmente visíveis/filtradas na coluna da esquerda para a coluna da direita.
  - **Remove All Spells**: limpa completamente a lista da coluna da direita.
- **Checkbox “Add Back”**:
  - Quando marcada, o app também gera as páginas de **verso** das cartas usando o card back escolhido.

Também é possível **salvar** e **carregar** listas de magias através do menu (os arquivos de exemplo ficam em `Resources/save files`).

---

### 2. Tela principal com magias já selecionadas

Imagem:  
![Magias selecionadas](images/selected-spells.png)

- A coluna da direita agora está preenchida com as magias escolhidas (no exemplo, magias de uma lista de classe específica).  
- A coluna da esquerda continua mostrando todas as magias disponíveis, permitindo adicionar ou remover mais itens conforme necessário.
- A partir dessa tela, você pode:
  - Ajustar a lista final (adicionando/removendo magias);  
  - Salvar essa seleção para reuso;  
  - Prosseguir para a geração das cartas com ou sem card back, dependendo das opções escolhidas.

---

### 3. Filtros por classe, nível e escola

Imagem:  
![Filtros](images/filters.png)

Essa janela permite limitar quais magias aparecem na lista **“All Spells”**:

- **Filter by Class**:
  - Checkboxes para cada classe (Artificer, Bard, Cleric, Druid, Paladin, Ranger, Sorcerer, Warlock, Wizard).
  - Botões **Select All Classes** e **Deselect Classes** para marcar ou desmarcar tudo rapidamente.
- **Filter by Level**:
  - Checkboxes para **Cantrips** até **9th Level**.
  - Botões **Select All Levels** e **Deselect All Levels**.
- **Filter by School**:
  - Checkboxes para Abjuration, Conjuration, Divination, Enchantment, Evocation, Illusion, Necromancy e Transmutation.
  - Botões **Select All Schools** e **Deselect All Schools**.
- **Botões inferiores**:
  - **Reset List**: volta os filtros para o estado padrão (todas as opções marcadas).
  - **Apply**: aplica os filtros e fecha a janela.
  - **Done** / **Cancel**: sair mantendo ou descartando alterações, conforme a opção.

Os filtros impactam diretamente o que aparece na coluna da esquerda da tela principal.

---

### 4. Adicionar listas inteiras de magias de uma vez

Imagem:  
![Adicionar lista de magias](images/add_spells.png)

Essa janela simplifica o processo de montar uma lista base de magias:

- Você escolhe uma das opções (Artificer, Bard, Cleric, Druid, Paladin, Ranger, Sorcerer, Warlock, Wizard).  
- Ao clicar em **Add**, o programa:
  - Lê o arquivo de lista correspondente dentro da pasta `Spell Lists` (por exemplo, `Wizard Spells.txt`, `Ranger Spells.txt` etc.).
  - Adiciona todas as magias dessa lista diretamente na coluna da direita da tela principal.
- O botão **Cancel** fecha a janela sem fazer alterações.

Isso é útil para criar rapidamente listas prontas de magias por classe, que depois podem ser refinadas manualmente.

---

### 5. Escolha de card backs

Imagem:  
![Card backs disponíveis](images/possible_card_backs.png)

Aqui você escolhe o **verso** das cartas:

- Cada imagem corresponde a um card back temático (Artificer, Druid, Sorcerer, Bard, Paladin, Warlock, Cleric, Ranger, Wizard etc.).  
- Você seleciona um dos card backs por meio dos botões de opção (radio buttons).
- **None**: opção para gerar cartas **sem verso**, mesmo com a checkbox “Add Back” desmarcada na tela principal.
- **Choose**: confirma a escolha do card back atual.
- **Cancel**: fecha sem alterar o card back selecionado anteriormente.

As imagens mostradas aqui dependem do conteúdo da pasta `Individual Spells/Spell Cards - Back` (e/ou recursos equivalentes), que não é distribuída no repositório.

---

### 6. Resultado com card back

Imagem:  
![Páginas com card back](images/result_back.png)

- Exemplo de página gerada com **frente e verso**:
  - Parte superior: cartas com nome da magia, nível, escola, componentes, tempo de conjuração, duração, alcance e texto completo.
  - Parte inferior: cartas com o **card back** selecionado (no exemplo, o verso de Ranger).
- O layout é feito para impressão em folha A4 (ou tamanho equivalente), com marcas de corte pontilhadas entre as cartas.

---

### 7. Resultado sem card back

Imagem:  
![Páginas sem card back](images/result_no_back.png)

- Exemplo de página gerada **somente com a frente** das cartas, sem verso.  
- Útil quando você quer colar as cartas em papel cartão colorido ou usar outro tipo de verso personalizado.

---

## Estrutura de pastas relevante

- **`Spell_List.exe`**: executável principal do programa.
- **`Spell Lists/`**:
  - Contém arquivos `.txt` com as listas de magias:
    - `All Spells.txt`, `Cantrips.txt`, `1st Level.txt` … `9th Level.txt`;
    - listas por classe (`Bard Spells.txt`, `Cleric Spells.txt`, etc.);
    - listas por escola (`Evocation.txt`, `Conjuration.txt`, etc.).
  - Esses arquivos definem **quais magias existem** e como são agrupadas.
- **`Individual Spells/`**:
  - Pasta esperada para as **imagens individuais** das cartas de magia, separadas por nível:
    - `Cantrips/`, `1st Level/`, `2nd Level/` … `9th Level/`;
  - Subpastas para fundos e versos:
    - `Spell Cards - Back/`
    - `Spell Sheets - Back/`
  - **Esta pasta não é incluída no repositório público** por motivos de direitos autorais.
- **`images/`**:
  - Contém apenas **screenshots** usados neste `README`:
    - `ui.png`, `selected-spells.png`, `filters.png`, `add_spells.png`, `possible_card_backs.png`, `result_back.png`, `result_no_back.png`.

---

## Como adaptar o projeto com suas próprias imagens

Se você quiser usar este software com suas próprias cartas:

1. **Prepare/obtenha as artes das magias**  
   - Garanta que você tem direito de uso das imagens (criação própria, material licenciado, etc.).  
   - Crie um arquivo de imagem para cada magia que deseja suportar.

2. **Coloque os arquivos na pasta `Individual Spells/`**  
   - Organize por nível (`Cantrips/`, `1st Level/`, `2nd Level/` … `9th Level/`) e pelos diretórios de backs (`Spell Cards - Back/`, `Spell Sheets - Back/`), seguindo a mesma estrutura esperada pelo app.
   - Use nomes de arquivo coerentes com o padrão já utilizado (o programa associa as magias a partir dessas listas).

3. **Atualize os arquivos em `Spell Lists/`**  
   - Abra os `.txt` relevantes (por exemplo, `All Spells.txt`, `Bard Spells.txt`, `Evocation.txt` etc.).  
   - Se adicionar ou remover magias, ou mudar o nome de alguma, **edite as linhas correspondentes** mantendo o mesmo formato/padrão dos demais registros.
   - Assim o programa reconhecerá corretamente as novas magias e conseguirá gerar as cartas com as imagens que você colocou em `Individual Spells/`.

4. **Teste no aplicativo**  
   - Rode `Spell_List.exe`, filtre e adicione suas magias para confirmar se tudo aparece corretamente e se as cartas são geradas como esperado.
