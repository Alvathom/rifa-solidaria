<!-- Mapa do código gerado pelo Graphify em 20/12/2026 (leitura estrutural, sem IA). -->
# Leia antes de mexer no código

Este arquivo resume a estrutura do código deste repositório: as funções principais, quem chama quem e os grupos do sistema.
Para IAs (Muse, Claude e outras): leiam este resumo primeiro e abram só os arquivos e funções que a tarefa precisa, em vez de ler o repositório inteiro.

Nota: nomes terminados em `.html.js` são os scripts que ficam dentro da página `.html` de mesmo nome.
Este arquivo não é usado pelo site. Pode ser apagado sem quebrar nada.

---

# Graph Report - Alvathom_rifa-solidaria  (2026-12-20)

## Corpus Check
- Corpus is ~3,264 words - fits in a single context window. You may not need a graph.

## Summary
- 39 nodes · 72 edges · 6 communities (5 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- index: closeBackupModal, closeDrawModal, closeEditModal
- index: applyRoleUI, clearSearch, esc
- index: emptyItem, initCloudSync, rebuildData
- index: adminWrite, clip, displayWinner
- index: copyPixKey, copyTextToClipboard, copyWhatsAppList
- index: openBulkReserveModal, openEditModal

## God Nodes (most connected - your core abstractions)
1. `showToast()` - 9 edges
2. `renderGrid()` - 8 edges
3. `rebuildData()` - 7 edges
4. `firstNameOf()` - 6 edges
5. `initCloudSync()` - 6 edges
6. `migrateOldCard()` - 5 edges
7. `adminWrite()` - 4 edges
8. `copyTextToClipboard()` - 4 edges
9. `toggleMultiSelectMode()` - 4 edges
10. `copyWhatsAppList()` - 4 edges

## Surprising Connections (you probably didn't know these)
- `copyWhatsAppList()` --calls--> `firstNameOf()`  [EXTRACTED]
  index.html.js → index.html.js  _Bridges community 3 → community 4_
- `renderGrid()` --calls--> `firstNameOf()`  [EXTRACTED]
  index.html.js → index.html.js  _Bridges community 3 → community 1_
- `rebuildData()` --calls--> `renderGrid()`  [EXTRACTED]
  index.html.js → index.html.js  _Bridges community 2 → community 1_
- `initCloudSync()` --calls--> `migrateOldCard()`  [EXTRACTED]
  index.html.js → index.html.js  _Bridges community 2 → community 3_
- `initCloudSync()` --calls--> `showToast()`  [EXTRACTED]
  index.html.js → index.html.js  _Bridges community 2 → community 4_

## Import Cycles
- None detected.

## Communities (6 total, 1 thin omitted)

### Community 0 - "index: closeBackupModal, closeDrawModal, closeEditModal"
Cohesion: 0.14
Nodes (5): FIREBASE_CONFIG, OLD_DOC_PATH, privMap, pubMap, selectedNumbers

### Community 1 - "index: applyRoleUI, clearSearch, esc"
Cohesion: 0.29
Nodes (7): applyRoleUI(), clearSearch(), esc(), renderGrid(), setFilter(), toggleMultiSelectMode(), updateMultiSelectBar()

### Community 2 - "index: emptyItem, initCloudSync, rebuildData"
Cohesion: 0.40
Nodes (6): emptyItem(), initCloudSync(), raffleData, rebuildData(), startPrivateSync(), updateStats()

### Community 3 - "index: adminWrite, clip, displayWinner"
Cohesion: 0.50
Nodes (5): adminWrite(), clip(), displayWinner(), firstNameOf(), migrateOldCard()

### Community 4 - "index: copyPixKey, copyTextToClipboard, copyWhatsAppList"
Cohesion: 0.60
Nodes (5): copyPixKey(), copyTextToClipboard(), copyWhatsAppList(), exportBackup(), showToast()

## Knowledge Gaps
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `showToast()` connect `index: copyPixKey, copyTextToClipboard, copyWhatsAppList` to `index: closeBackupModal, closeDrawModal, closeEditModal`, `index: applyRoleUI, clearSearch, esc`, `index: emptyItem, initCloudSync, rebuildData`, `index: adminWrite, clip, displayWinner`?**
  _High betweenness centrality (0.017) - this node is a cross-community bridge._
- **Should `index: closeBackupModal, closeDrawModal, closeEditModal` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Why does `renderGrid()` connect `index: applyRoleUI, clearSearch, esc` to `index: closeBackupModal, closeDrawModal, closeEditModal`, `index: emptyItem, initCloudSync, rebuildData`, `index: adminWrite, clip, displayWinner`?**
  _High betweenness centrality (0.014) - this node is a cross-community bridge._
- **Why does `rebuildData()` connect `index: emptyItem, initCloudSync, rebuildData` to `index: closeBackupModal, closeDrawModal, closeEditModal`, `index: applyRoleUI, clearSearch, esc`?**
  _High betweenness centrality (0.009) - this node is a cross-community bridge._