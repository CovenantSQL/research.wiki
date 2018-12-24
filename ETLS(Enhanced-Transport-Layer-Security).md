## Author
- [auxten](pengcheng.wang@thunderdb.io), CovenantSQL
- May, 2018"

ETLS(Enhanced Transport Layer Security) is the Transport Layer Security of CovenantSQL.

* [API Docs](https://godoc.org/github.com/thunderdb/ThunderDB/crypto/etls)
* [Codes](https://github.com/thunderdb/ThunderDB/tree/develop/crypto/etls)

## RPC Signature Features
- Use Elliptic Curve Secp256k1 for Asymmetric Encryption
- ECDH for Key Exchange
- PKCS#7 for padding
- AES-256-CBC for Symmetric Encryption

## Some Knowledge
```golang
// Elliptic Curve Public Key can be computed form Private Key
ECPubKey := ECPrivKey.Pub()
GenECDHSharedSecret(BPub, APriv) == GenECDHSharedSecret(APub, BPriv)
```

## EncryptAndSign Main Procedure
Pseudo Code below:
```golang
newPrivateKey, newPubKey := genSecp256k1Keypair()
encKey, HMACKey := SHA512(ECDH(newPrivateKey, inputPublicKey))
PaddedIn := PKCSPadding(in)
OutBytes := IV + newPubKey + AES-256-CBC(encKey, PaddedIn) + HMAC-SHA-256(HMACKey)
```

## Key Management RPC Sequence
Key Management RPC Sequence Explaination in a Chart:
![Key Management RPC Sequence][1]

----------
CovenantSQL Authors [![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)


  [1]: http://static.zybuluo.com/auxten/kj88wf6xpj99jsbsy9ibky7p/image_1cfihnmuo19aosv32o61hn31k80g.png