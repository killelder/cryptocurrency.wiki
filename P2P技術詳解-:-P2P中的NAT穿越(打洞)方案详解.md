# P2P(Peer to Peer)內容概述  
P2P即點對點通信, 與傳統的Server Client模式有著明顯的區別  
NAT阻礙了主機進行P2P通信
所以要在NAT網路環境中進行P2P通信, P2P必須加入一些穿越NAT的功能  
  
# 反向鏈結技術 : 一種特殊的P2P(通信雙方只有一方位於NAT設備之後)  
這種情況是所有P2P中最簡單的  
Client A在NAT之後, 通過TCP端口1234連接到Server的TCP端口1235上  
NAT設備為這個連接重新分配了TCP端口62000  
Client B通過TCP端口1234連接到服務器端口1235上  
因為Client B自己有外網IP地址, 所以Client A可以發起與Client B的通信, 
然而Client B如果通過TCP連接到Client A進行P2P通信, 則會失敗  
> A -> B ok  
> B -> A XX  
  
所以B如果要跟A通信, 必須要請求Server, 請Server給A一個連接請求, 反過來請A連接到B  
> B -> Server -> A -> B  
  

