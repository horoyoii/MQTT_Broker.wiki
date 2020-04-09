## 1. 계기  

 산학협력 프로젝트를 진행하면서 Mqtt Broker인 Eclipse Mosquttio를 사용할 기회가 있었습니다.  
 당시에는 Mosqiutto를 구동시킨 후  
Publisher 로서, Android mqtt client library인 [paho library](https://github.com/eclipse/paho.mqtt.android)를 사용했습니다.  
Subscriber로서, EdgeX Foundry를 사용했습니다.  

 하지만 해당 프로젝트가 끝난 후 저는 MQTT Broker를 직접 개발해보고 싶었습니다. 이유는 간단했습니다.
1) 재밌을 것이다.  
2) MQTT spec 문서를 보면서 socket단부터 직접 개발해본다면 MQTT 프로토콜을 더 확실히 이해할 수 있을 것이다.  
3) 언젠가 향상된 메세지 파이프라인 소프트웨어를 만들 기회가 온다면 이를 위한 초석이 될 것이다.  


 여기서 더 나아가 mosquitto 레포지토리의 이슈에서 다음의 질문을 발견하였습니다.  
why mosquitto not support epoll?  [eclipse/mosquitto issue#449 ](https://github.com/eclipse/mosquitto/issues/449)  
mosquitto는 내부적으로 select I/O 통지모델을 사용했고 이 이유는 Portability라는 것입니다.  

 저는 이를 개선해보고 I/O 통지 모델에 대한 공부를 해보고자 Linux의 epoll을 사용하여 구현해보았습니다.  

## 2. 난항  
 
1) **wild card**를 포함한 Topic Tree에 대한 구현  
 * 처음에는 Trie 자료구조를 활동하여 Publisher와 Subscriber가 사용하게 돨 Topic 을 Tree 형태로 관리하고자 설계하였습니다.  
 * 하지만 topic string에는 **Wild Card**가 포함되어 있었고, wild card까지 포괄할 수 있는 Trie 구조를 설계하는데 어려움을 겪었습니다.  

Single Level wildcard (+)   
Multi level wildcad (#) : Multiple level wildcard는 topic string의 마지막에만 올 수 있다.  
 In either case it MUST be the last character specified in the Topic Filter [MQTT-4.7.1-2].  

[wild card 설명](https://community.mydevices.com/t/mqtt-topic-wildcards/3611/5)  
  



Wild card를 포함하여 들어오는 Subscriber의 topic string은 전부 Topic tree에 저장한다.  
wild card 역시 하나의 trie 노드를 구성하게끔.  

**subscribe 요청에 대하서는 tree를 그대로 매칭되게 구성  
** publishc 요청에 대해서는 Recursive하게 구성하였다**  
**와일드카드를 만나게 되는 경우 거기서부터 재귀적으로 다시 publish recursive function을 호출하게끔 구성하였다.**  


[스오플 질문](https://stackoverflow.com/questions/59700320/what-is-the-best-way-for-designing-a-mqtt-topic-tree-in-perspective-of-unsubsrip)  

2) Pub 과 Pub Ack의 동작 흐름 파악  
QoS1까지 구현해보고자 Publish packet과 Publish Ack packet의 동작을 파악하고자 하였습니다.  
하지만 Ack의 의미가 client와 client간의 End-to-End인지 헷갈렸으나 아래의 질문을 통해 해결.  



[스오플 질문](https://stackoverflow.com/questions/59728216/when-using-mqtt-with-qos-1-there-is-no-need-to-send-puback-packet-from-subscrib)  

## 3. 배운 점

1) 프로토콜의 스펙 명세서(MQTT Version 3.1.1)를 보면서 패킷의 헤더 하나하나 비트 단위로 조작하였고,  
2) 디버깅을 위하여 wireshark를 통해 패킷을 열어 분석하고,  
3) select, epoll 등 어플리케이션에서의 connection 관리 기법을 공부하며, 
4) stackoverflow에 관련 질문을 올려가며 구현하였습니다.  









## 3. Questions  

1. MQTT 란?  
2. epoll과 select란?  
3. TopicTree 구성방법에서 Wild card를 처리하기 위한 전략  
4. IOCP - c10k  
5. 동기 - 비동기  
6. 모든 publish를 받아보기 위한 topic은 topic : "#" 하나.  




[MQTT 란]()  
[Mosquitto 란]()  
