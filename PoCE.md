# PoCE - Proof of Cross-Chain Evidence

## BCN
- 發行終了 20 年
- Total 1,000,000,000 BCN = 0.05 USD
- 每個 stage 獎勵數量 
- ERC20
- 可原生支援兌換 ETH
- IEO 資金 10% 作為護盤基金 

## stage 打包與 attach 管控
- block scanner
- 每隔 24 小時需進行一次 attach
- challenge module 接收到 attach 資訊時需進行 attach 資訊驗證
- 每個 stage 具有每條鏈與 ipfs 各一名 attacher 與 3 名 auditor
- auditor 根據錢包地址需稽核 1/3 交易內容
- 絕對不能 attach 錯誤的交易資料
- attacher KYC 並記錄可信任的 attacher 於 Ethereum
- pre Attach -> 打包至 IPFS -> attach 至 Ethereum 以外的區塊鏈 -> attach 包含 IPFS 與其他區塊鏈 attach 資訊至 Ethereum

## 獎勵機制
- 打包上鏈即挖礦（目前合約僅支援單一錢包 attach）
- 打包進 ipfs 即挖礦
- 稽核即挖礦
- ipfs 上傳者取得 5% 區塊獎勵
- attacher 均分 80% 區塊獎勵
- auditor 取得 15% 區塊獎勵

## BIP機制
- 從第幾個 stage 開始須檢驗哪幾條鏈

## resolving the split-brain
- 確認 Ethereum 上最終 finalize stage hash
- 確認 Bitcoin 上最終 finalize stage hash
- 廣播確認 Ethereum, Bitcoin 有效紀錄

## sync
node sync
- use Raft

## gsn 惡意節點風險

## gsn sync
(主動) 接收到新交易 -> 檢驗交易合法性 -> 廣播新交易（帶入 gsn）-> 超過半數同意 -> gsn 編號前進  
                                                       -> 超過半數不同意 -> 更新 gsn -> 回到檢驗交易合法性  
(被動) 接收到廣播新交易 -> 檢驗交易合法性 -> 檢驗 gsn -> 通過 -> gsn 編號前進 -> 記錄新交易  
                                                -> 不通過 -> 資料捨棄  

## Gringotts
手續費只收 BCN

## 商業包裝

## Braining Storm
- V chain: VET 產生 VTHO 利息
- POSEIDON NETWORK: 功能幣 QQQ, 權益證明幣PSD