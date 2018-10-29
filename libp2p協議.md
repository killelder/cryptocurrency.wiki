libp2p主要負責數據的傳遞, 路由, 網路, 交換等功能  
  
要了解libp2p之前, 可以先看看這篇[了解NAT, IPv4, p2p](https://github.com/killelder/cryptocurrency/wiki/P2P%E6%8A%80%E8%A1%93%E8%A9%B3%E8%A7%A3-:-NAT%E8%AF%A6%E8%A7%A3%E2%80%94%E2%80%94%E8%AF%A6%E7%BB%86%E5%8E%9F%E7%90%86%E3%80%81P2P%E7%AE%80%E4%BB%8B)  
  
libp2p匯集了各種傳輸和點p2p協議, 使開發人員可以輕鬆購建大型, 強大的p2p網路  
  
libp2p2包含 : 
```
Transport : 傳輸層
Discovery : 網路發現層
Peer Routing : 節點路由
NAT Traversal : NAT穿越層
Content Routing : 內容循址
```
  
libp2p簡單理解就是點對點傳輸協議的底層, 使用libp2p就可以實現去中心化的傳輸需求  
當然要實現這個協議是非常複雜的  
因為上網的方式有4G, 有撥號, 或是固定IP, 還會有各種防火牆
所以怎麼讓不同的網路模式能夠互相順利的傳送數據就是libp2p的主要作用了  
  
libp2p的主要功能有 : 發現節點, 連結節點, 發現數據, 傳輸數據  
除了負責發送數據, 還負責查找數據  
  
-------------------------------------------------------
[libp2p協議介紹](https://www.jinse.com/bitcoin/217760.html)  
[libp2p Spec中文](https://segmentfault.com/a/1190000015410582)  