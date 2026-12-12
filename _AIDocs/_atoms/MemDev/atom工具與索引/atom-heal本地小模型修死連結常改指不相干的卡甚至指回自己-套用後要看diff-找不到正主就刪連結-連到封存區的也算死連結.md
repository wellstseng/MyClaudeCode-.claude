# atom-heal本地小模型修死連結常改指不相干的卡甚至指回自己-套用後要看diff-找不到正主就刪連結-連到封存區的也算死連結

- Scope: global
- Author: wellstseng
- Confidence: [臨]
- Trigger: atom-heal, broken_refs, 死連結, L2 自癒, fixed:true, _distant, repoint, Related 修復
- Created-at: 2026-12-12
- Related: atom-edit-meta與atom-heal對專案層atom的缺口與繞法
- Source: session:b77248fc#bb022c26 2026-12-12

## 知識

- [臨] `atom-heal.py --apply --backend ollama`（gemma4:e4b）回 `fixed:true` 不代表修對：一次 13 張裡 9 張被改指到不相干的卡（lua-bridge→collab-experiment、fix-escalation→自己、同一個新目標塞兩次），只有「純刪除」與少數同家族改名（fail-env→failures）可信。
- [臨] 健檢把連到 `_distant/`（封存區）卡片的 Related 也報 not found；封存卡不再注入，當死連結删掉即可。
- [臨] 可靠修法：從 `git show HEAD:<卡>` 取原 Related，去掉死目標後用 `lib.atom_io.edit_metadata(related=...)` 重寫；先在索引與 `_AIDocs/_atoms` 搜關鍵字找改名正主，找不到就刪。

## 行動

- 跑完 atom-heal 一定看 git diff 的 Related 行，改指目標跟原卡主題對不上就改回純刪除
