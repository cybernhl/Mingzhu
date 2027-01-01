# 05 現況技術地圖與接手路線

狀態：範例頁 v13（2027-01-01，約 6.53MB）。332 審計＋27 重嵌、ODYJ 參數整合、網站探勘交叉核對已完成（見 01 §17）；下一步候選未授權（參數逐類續還原、75 字救字、小說模式）。

## 1. 資料流地圖（白話）

```
注音輸入 ─選字→ Unicode 字 ─查碼表→ 倉頡碼（五代主碼/備選/引擎舊碼）
                                      │
              ┌───────────────────────┼────────────────────────┐
              ▼                       ▼                        ▼
        SCG INT 60H            CGB 引擎生成              簡態直寫 RG:0x886=1
        24×24 點陣             RG 段中間資料              （簡體碼依形輸入）
                                      │
        ┌──────────────┬──────────────┼──────────────┬──────────────┐
        ▼              ▼              ▼              ▼              ▼
     BUFOUT        DATBUF        BFRAME 佇列     BSL/BSR 鋒值    原語呼叫流
     127 點陣      筆畫指令流     逐段字框        逐列增量        11 類原語
        │              │              │              │              │
        ▼              └──────┬───────┘              ▼              ▼
     驗收真值            骨架向量              忠實輪廓        真 path 99.99%
                        （CHANG 映射）        （127 下游）    參數71.5%+擬合28.5%
```

每一層都是攔引擎自己的中間資料，不是外部描邊。層級越上游越接近真向量、還原成本越高；越下游越忠實像素、放大越見階梯。

## 2. 覆蓋數字表（現行，引用前查 04）

| 集 | 候選 | 點陣 | 骨架 | 忠實輪廓 | 真向量資料 |
|---|---|---|---|---|---|
| 繁體 | 21,469（漢字 20,910） | 19,300 | **16,779**（審計停用 75 移除、救回 27 重嵌） | **16,704** | 16,779 字有資料，真 path 呼叫比顯示字集 **99.99%**（參數 71.5%＋擬合 28.5%） |
| 簡體 | 有碼 2,767（異形候選 4,050） | 無真點陣（SCG 無切態） | **1,794/2,767** | 1,791 | 1,794 字有資料 |

- 繁失敗 2,320＋疑似 117＋審計停用 75 仍無骨架；其／業／都／民／馬、底／低／抵等救不了（候選碼全 err/掛死/錯形）。
- 簡仍排除 973 字（2,767-1,794）；马／语／鸡／个／会／业等救不了；原集抽樣殘餘錯形上限約 21 字可能。
- 骨架 F1t 全集 0.886、常用 500 0.875；真 path 面積比約 **100.0%**（99.996%），退 span 42 次，全真 path 字 18,553/18,573，逐字對引擎 IoU mean 0.9935。
- 332 字已全目視審計：正確 230、錯形 99、疑似 3；27 字重嵌顯示、75 字停用退點陣（資料已移除）；雙標保留（ENGINE_CODES 306）。文傳表交叉核對無判定推翻（見 04 E11）。

## 3. 檔案與報告索引

範例頁：`files/zhuyin-chu-font-demo.html`（v13 6,525,662 bytes 約 6.53MB，gzip 打包、DecompressionStream 解壓，需現代瀏覽器，headless 載入無 pageerror；未真手機實測觸控）。

原始報告（`hidden_files/`，repo 放 `docs/reports/`）：
- 五項：`files/朱邦復字庫五項報告-2026-12-31.md`、`compose-font-official-check.md`、`wayback-inventory.md`
- 授權／書／反編：`license-hunt-2027-01-01.md`、`asm-art-notes-2027-01-01.md`、`cgb-disasm-feasibility-2027-01-01.md`
- 攔截各層：`datbuf-intercept-2027-01-01.md`、`component-ref-restore-2027-01-01.md`、`per-segment-frame-2027-01-01.md`、`faithful-outline-probe-2027-01-01.md`、`faithful-outline-embed-2027-01-01.md`、`upstream-true-vector-probe-2027-01-01.md`、`true-vector-stage1-2027-01-01.md`、`true-vector-stage2-2027-01-01.md`、`display-code-fix-2027-01-01.md`、`audit-332-2027-01-01.md`、`true-vector-param-2027-01-01.md`、`site-explore-2027-01-01.md`、`integration-v13-2027-01-01.md`
- 骨架／簡體：`skeleton-full-charset-2027-01-01.md`、`skeleton-quality-simplified-2027-01-01.md`、`simplified-chinese-hunt-2027-01-01.md`、`simplified-mode-test-2027-01-01.md`
- 救字：`rescue-failed-chars-2027-01-01.md`、`rescue-simplified-2027-01-01.md`（deprecated 部分見 04）、`rescue-simplified-fix-2027-01-01.md`
- 材料目錄：`archive/`（封存 zip＋headers）、`extracted/`（解壓源碼／書文字）、`proto/`、`datbuf/`、`skeleton/`、`quality-simplified/`、`component-ref/`、`per-segment-frame/`、`outline-probe/`、`faithful-outline-embed/`、`rescue*/`、`upstream-probe/`、`true-vector-stage1/`、`true-vector-stage2/`、`display-code-fix/`、`audit-332/`、`true-vector-param/`、`site-explore/`、`site-cache/`（全站快取索引，見 manifest.md）、`integration-v13/`

## 4. 已知限制／未驗證

- 骨架複合部件仍近似；同 handler 取捨（用／明／龜）未完全修好；姿等少數字逐段框後小幅變差。
- 忠實輪廓 127 下游，逾約 384px 階梯；80 字頭形語意未還原退骨架。
- 真向量僅明體、形狀常數與擬合只在 127 字框驗證、小尺寸 hinting 不複刻；擬合部分（28.5%）非參數函式（換字框/粗細不能重算），ODYJ 上下文調整與 bend=31 子集保留擬合，退 span 42 次（WFR 41、JBMM 1）。ODYJ 參數邊界為逐列折線鏈，1024px 見折線段（非階梯、非 spline）。
- 宋／黑／圓字體變體未測（跳表已定位）；直／橫變（BL=5/7）未做。
- 簡體原集殘餘錯形抽樣上限約 21 字；替代候選第 4 名以後未目視。
- 繁體 332 字已全目視審計（75 字停用）；非 332 字選碼身分未目視，錯率不可外推；掛死碼 22 個清單在 skeleton 材料。崮輪廓差 5px 未嵌入。
- 未驗證：真手機觸控、非 Chromium DecompressionStream、EBK 解碼、五代手冊 OCR、留言板全量、CDX 全站、fontdata2010 與 scg T/I 同源逐 byte、DEMO/DEMO1 按鍵無反應原因、18,000 字轉 WOFF2 體積。
- 授權：非商業；商用／公開散布原始包須另取得授權（見 README）。

## 5. 接手路線（每條前置／風險，未授權勿自行推進）

### A. 75 停用字救字／全集身分審計（未授權）
75 字候選碼已全試（err/掛死/錯形），救字須例外字表舊碼全集或部件級比對；非 332 字選碼身分未目視，同 IoU 機制值得另開審計。前置：嚴格目視流程（E1/E11 教訓，留逐字紀錄）。風險：影像配對不可靠，寧缺勿錯；覆蓋可能再下降屬正確結果。

### A2. 參數函式逐類續還原（未授權）
ODYJ 已還原子集（v13）；續推 CPI/QAMO/QKMF/WFR/IPI/NU/LNE 有頭斜：反匯編 handler→軌跡轉譯（MODXY 已 exact 可共用）→逐筆 IoU≥0.97 門檻選入，CPI 模板 median 約 0.98 預期最易。ODYJ 上下文/bend31 需把狀態存進 blob（格式變更）或重演筆畫順序。每類達標才換，未達標保留擬合並標示。

### B. 字體變體與直橫變
宋／黑／圓跳表已定位（upstream §1），BL=5/7 直橫變、BL=3 SETFNT 粗細。前置：明體全類還原或至少驗收框架複用。風險：每字體形狀常數重驗，體積倍增；先少數字探查再決定。

### C. 救字深化
抽例外字表舊碼全集、OCR／部件級比對、簡體替代候選深挖。前置：嚴格目視流程（E1 教訓）。風險：影像配對不可靠已證實，不要放寬門檻；收益遞減（繁救 23、簡淨救約 226）。

### D. 小說模式（未選）
文字層／顯示層分離＋TTS 逐句高亮，零件：字庫畫字＋既有 MOSS TTS。前置：使用者授權。限制：缺字混排、破音字、換行翻頁標點自理。

### E. Compose Multiplatform 接入（只評估）
產生器移植 common Kotlin＋Canvas，或離線轉 WOFF2。前置：授權範圍確認（非商業）、Unicode→倉頡碼對照、缺字 fallback（1.12 子集／1.13 自架）。一般多語系主力不建議，定位離線繁中模組。未授權實作。

### F. 保存補完
CDX 解封重掃、EBK 解碼、五代手冊 OCR、留言板定點深挖、著作書目全盤點。前置：低速禮貌、遇擋停。價值：提示可能再解卡點（前兩次書中提示都中）。

## 6. 交接檢查清單

- [ ] 讀 README＋04，確認不用 deprecated 數字
- [ ] 依 manifest 核封存雜湊，DOSBox 跑通「明」
- [ ] 範例頁四模式截圖驗證，大小／載入記錄
- [ ] 新工作先給編號選項、使用者選了才做；未選項目不推進
- [ ] 每輪報告附證據、更新本文件組時間線與覆蓋表
