Welcome to the omnicore with Gcoin feature(governance structure) wiki!

#Gcoin governace structure RPC list

**License**
- [gcoin_apply_license] (#gcoin_apply_license)
- [gcoin_vote_for_license](#gcoin_vote_for_license)
- [gcoin_mint_license] (#gcoin_mint_license)
- [gcoin_listproperties] (#gcoin_listproperties)
- [gcoin_apply_license_and_fund] (#gcoin_apply_license_and_fund)
- [gcoin_vote_for_license_and_fund](#gcoin_vote_for_license_and_fund)

**Alliance**
- [gcoin_apply_alliance] (#gcoin_apply_alliance)
- [gcoin_vote_for_alliance] (#gcoin_vote_for_alliance)
- [gcoin_get_alliance_info_list](#gcoin_get_alliance_info_list)
- [gcoin_get_alliacne_info_by_address](#gcoin_get_alliacne_info_by_address)

**Testing**
- [test_class_c](#test_class_c)
- [test_class_b](#test_class_b)
- [test_multisig_tx](#test_multisig_tx)

## gcoin_apply_license
#### Description
Tx Type: 54

Creating a managed smart property does not automatically grant any tokens to the address that broadcasts the transaction. Instead two additional transaction types exist to actively manage the size of the token pool: Grant Tokens and Revoke Tokens.

A property can only be granted by the address issued corresponding license.

A property can be replaced and appended multiple times, even abandoning and un-abandoning it more than once. Appended properties must not be treated as the same asset in the UI or protocol parsers (the appended properties have independent values). When displaying a property, the UI should provide links to any related properties.(Related properties are the property which was replaced or appended by this property (if there is one) as well as any properties from the same issuer which replace or append this property.)
#### Parameters
|Name|Example|Required|Type|
|----|-----------|:------:|----|
|from_address|"mjZe4haCrjUcDHdGuX5kBn6sNhv65QTTRc" (can be any address)|o|string|
|Ecosystem|1 (Mastercoin ecosystem), 2(Test Mastercoin ecosystem)|o|int|
|Property Type|1 (new Indivisible tokens)|o|int|
|Previous Property ID|0 (for a new smart property), otherwise (When "Property Type" indicates a property is being replaced or appended, "Previous Property ID" must be a currency ID created by the address)|o|int|
|Property Category|"Organization"|o|string|
|Property Subcategory|"Token"|o|string|
|Property Name|"GcoinToken"|o|string|
|Property URL|"gcoin.com.tw"|o|string|
|Property Data|"What ever you want for describing the property"|o|string|
#### Example
./omnicore-cli -testnet "omni_sendissuancemanaged" "mjZe4haCrjUcDHdGuX5kBn6sNhv65QTTRc" 2 1 0 "Organization" "Token" GcoinToken "gcoin.com.tw" "What ever you want for describing the property"
#### Output
tx hash
(e.g. 2af724483503d4bdd3f73bedc0d7e93bed3319d6c028e8cf4bb53548b30ac9c9)

## gcoin_vote_for_license
#### Description
Tx Type: 500

Broadcast a "vote for license" transaction into blockchain.

Only Alliance's vote will be valid.

#### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|from_address|sender's address. Must be alliance.|o|string|
|property_id|aimed property id to vote|o|string|
|vote_type|approve or reject(in lower case)|o|string|

#### Example
./omnicore-cli -testnet gcoin_vote_for_license "from_address" 2147483651 "approve"
#### Output
tx hash

## gcoin_mint_license
#### Description
Tx Type: 55

Issue or mint new units of managed tokens.

A property can only be minted by the address issued corresponding license.

#### Parameters
|Name|Example|Required|Type|
|----|-----------|:------:|----|
|from_address|"mjZe4haCrjUcDHdGuX5kBn6sNhv65QTTRc"(sender's address)|o|string|
|to_address|"mm7JJBx74hBCR93hYiW7rY5oxEVTsXs4Yp"(receiver's address)|o|string|
|Property ID|2147483658|o|number|
|amount|"1,000"|o|number|
|memo|"What ever you want for describing the property"|o|string|

#### Example
./omnicore-cli -testnet gcoin_mint_license "mjZe4haCrjUcDHdGuX5kBn6sNhv65QTTRc" "mm7JJBx74hBCR93hYiW7rY5oxEVTsXs4Yp" 2147484791 "1000" "What ever you want for describing the property"
#### Output
tx hash

## gcoin_listproperties
#### Description
#### Example
./omnicore-cli -testnet omni_listproperties
#### Output
[
    ...
    {
        "propertyid" : 2147483657,
        "name" : "NTU_managed_20160520_4",
        "category" : "",
        "subcategory" : "",
        "data" : "",
        "url" : "",
        "divisible" : false,
        "approve threshold" : 1,
        "approve count" : 0
    },
    {
        "propertyid" : 2147483658,
        "name" : "NTU_managed_20160527",
        "category" : "",
        "subcategory" : "",
        "data" : "",
        "url" : "",
        "divisible" : false,
        "approve threshold" : 1,
        "approve count" : 1
    }
]

## gcoin_apply_license_and_fund
#### Description
Tx Type: 401

Creating a managed smart property does not automatically grant any tokens to the address that broadcasts the transaction. Instead two additional transaction types exist to actively manage the size of the token pool: Grant Tokens and Revoke Tokens.

A property can only be granted by the address issued corresponding license.

A property can be replaced and appended multiple times, even abandoning and un-abandoning it more than once. Appended properties must not be treated as the same asset in the UI or protocol parsers (the appended properties have independent values). When displaying a property, the UI should provide links to any related properties.(Related properties are the property which was replaced or appended by this property (if there is one) as well as any properties from the same issuer which replace or append this property.)

#### Parameters
|Name|Example|Required|Type|
|----|-----------|:------:|----|
|from_address|"mjZe4haCrjUcDHdGuX5kBn6sNhv65QTTRc" (can be any address)|o|string|
|Ecosystem|1 (Mastercoin ecosystem), 2(Test Mastercoin ecosystem)|o|int|
|Property Type|1 (new Indivisible tokens)|o|int|
|Previous Property ID|0 (for a new smart property), otherwise (When "Property Type" indicates a property is being replaced or appended, "Previous Property ID" must be a currency ID created by the address)|o|int|
|Property Category|"Organization"|o|string|
|Property Subcategory|"Token"|o|string|
|Property Name|"GcoinToken"|o|string|
|Property URL|"gcoin.com.tw"|o|string|
|Property Data|"What ever you want for describing the property"|o|string|
|FUND APPLICATION|100 (any number > 0)|o|int|

#### Example
./omnicore-cli -testnet "gcoin_apply_license_and_fund" "mjZe4haCrjUcDHdGuX5kBn6sNhv65QTTRc" 2 1 0 "Organization" "Token" GcoinToken "gcoin.com.tw" "What ever you want for describing the property" 100
#### Output
tx hash
(e.g. 2af724483503d4bdd3f73bedc0d7e93bed3319d6c028e8cf4bb53548b30ac9c9)

## gcoin_vote_for_license_and_fund
#### Description
Tx Type: 502

Broadcast a "vote for license and fund" transaction into blockchain.

Only Alliance's vote will be valid.

#### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|from_address|sender's address. Must be alliance.|o|string|
|property_id|aimed property id to vote|o|string|
|vote_type|approve or reject(in lower case)|o|string|

#### Example
./omnicore-cli -testnet "gcoin_vote_for_license_and_fund" "from_address" 2147483651 "approve"
#### Output
tx hash

## gcoin_apply_alliance
#### Description
Tx Type: 400
#### Example
./omnicore-cli -testnet gcoin_apply_alliance “mjZe4haCrjUcDHdGuX5kBn6sNhv65QTTRc” “Alliance_name” “http://url.com” “Alliance description"
#### Output
tx hash

## gcoin_vote_for_alliance
#### Description
Tx Type: 501

Broadcast a "vote for alliance" transaction into blockchain.

Only qualified alliance's vote will be valid.

#### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|from_address|sender's address. Must be alliance.|o|string|
|to_address|address which is voted|o|string|
|vote_type|approve or reject(in lower case)|o|string|

#### Example
./omnicore-cli -testnet gcoin_vote_for_alliance "from_address" "to_address" "approve"
#### Output
tx hash

## gcoin_get_alliance_info_list
#### Description

List all alliance info.

#### Parameters
No parameters.

#### Example
./omnicore-cli -testnet gcoin_get_alliance_info_list
#### Output
[
    {
        "address" : "mkpobptP1mSS6uzDAUE7uh23Wgq4MvXbPN",
        "name" : "Gcoin alliance",
        "data" : "First alliance. Address is exodus address.",
        "url" : "https://github.com/m04120310/omnicore"
    }
]

## gcoin_get_alliacne_info_by_address
#### Description

Show alliance info of given address.

#### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|address|alliance's address|o|string|

#### Example
./omnicore-cli -testnet gcoin_get_alliacne_info_by_address mkpobptP1mSS6uzDAUE7uh23Wgq4MvXbPN
#### Output
[
    {
        "address" : "mkpobptP1mSS6uzDAUE7uh23Wgq4MvXbPN",
        "name" : "Gcoin alliance",
        "data" : "First alliance. Address is exodus address.",
        "url" : "https://github.com/m04120310/omnicore"
    }
]

## test_class_c 
#### Description
Tx Type: 101

Broadcast a simple class c (OP_RETURN) packet with given data into blockchain network.

#### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|from_address|sender's address|o|string|
|to_address|receiver's address|o|string|
|data|Any string you want to put into packet|x|string|
#### Example
./omnicore-cli -testnet test_class_c "addr1" "addr2" "some_data"
#### Output
tx hash

## test_class_b 
#### Description
Tx Type: 102
Broadcast a simple class b (multisig) packet with given data into blockchain network.
#### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|from_address|sender's address|o|string|
|to_address|receiver's address|o|string|
|data|Any string you want to put into packet|x|string|
#### Example
./omnicore-cli -testnet test_class_b "addr1" "addr2" "some_data"
#### Output
tx hash

## test_multisig_tx
#### Description
Tx Type: 103
Broadcast a simple multisig packet into blockchain network.
Just for testing if multisig will be mined into blockchain.
Given address list has to contain at least 2 addresses, and can be up to 15 addresses.
Sender will be Exodus address.
#### Parameters
|Name|Description|Required|Type|
|----|-----------|:------:|----|
|address|receiver address|o|string|
#### Example
./omnicore-cli -testnet test_multisig_tx "addr1" "addr2" ....
#### Output
tx hash