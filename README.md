# DS Tutor Lab（資料結構互動教學網頁）

## 如何執行（本機）
1. 下載本資料夾
2. 直接用瀏覽器打開 `index.html`（Chrome/Edge 皆可）
   - 若瀏覽器因 module 安全限制無法直接開啟，請用簡易本機伺服器：
   - Python：
     ```bash
     python -m http.server 8000
     ```
     然後開 `http://localhost:8000`

## 如何上傳成網址（GitHub Pages 最簡單）
1. 建一個 GitHub repository
2. 把整個資料夾內容上傳到 repo 根目錄
3. Settings -> Pages -> Branch 選 main / root -> Save
4. 會得到一個公開網址，即可繳交

## 功能
- Arrays：append / insert / remove / linear search（動畫）
- Stacks & Queues：push/pop、enqueue/dequeue
- Linked Lists：insert head、insert/delete by index、traverse 動畫
- Trees：BST insert、search 路徑動畫
- Graphs：BFS / DFS 動畫
- Big-O：表格摘要 + 外部資源連結

## 可延伸（加分方向）
- Sorting 視覺化（bubble/merge/quick）
- Heap / Priority Queue
- Hash Table（collision、load factor）
- Graph shortest path（Dijkstra）
