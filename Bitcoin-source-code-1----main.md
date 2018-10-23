從bitcoind.cpp裡面可以看到main函數  
初始化過程解析  
main -> SetupEnvironment(設置環境) -> noui_connect(連接bitcoind信號處理對象)  
-> AppInit(初始化) -> ParseParameters(參數解析) -> 參數處理  
-> InitLogging(初始化Log) -> InitParameterInteraction(初始化參數)  
-> AppInitBasicSetup(初始化基本上下文環境) -> AppInitSanityChecks(應用程序完整性檢查)  
-> AppInitMain(應用程序運行主函數) -> WaitForShutdown(循環等待關閉信息)  
-> Shutdown(關閉)  
  

[比特幣源代碼研讀之一](https://www.jianshu.com/p/2c2b0c0af659)  
  
## SetupEnvironment 設置環境  
將會涉及到的文件包括  
**src/bitcond.cpp、src/util.h、src/util.cpp、src/noui.h、src/noui.cpp、  
ui_interface.h、ui_interface.cpp**  
  
SetupEnvironment在src/util.cpp中  
util.cpp主要實現了服務器/客戶端環境的設置, 包括參數處理, 配置文件解析, Log紀錄以及線程封裝等等的初始化  
  
SetupEnvironment分成3個部分組成  
```Cpp
#ifdef HAVE_MALLOPT_ARENA_MAX
    // glibc-specific: On 32-bit systems set the number of arenas to 1.
    // By default, since glibc 2.10, the C library will create up to two heap
    // arenas per core. This is known to cause excessive virtual address space
    // usage in our usage. Work around it by setting the maximum number of
    // arenas to 1.
    if (sizeof(void*) == 4) {
        mallopt(M_ARENA_MAX, 1);
    }
#endif
```