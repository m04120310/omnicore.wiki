1. 目前預設的reward token的 property id=1。
2. 可以設定初炲alliance。
在sp.cpp的init()加入想要預設就存在的alliance的資料，並將其放到defaultAliance中。記得status要是ALLIANCE_INFO_STATUS_APPROVED。
3. 在跑全新的layer時，根據使用者所需可以設定最一開始有多少個reward token。reward token的數量可能是根據最一開始時的募資金額來決定。目前不支援事後再發行reward token。修改omnicore.cpp中initRewardToken()要給的地址及數量即可。
修改./omnicore/omnicore.h 的 GCOIN_REWARD_TOKEN_INIT_AMOUNT 的變數來決定reward token的數量。
4. 剩下同以下：https://github.com/m04120310/omnicore/wiki/%E8%A8%AD%E5%AE%9A%E5%BE%9E%E7%89%B9%E5%AE%9Ablock%E5%BE%8C%E6%89%8D%E9%96%8B%E5%A7%8Bscan