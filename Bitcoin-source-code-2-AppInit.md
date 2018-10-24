從bitcoind.cpp裡面可以看到main函數  
初始化過程解析  
main -> SetupEnvironment(設置環境) -> noui_connect(連接bitcoind信號處理對象)  
-> **AppInit(初始化)** -> ParseParameters(參數解析) -> 參數處理  
-> InitLogging(初始化Log) -> InitParameterInteraction(初始化參數)  
-> AppInitBasicSetup(初始化基本上下文環境) -> AppInitSanityChecks(應用程序完整性檢查)  
-> AppInitMain(應用程序運行主函數) -> WaitForShutdown(循環等待關閉信息)  
-> Shutdown(關閉)  