前一篇 [Bitcoin source code 1 Block Chain](https://github.com/killelder/cryptocurrency/wiki/Bitcoin-source-code-1----Block-Chain)  
大部分人對於比特幣的了解, 大多都在Block Chain上面  
這邊開始應該是一般人比較沒有接觸到的細節  
  
## OpCodes  
opcode用在標準交易的pubkey scripts  
opcode這邊不太懂opcode, 所以先跳過, 之後還要補  
  
## Address Conversion  
P2PKH和P2SH被拿來用作Bitcoin addresses  
參考[詳解比特幣地址](https://zhuanlan.zhihu.com/p/30290735)  
地址既不是你的钱包私钥也不是公钥，别人光知道地址是无法动用你的资金的，  
不过可以根据公开的区块链信息查阅所有进出这个地址的交易记录    
  
P2PKH (Pay to Public Key Hash) : 以"1"開頭, 用一對私鑰和公鑰控制的錢包  
P2SH (Pay to Script Hash) : 以"3"開頭, 用來多重簽名, SegWit以及一些智能合約, 通常都採用"3"型地址  
  
字符首是"5", "K", "L"的不是地址, 是WIF(Wallet Import Format)的私鑰, 不可洩漏  




