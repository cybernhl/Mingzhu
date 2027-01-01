# 02 方法手冊：抓站、封存、DOSBox 攔截與驗收

白話原則：舊程式只在隔離環境跑、原檔永遠不改、每一層資料都拿引擎自己的輸出驗收、數字附證據。術語第一次出現先定義。

## 1. 低速抓站禮儀（cbflabs.com）

站方有讀取速度限制，且是已故作者的工作室站，禮貌與保存同等重要。

- 請求間隔約 **8 秒**、不平行轟炸；先抓入口頁 HTML 留底，再依頁面連結逐一下載。
- 遇 **429／封鎖就停下記錄，不換 IP、不繞**。Wayback CDX API 三次 429 後改用 Availability API 逐項查關鍵 URL，不重試轟炸（`wayback-inventory.md`）。
- 下載即算 SHA-256、記大小、來源 URL、伺服器 Last-Modified、取得日期（manifest 格式見下）。
- 留言板用站內搜尋關鍵字定點查（如簡體追查 11 組關鍵字、授權追查約 10 頁），不逐則翻全量（編號九千多，量大＋限速）。

### 封存清單（2026-12-31 首批，`朱邦復字庫五項報告-2026-12-31.md`）

| 檔案 | 大小 bytes | SHA-256（前綴） | 來源 |
|---|---|---|---|
| scg.zip | 189,651 | 063d0f05… | id=62&down=1 |
| scg_yang.zip | 15,225 | 7e159ad7… | id=62&down=2 |
| fontdata2010-new.zip | 227,924 | 6080fa08… | id=488&down=1 |
| testfont2010.zip | 795,049 | ef951fe1… | id=487&down=1 |
| gif_cg.zip | 67,920 | da41c880… | id=516&down=1 |
| gif_cg_book.zip | 115,619 | 72d16d67… | id=25&down=1 |
| asm_u8.zip | 162,366 | 5cad76d9… | 著作下載（組合語言的藝術 utf8 版） |
| asm_book.zip | 249,680 | e0d6be0f… | 同上舊版 |

上游探查另低速下載 6 包（含五代手冊影印版 45,796,121B、漢字基因 EBK 66,228B、中文電腦漫談 EBK 105,430B，SHA 見 `upstream-true-vector-probe-2027-01-01.md` §5）。完整雜湊以原報告為準；repo 只放 manifest，不放原始包（見 README）。

## 2. DOSBox 隔離執行

- 環境：js-dos 後端 emulators 8.5.3（DOSBox wasm）在 Node/Bun 內跑；**不在主系統直接執行舊 EXE**。
- 基本驗證：autoexec 跑 SCG.EXE（常駐 INT 60H）→ SCGDEMO.EXE，640×480，模擬鍵入 A、B、空白輸出「明」，截圖留證。
- 批次抽取：自寫 DOS 程式（手組譯 .COM）在 DOSBox 內呼叫介面、把結果寫檔，再由宿主讀回。掛死碼（22 個，如底 ihpm）逐一記錄跳過，批次要有逾時與續跑機制，不要讓一碼卡死全批。
- 原檔驗證：每輪 patch 前後算 CGB.EXE／SCG.EXE SHA-256，確認一致才算數。

## 3. 第一層：INT 60H 點陣 dump（SCG.EXE）

介面（源碼 TSR.ASM＋實測）：
- DS:SI-1 = 尺寸（0=15×15、1=15×16、2=22×24、3=24×24）；DS:SI = 倉頡序碼（A=1…Z=26，不足五碼補 0，重複字加 X）。
- 回傳 DS:SI 指向 TSR 內部緩衝點陣；DS:SI-6=3 表示無此字。
- 批次法：DUMP.COM 逐字呼叫 size=3，dump 24×24 點陣。候選字集來自 Rime 倉頡五代碼表，逐字試主碼、失敗試其他碼（第 2 碼救 80 字、第 3 碼救 4 字）。
- 注意：SCG 無繁簡切態介面，五代簡碼餵入多對到別字或缺字；簡體點陣須舊代簡碼表（未取得），不要拿繁體冒充簡體點陣。

## 4. 第二層：loader patch 記憶體副本，逐字呼叫引擎（CGB.EXE）

CGB 是向量展示程式，只畫螢幕無批次介面；解法是自寫 loader 在 DOSBox 內接管：

1. DOS 配置記憶體，讀入 CGB.EXE 影像（跳 512B MZ header），套 relocation（33 筆給出段佈局：四字形資料段＋RG 工作段 0x1E0D＋CG 程式段 0x1EDA＋三查表段）。
2. 只在**記憶體副本** patch：CGENTR 結尾 `ret`(0xC3)→`retf`(0xCB)，讓外部 far call 能返回。原檔不動。
3. 逐字 far call 引擎入口 CGENTR（**CG:0x0288**；探查報告初寫 0x0388 已更正，功能分派表在 CG:0x0270），BL=0 生成、BL=3 SETFNT 設字框、BL=1 切態（但 CH 被清零失效，簡態直寫 RG:0x886=1）。
4. 生成後 dump 整個 RG 段（工作段），所有中間資料都在裡面。

RG 段地圖（段內偏移，`datbuf-intercept-2027-01-01.md`）：
- +0x11 BUFIN 輸入碼；+0x20 BUFOUT 點陣（128×128，列寬 16B）
- +0x848 參數區；+0x848 起 BFRAME 逐段框佇列（每段 4B [x1,x2,y1,y2]）
- +0x860 CHANGX／+0x870 CHANGY 格點→像素查表；+0x886 BFCONTY 繁簡態
- **+0x89F DATBUF 筆畫指令流（100 bytes）**；+0x903 BSL 左鋒／+0x983 BSR 右鋒（各 128B）

## 5. 第三層：DATBUF 筆畫流解析（骨架）

格式（源碼 MOD2＋實測，`datbuf-intercept`、`component-ref-restore`）：
- 普通筆畫 `[start][end]`，兩 byte 皆 ≥0x10，16×16 格點座標直線。
- 單點 `[at][next≤0x0F]`，next 重讀為下一指令。
- 複合筆形 `[op 0x01–0x0F][end][start]`（**3 bytes**，116 handler 依 bbox 與象限畫形；骨架版以方向分變體近似）。
- 分隔 `0x00`：**段界，跳過續讀下一段**（不是結束！舊解析器在此 break 是組件缺件根因，見 04）；`00 00` 多組件中途亦出現、後續仍有指令；`[0e/0f,00]` 跳二 byte。
- 驗證尺寸無關：同字 127 與 23 字框 DATBUF 逐 byte 相同。
- 選碼驗收：BUFOUT（127）與 SCG 點陣（24）bbox 正規化 IoU，同字多碼取最高；IoU<0.18 疑似對錯排除（經驗門檻，見陷阱）。

## 6. 第四層：逐段字框 BFRAME＋CHANG 映射

- 引擎在進 STROKE（CG:0x15F3）前已把逐段 BFRAME 佇列算好（RG:0x848），不必逐段 hook：loader 把 STROKE 入口 5 bytes patch 成 far jmp 到 hook，複製佇列後還原原指令跳回，繪製照常（`per-segment-frame-2027-01-01.md`）。
- 段界判定：強標記（00 00、[0e/0f,00,00]）＋獨立單 00 候選，依攔截段數選取，18,519 字全數足夠；唯一「虍」特殊路徑未觸發 hook，全框近似。
- 映射用引擎 CHANG 非線性表（STFRAM/GFRAME 還原生成，對照實測 MAE 約 0.1px），不用線性均勻映射——**CHANGX[0]=0、[1]=x1，格點 0 在左界外**，線性映射是「心」偏移根因。
- 最終段 CHANG 表套全字反而變差（F1t 0.704），必須逐段套。

## 7. 第五層：BSL/BSR 筆鋒輪廓（忠實輪廓）

- 116 handler 不畫點，只拆原語輸出 BSL/BSR 逐列鋒值，最後經 CDBLK（CG:0x43A）填實。粗細／襯線／尖頭／捺尾都在鋒值裡（127 字框明體直粗 8、橫厚 4）。
- **語意關鍵**：鋒值是逐列**累積增量**，不是絕對邊界：left -= BSL[k]；width += BSL[k]-BSR[k]。誤作絕對值覆蓋僅 10–60%。
- 攔截：hook CDBLK 入口複製 BWAX/BWCX/BWLINE＋BSL/BSR（262B/筆）。重建驗收：與 BUFOUT 逐像素比對，精確一致才嵌入（全集 99.58%），不過退骨架。
- 編碼：像素邊界多邊形、無簡化、往返解碼全數一致，gzip 約 104.8B/字。
- 誠實標示：127 下游輪廓，放大逾約 384px 見階梯。

## 8. 第六層：上游原語攔截（真向量）

- 11 類原語入口與 10 張風格跳表（明／宋／黑／圓）全定位（`upstream-true-vector-probe` §1）；hook 原語入口記錄呼叫流（參數在暫存器：如 DTWC 橫 x1=AH、x2=AL、y=CH、point=DL；JBMM 直 cx=AH、y1=CH、y2=CL、head=DH、tail=DL）。
- 形狀函式還原後逐樣本以 CDBLK span 算 IoU 驗收，達標（≥0.97/0.98）才嵌真 path，未達標退 span 標示。第一階段：橫／直 IoU 全 1.0000（直肩部 3 段折線近似弧，明講）、斜線部分達標；斜 ODYJ 卡圓弧鋒值生成器參數映射、點／提未達標。
- 全字集規模：276,517 次原語呼叫、0 掛死，批次約分鐘級；掛死碼清單沿用骨架輪。

### 第二階段：邊界曲線擬合（參數函式未還原時的誠實替代，`true-vector-stage2-2027-01-01.md`）

先講清：這**不是**參數函式還原。參數路線本階段實測卡住——邊界剖面模板回歸（分變體節點回歸＋斜率分桶）ODYJ median IoU 0.77–0.88、WFR 0.93、QAMO 0.60–0.80、QKMF 0.85–0.92，只有 CPI 直鉤 0.98 接近達標；寬約 10px 筆畫要 IoU 0.97，邊界誤差須 <0.2px，模板做不到。ODYJ 左鋒圓擬合殘差 median 約 0.18–0.25px 證明是圓弧，半徑與 ARCCOC 公式 r0=(b²+s²)/(2s) 比值隨彎度 DL0/1/2 約 0.98/1.38/1.94–2.09（方向與源碼 AL 縮放一致），但散布寬（DL2 p5–p95 約 0.53–2.70）、圓心隨斜率漂移，精確映射未解；ODYJ/CPI 另有同參數不同 span（上下文裁切），參數函式還須吃上下文旗標。

擬合方法（逐筆，材料 `hidden_files/true-vector-stage2/work/fitted_lib.js`）：
1. 取該筆 CDBLK span 左右邊界（淺寬筆畫改上下邊界）。
2. Douglas-Peucker 簡化，容差自適應 0.65→0.08，目標 IoU≥0.975。
3. 銳角（<120°）標記保留尖角；控制點 0.25px 量化；頁面以 midpoint quadratic spline 渲染（解析度無關、無階梯）。
4. 多 CDBLK 筆畫（IPI/NU/LNE 有頭）分 sub-shape 擬合；WFR suspect 等寬 span 78 筆語意不確定不擬合、退 span。
5. **門檻：逐筆 IoU≥0.97 才嵌入**（量化後控制點實算、對該筆 CDBLK span 驗收；比探查分級曲線類 ≥0.96 嚴），未達標退 span 標示。
6. Blob type 4 存擬合控制點（delta varint＋sharp bitmap），字頭加 nParam，頁面每字分開標「參數生成 a 筆＋邊界曲線擬合 b 筆」，不冒充參數函式。

結果：擬合嵌入 109,451 次、退 span 619 次（UCPI 441 寬彎鉤尾凹角接合、WFR 119、ODYJ 58、JBMM 1）；逐類 mean IoU 0.978–0.987（斜 0.9830、點 0.9825、提 0.9852、捺 0.9832、鉤 0.9803、彎鉤尾 0.9787、彎鉤主體 0.9830、乙 0.9779）；真 path 呼叫比 60.2%→99.8%、面積 55.9%→99.7%。限制：控制點逐筆嵌入，換字框/粗細級次不能由參數重算；只在 127 字框明體驗證。（下一階段已執行，見下第三階段。）

### 第三階段：ODYJ 參數還原＋擬合回收（`true-vector-param-2027-01-01.md`、`integration-v13-2027-01-01.md`）

- **轉譯而非擬合圓**：fontdata2010 `MODXY.ASM` 全轉譯（NMVOQ/ARCCOC/CIRARC/QKNS，16-bit 語意），逐指令對照舊 CGB 反匯編校正四處版本差異（ARCJJN `ADD SI,10`、ALLIN 多一 leading stosb、MVOQORG 無 `INC DX`、ODYJ 右側 DH=Y2）。解析圓弧 polygon mean IoU 僅約 0.88 不達標，形狀函式直接跑引擎 Bresenham 軌跡生成才是真形狀。書中畫弧五表已被作者以 MODXY 取代（留言板 #9780），不要對書表。
- **ODYJ 參數函式** `odyjPolygons({X1,X2,Y1,Y2,head,bend})`：左弧 MVOQORG＋RCONER 拋物線頭＋右弧，BSL/BSR 累積建邊界鏈 polygon。build-time 逐筆 IoU≥0.97 才寫 blob type5（7 bytes 參數），選入 31,158/45,896（mean 0.9914）；上下文調整（入口 0x32F0 依既有像素改 X2，形狀非參數純函式）與 bend=31（需 BFODYJ 版面狀態不在參數內）靠門檻排除、保留擬合。邊界採逐列折線鏈不做 spline 平滑（忠實、選入較多、尖角保留；目視對照在 integration-v13/shots）。
- **全 sharp 擬合回收**：DP 控制點全標 sharp 直線段，回收 UCPI 441/441＋ODYJ 退 span 58/58（仍標擬合）。WFR 41＋JBMM 1 不回收維持 span。
- **WFR suspect 語意 exact**：left(k)=x1−cumBSL(k)；width(k)=k<3?|4+cumBSL−cumBSR|:max(1,(11−BUFJB1)+cumBSL)，BUFJB1=ctx[0x4c]（明體 7、薄筆 6）。spanRows suspect 分支換此公式、fitCall 移除 suspect 排除，78/78 擬合通過；union vs BUFOUT 差異 769px→9px（殘餘在 suspect 筆畫外）。頁面 span fallback 是 build-time rect 列，無 suspect 邏輯需同步。
- **整合實測 v13**（顯示字集 18,573 字，停用 75 字不計）：參數 71.5%、擬合 28.5%、退 span 42、真 path 99.99%。逐類續還原（CPI/QAMO/QKMF/WFR/IPI/NU）比照 ODYJ 做法：反匯編 handler→軌跡轉譯→IoU 門檻選入，MODXY 可共用。

## 9. 反匯編與朱邦復手法辨識

工具：環境無 Ghidra/capstone 時用 objdump i8086＋自寫 Python 解析；動態證據靠 DOSBox 攔截，不靠靜態猜。
辨識要點（書＋源碼＋實測對照，詳 03）：
- 段名 CG/DG/IG/EG/RG 分類、label＝出處＋功能三字母＋分支代號、緩衝器 B 開頭第二字母表類型——命名即編碼，先依段分類切程式／索引／資料／緩衝。
- 變數住程式段（cs:[] 存取）、表緊貼程式碼，線性反匯編會誤讀；查表 dispatch 遍地（jmp/call [bx+disp]、xlat），靜態邊看不到，須動態追蹤補。
- 參數在暫存器與固定緩衝器，不在堆疊；[SI+n] 先想對稱法／流水線法。
- 專門查寫 CS: 驗橋式法自我修改（CGB 與現存源碼未發現，但不能排除其他程式）。
- fontdata2010 ASM 是 Rosetta 對照表：MOD1/MOD2/MODVEC/MODTRACE 入口清單認段落；但版本與 CGB 不同（2000 vs 2014 整理），細節以實測為準（如 CGENTR 位址、GFRAME 誤差）。

## 10. 驗收指標與陷阱

| 指標 | 用途 | 陷阱 |
|---|---|---|
| IoU（交集/聯集） | 選碼、原語形狀驗收 | 跨尺寸／粗細不同時本來就低（骨架選碼中位 0.418），只作相對判準；密集字形影像配對不可靠，低距離仍大量部首錯 |
| F1t（容忍 1px F1） | 骨架貼合 SCG 點陣 | 線寬影響結論須多線寬複核；逐字變好／變差分布要一起報，不能只報平均 |
| 像素精確一致 | 輪廓重建、真 path 合成 | 只證明同尺寸重建忠實，不證明選碼正確（錯字也能 100% 重建錯形） |
| chamfer 距離 | 救字候選排序 | 系統性失靈於讠/饣等部首差異；門檻放寬＝嵌錯字形，寧缺勿錯 |
| 目視 | 最終裁決 | **宣稱逐字目視必須真的逐字看**（簡體 492 誤報根因）；抽樣要講抽樣率與殘餘上限，不宣稱清零 |
| 系統字型渲染比對 | 僅驗收參考 | 絕不作字形來源；繁簡變體常分數更高，會誤導配對 |

通則：驗收不過不嵌入；覆蓋數下降若因移除錯形，是正確結果，不要為保數字留錯字；被推翻結論保留標 deprecated（見 04）。

## 11. 重現步驟清單（相對路徑，專案根為 goal 目錄）

1. 依 manifest 自 cbflabs 低速重抓六包＋書兩版，核 SHA-256，解壓至 `hidden_files/extracted/`。
2. DOS 實跑驗證：js-dos 跑 SCG+SCGDEMO 鍵入 AB 輸出「明」（腳本 `hidden_files/dosrun/`）。
3. 點陣批次：`hidden_files/proto/`（DUMP.COM、make_dump.js、build_html.js、cangjie5 碼表、libchewing 資料）。
4. DATBUF 攔截：`hidden_files/datbuf/work/`（GRAB.COM、make_grab.py、decode_datbuf.py、run_grab.ts）。
5. 全字集骨架：`hidden_files/skeleton/work/`；品質＋簡體：`hidden_files/quality-simplified/`。
6. 組件續讀：`hidden_files/component-ref/work/`（extract.js、parser_variants.js、build_html_v3.js）。
7. 逐段字框：`hidden_files/per-segment-frame/`；輪廓：`hidden_files/outline-probe/`、`faithful-outline-embed/`。
8. 救字：`hidden_files/rescue/`、`rescue-simplified/`、`rescue-simplified-fix/`。
9. 上游原語：`hidden_files/upstream-probe/`、`true-vector-stage1/`、`true-vector-stage2/`（擬合 `work/fitted_lib.js`）；顯示碼雙標：`hidden_files/display-code-fix/`；332 審計：`hidden_files/audit-332/`；ODYJ 參數：`hidden_files/true-vector-param/`（`shapes_param.js`、`fitted_recovery.js`）；網站探勘：`hidden_files/site-explore/`；v13 整合：`hidden_files/integration-v13/work/`（重抽 prims→`make_true_blob3.js`→`splice_blob.js`→`patch_html_v13.js`→`shoot_v13.js`）。注意：若由舊 `build_html_v9.js` 重建頁面，須併回雙標、審計排除與 v13 TRUE 段，否則退回單標/舊階段且錯形回來。
10. 每輪更新同一範例頁後：headless Chromium 截圖驗證（首頁、候選、整段、各模式、退階標示），記大小／載入／無 pageerror；未真手機實測要明講。

注：部分大型中間 BIN 與 CGB 副本已清理，重現時由封存原包重新抽取；腳本內若有絕對路徑，進 repo 前改相對路徑。
