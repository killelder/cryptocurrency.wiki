初始化過程解析  
main -> SetupEnvironment(設置環境) -> noui_connect(連接bitcoind信號處理對象)  
-> **AppInit(初始化) -> ParseParameters(參數解析) -> 參數處理  
-> InitLogging(初始化Log) -> InitParameterInteraction(初始化參數)**  
-> AppInitBasicSetup(初始化基本上下文環境) -> AppInitSanityChecks(應用程序完整性檢查)  
-> AppInitMain(應用程序運行主函數) -> WaitForShutdown(循環等待關閉信息)  
-> Shutdown(關閉)  
  
## 應用程序初始化AppInit  
這裡才是代表整個比特幣運行的真正開始  
一開始SetupServerArgs在"init.cpp"  
調用了CreateBaseChainParams和CreateChainParams裡面設置了MakeUnique  
針對主鏈, 測試鏈, 私有鏈的設置  
CreateBaseChainParams  
```Cpp
    if (chain == CBaseChainParams::MAIN)
        return MakeUnique<CBaseChainParams>("", 8332);
    else if (chain == CBaseChainParams::TESTNET)
        return MakeUnique<CBaseChainParams>("testnet3", 18332);
    else if (chain == CBaseChainParams::REGTEST)
        return MakeUnique<CBaseChainParams>("regtest", 18443);
    else
        throw std::runtime_error(strprintf("%s: Unknown chain %s.", __func__, chain));
```
MAIN(主鏈)設置了8332, TESTNET(測試鏈)設置了18332, REGTEST(私有鏈)設置了18443作為protocol  
  
CreateChainParams  
```Cpp
    if (chain == CBaseChainParams::MAIN)
        return std::unique_ptr<CChainParams>(new CMainParams());
    else if (chain == CBaseChainParams::TESTNET)
        return std::unique_ptr<CChainParams>(new CTestNetParams());
    else if (chain == CBaseChainParams::REGTEST)
        return std::unique_ptr<CChainParams>(new CRegTestParams());
    throw std::runtime_error(strprintf("%s: Unknown chain %s.", __func__, chain));
```
可以從CChainParams看出針對不同鏈上設置了更多detail的參數  
裡面標註consensus的都是共識參數  
```Cpp
consensus.nSubsidyHalvingInterval = 210000;
consensus.powLimit = uint256S("00000000ffffffffffffffffffffffffffffffffffffffffffffffffffffffff");
consensus.BIP34Height = 227931;
consensus.nPowTargetTimespan = 14 * 24 * 60* 60;
consensus.nPowTargetSpacing = 10 * 60;
consensus.nMinerConfirmationWindow = 2016;
genesis = CreateGenesisBlock(1296688602, 414098458, 0x1d00ffff, 1, 50 * COIN);
```
這幾個在定義著我們所熟知的比特幣規則,  
nSubsidyHalvingInterval 區塊獎勵減半間隔  
powLimit 最小算力  
nPowTargetTimespan 每14天改變一次挖礦難度  
nPowTargetSpacing 每10分鐘出一個塊, 並修改一次算力
nMinerConfirmationWindow 每2016個區塊修改一次難度  
CreateGenesisBlock 創世區塊  
  
值得一提的是私有網路的難度設置的很低, 方便比特幣開發團隊開發時做的調試  
ParseParameters, HelpRequested我這邊跳過  
對於比特幣網路的了解沒有太大的影響  
  
InitLogging()：初始化日誌紀錄。  
InitParameterInteraction()：初始化網路參數。  
AppInitBasicSetup()：註冊相應的消息以及處理方式。  
AppInitParameterInteraction()：設置區塊鏈運行設置區塊鏈運行參數，例如交易費等等。  
AppInitSanityChecks()：Sanity Check是用来檢查比特幣運行時需要的所有庫是否都運行正常。  
AppInitMain()：初始化主程序。  
ShutDown()：關閉所有後台進程並清理程序。  
  
## InitParameterInteraction  
這是對輸入參數的處理  
```Cpp
-bind，綁定監聽地址，方式1
-whitebind，綁定監聽地址，方式2
上面兩個方式都是綁定本地網卡和端口

-connect，是否連接可信任節點
用來連接信任的節點, 不通過dns隨機發現網路中的節點, 默認是不監聽端口, 不接受其他節點的請求

-proxy，代理模式，不需要監聽（listen）
所有消息都由代理伺服器轉發, 保護原始IP隱私, 也是默認禁止監聽

-listen，是否監聽默認地址
-externalip，外部IP設置
-blocksonly，區塊模式
只接受礦工打包成功的區塊, 不接受未確認的交易

-whitelistforcerelay，白名單模式
表示強制轉發從白名單中繼過來的交易信息, 即使違背了本地的策略, 還是要接收
```
  
----------------------------------------------------  
[比特幣源代碼](https://www.jianshu.com/p/dbda5875bdca)  
[比特幣源代碼分析](https://blog.csdn.net/pure_lady/article/details/77898424)  
