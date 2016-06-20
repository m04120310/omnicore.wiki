1. 去omnicore.h中， 改GCOIN_FEATURE_START_BLOCK_HEIGHT xxxx

2. 刪光db(MP_spinfo， VoteRecordDB， AllianceInfoDB)。如果是跑DO的版本，還需刪掉BTCTxRecordDB. 

3. 重新make後執行即可~
