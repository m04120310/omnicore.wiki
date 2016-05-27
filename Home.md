Welcome to the omnicore with Gcoin feature(governance structure) wiki!

#RPC list

*Gcoin governace feature rpcs*

**License**
- [*gcoin_applylicense] (#)
- [gcoin_vote_for_license](#gcoin_vote_for_license)
- [*gcoin_grantlicense] (#)

**Alliance**
- [*gcoin_applyalliance] (#)
- [gcoin_vote_for_alliance] (#gcoin_vote_for_alliance)
- [gcoin_get_alliance_info_list](#gcoin_get_alliance_info_list)
- [gcoin_get_alliacne_info_by_address](#gcoin_get_alliacne_info_by_address)

***Testing**
- [test_class_c](#test_class_c)
- [test_class_b](#test_class_b)
- [test_multisig_tx](#test_multisig_tx)

# Gcoin governace feature rpcs
## gcoin_vote_for_license
### Description
Tx Type: 500
Broadcast a "vote for license" transaction into blockchain.
Only qualified alliance's vote will be valid.

### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|from_address|sender's address. Must be alliance.|o|string|
|property_id|property id which is voted|o|string|
|vote_type|approve or reject(in lower case)|o|string|

### Example
./omnicore -testnet gcoin_vote_for_license "from_address" 1234 "approve"
### Output
tx hash

## gcoin_vote_for_alliance
### Description
Tx Type: 501
Broadcast a "vote for alliance" transaction into blockchain.
Only qualified alliance's vote will be valid.

### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|from_address|sender's address. Must be alliance.|o|string|
|to_address|address which is voted|o|string|
|vote_type|approve or reject(in lower case)|o|string|

### Example
./omnicore -testnet gcoin_vote_for_alliance "from_address" "to_address" "approve"
### Output
tx hash

## gcoin_get_alliance_info_list
### Description
List all alliance info.

### Parameters
No parameters.

### Example
./omnicore -testnet gcoin_get_alliance_info_list
### Output
[
    {
        "address" : "mkpobptP1mSS6uzDAUE7uh23Wgq4MvXbPN",
        "name" : "Gcoin alliance",
        "data" : "First alliance. Address is exodus address.",
        "url" : "https://github.com/m04120310/omnicore"
    }
]

## gcoin_get_alliacne_info_by_address
### Description
Show alliance info of given address.

### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|address|alliance's address|o|string|

### Example
./omnicore -testnet gcoin_get_alliacne_info_by_address mkpobptP1mSS6uzDAUE7uh23Wgq4MvXbPN
### Output
[
    {
        "address" : "mkpobptP1mSS6uzDAUE7uh23Wgq4MvXbPN",
        "name" : "Gcoin alliance",
        "data" : "First alliance. Address is exodus address.",
        "url" : "https://github.com/m04120310/omnicore"
    }
]

# Testing RPCs
## test_class_c 
### Description
Tx Type: 101
Broadcast a simple class c (OP_RETURN) packet with given data into blockchain network.
### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|from_address|sender's address|o|string|
|to_address|receiver's address|o|string|
|data|Any string you want to put into packet|x|string|
### Example
./omnicore -testnet test_class_c "addr1" "addr2" "some_data"
### Output
tx hash

## test_class_b 
### Description
Tx Type: 102
Broadcast a simple class b (multisig) packet with given data into blockchain network.
### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|from_address|sender's address|o|string|
|to_address|receiver's address|o|string|
|data|Any string you want to put into packet|x|string|
### Example
./omnicore -testnet test_class_b "addr1" "addr2" "some_data"
### Output
tx hash

## test_multisig_tx
### Description
Tx Type: 103
Broadcast a simple multisig packet into blockchain network.
Just for testing if multisig will be mined into blockchain.
Given address list has to contain at least 2 addresses, and can be up to 15 addresses.
Sender will be Exodus address.
### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|address|receiver address|o|string|
### Example
./omnicore -testnet test_multisig_tx "addr1" "addr2" ....
### Output
tx hash