# 抗量子加密

随着AI在数学领域的飞速进展，传统的RSA和ECC加密面临着日益严重的威胁。

为后量子时代准备的后量子密码学（Post-Quantum Cryptography）是一种能在现有计算机上运行并且能抵御量子计算机破解的新一代加密算法。

本节简单介绍PQC领域目前主流的两种算法，它们都是基于格密码的算法。

### ML-KEM

ML-KEM是基于模格的密钥封装机制，通过密钥对实现安全的密钥交换。

与RSA密钥对不同的是，ML-KEM虽然也是公钥-私钥密钥对，但它并不能直接用于加密，而是用于通信双方协商并安全交换一个对称的共享密钥，后续再用这个共享密钥进行AES加密。

回顾一下用RSA密钥对交换一个AES密钥的流程：

1. 小明生成一个随机的AES密钥，然后用小红的公钥通过RSA加密这个密钥，并发给小红；
2. 小红用自己的RSA私钥解密得到AES口令；
3. 双方使用这个共享的AES密钥用AES加密通信。

而ML-KEM不允许直接生成一个随机的AES密钥，只能协商出一个共享密钥：

1. 小明把ML-KEM公钥发给小红；
2. 小红用小明的公钥执行封装算法，生成一个共享密钥和封装后的密文；
3. 小红把封装后的密文发给小明，小明用自己的ML-KEM私钥解封装，获得共享密钥；
4. 双方使用这个共享密钥作为AES密钥加密通信。

ML-KEM的公钥不是用于加密，而是用于封装一个密钥，密钥生成和封装都在算法内部完成，只有解封装需要私钥。所以，ML-KEM作为非对称密钥，它的作用不是加密，而是协商对称密钥。

### ML-DSA

ML-DSA是基于模格的数字签名算法，通过公钥-私钥密钥对，实现数字签名与验证。

ML-DSA只有签名和验证签名的功能，不能用于加密，也不能协商并交换一个共享密钥，所以，通信双方要实现安全通信，双方需要各自持有ML-KEM密钥对和ML-DSA密钥对。

Java从版本24开始支持ML-KEM和ML-DSA算法，我们用一个具体的例子来演示用ML-KEM加密和ML-DSA签名。

首先定义一个`MLKeyPair`，用于封装一个ML-KEM和ML-DSA密钥对：

```java
class MLKeyPair {
    public final String name;

    // 用于密钥协商的密钥对:
    public final PrivateKey kemPrivateKey;
    public final PublicKey kemPublicKey;

    // 用于数字签名的密钥对:
    public final PrivateKey dsaPrivateKey;
    public final PublicKey dsaPublicKey;

    public MLKeyPair(String name) throws Exception {
        this.name = name;
        // 生成 ML-KEM-1024 的密钥对:
        KeyPairGenerator kemKpg = KeyPairGenerator.getInstance("ML-KEM");
        kemKpg.initialize(NamedParameterSpec.ML_KEM_1024);
        KeyPair kemKeyPair = kemKpg.generateKeyPair();
        // 私钥编码: PKCS#8:
        this.kemPrivateKey = kemKeyPair.getPrivate();
        // 公钥编码: X.509 SubjectPublicKeyInfo
        this.kemPublicKey = kemKeyPair.getPublic();
        // 生成 ML-DSA-87 的密钥对:
        KeyPairGenerator dsaKpg = KeyPairGenerator.getInstance("ML-DSA");
        dsaKpg.initialize(NamedParameterSpec.ML_DSA_87);
        KeyPair dsaKeyPair = dsaKpg.generateKeyPair();
        this.dsaPrivateKey = dsaKeyPair.getPrivate();
        this.dsaPublicKey = dsaKeyPair.getPublic();
    }
}
```

上述`MLKeyPair`每次都会生成一个随机的ML-KEM密钥对和一个ML-DSA密钥对，如果要从`byte[]`恢复，可以用以下代码实现：

```java
// 从byte[]恢复密钥对:
PrivateKey kemPrivateKey = KeyFactory.getInstance("ML-KEM").generatePrivate(new PKCS8EncodedKeySpec(encodedPrivateKey));
PublicKey kemPublicKey = KeyFactory.getInstance("ML-KEM").generatePublic(new X509EncodedKeySpec(encodedPublicKey));
```

接下来，我们为Bob和Alice分别初始化密钥对，然后协商并交换一个AES密钥：

```java
// Bob 和 Alice 各自生成密钥对:
MLKeyPair bob = new MLKeyPair("Bob");
MLKeyPair alice = new MLKeyPair("Alice");
bob.printKeys();
alice.printKeys();

// ---------- Bob 和 Alice 协商 AES Key ----------

// 1. Bob 发送公钥给 Alice:
// 2. Alice 用 Bob 的公钥生成封装了一个 AES Key 的密文:
KEM.Encapsulated aliceEncapsulated = KEM.getInstance("ML-KEM").newEncapsulator(bob.kemPublicKey).encapsulate(0, 32, "AES");
// 3. Alice 得到 AES 密钥:
SecretKey aliceAesKey = aliceEncapsulated.key();
System.out.println("Alice's Encapsulated AES Key: " + HexFormat.of().formatHex(aliceAesKey.getEncoded()));

// 4. Alice 发送 Encapsulation 给 Bob:
byte[] cipherEncapsulation = aliceEncapsulated.encapsulation();

// 5. Bob 使用自己的私钥解封，获得相同的 AES 密钥:
SecretKey bobAesKey = KEM.getInstance("ML-KEM").newDecapsulator(bob.kemPrivateKey).decapsulate(cipherEncapsulation, 0, 32, "AES");
System.out.println("Bob's Decapsulated AES Key: " + HexFormat.of().formatHex(bobAesKey.getEncoded()));

// 此处验证双方的 AES 密钥是否相同:
boolean isSameAesKey = Arrays.equals(aliceAesKey.getEncoded(), bobAesKey.getEncoded());
System.out.println("Is Same AES Key: " + isSameAesKey);

// 后续双方使用AES密钥加密...
```

运行代码，观察每次协商的AES密钥是否相同：

```plain
Alice's Encapsulated AES Key: bac28185...41eb3a85
Bob's Decapsulated AES Key: bac28185...41eb3a85
Is Same AES Key: true
```

这里我们注意到，实际上Alice的ML-KEM密钥对并没有使用，整个过程只用到Bob的ML-KEM公钥，以及Bob自己用ML-KEM私钥解封出AES密钥。

接下来我们给`MLKeyPair`增加签名和验签的方法：

```java
class MLKeyPair {
    public final String name;

    // 用于数字签名的密钥对:
    public final PrivateKey dsaPrivateKey;
    public final PublicKey dsaPublicKey;

    // 用ML-DSA私钥进行签名:
    public byte[] sign(byte[] message) throws Exception {
        Signature signature = Signature.getInstance("ML-DSA");
        signature.initSign(this.dsaPrivateKey);
        signature.update(message);
        return signature.sign();
    }

    // 用指定的ML-DSA公钥进行验签:
    public static boolean verify(PublicKey pubKey, byte[] message, byte[] sign) throws Exception {
        Signature signature = Signature.getInstance("ML-DSA");
        signature.initVerify(pubKey);
        signature.update(message);
        return signature.verify(sign);
    }
}
```

注意验证签名时，需要传入对方的公钥。

Bob可以对一个消息进行签名，然后把原始消息、签名以及自己的公钥都发给Alice验证：

```java
// 1. Bob 对消息用私钥签名:
byte[] bobMessage = "Hello, I am Bob!".getBytes(StandardCharsets.UTF_8);
byte[] bobSign = bob.sign(bobMessage);
System.out.println("Bob's Signature: " + HexFormat.of().formatHex(bobSign));
// 2. Bob 把消息和签名发给 Alice:
// 3. Alice 用 Bob 的公钥验证签名:
boolean isOk = MLKeyPair.verify(bob.dsaPublicKey, bobMessage, bobSign);
System.out.println("Verify Signature: " + isOk);
// 用修改的消息验证签名: Bob -> bob:
byte[] bobMessage2 = "Hello, I am bob!".getBytes(StandardCharsets.UTF_8);
boolean isOk2 = MLKeyPair.verify(bob.dsaPublicKey, bobMessage2, bobSign);
System.out.println("Verify Signature2: " + isOk2);
```

观察签名和两次验签的结果：

```plain
Bob's Signature: ebd787809013a168...232a2d33
Verify Signature: true
Verify Signature2: false
```

此处签名同样没有用到Alice的ML-DSA密钥对，因此，Alice只能确认Bob的身份，但Bob不能确认Alice的身份。要确认Alice的身份，Bob还需要验证Alice的签名。

### 练习

使用ML算法进行密钥协商与数字签名。

[下载练习](encrypt-pqc.zip)

### 小结

ML-KEM和ML-DSA目前均是后量子密码学（PQC）的标准算法，建立在结构化模格的难题上；

ML-KEM是基于模格的密钥封装机制，用于实现密钥协商与交换；

ML-DSA是基于模格的数字签名算法，用于实现数字签名和验证。

ML-KEM和ML-DSA算法要求JDK版本≥24，如果JDK版本无法升级，可以考虑使用较新的BouncyCastle，它也提供了ML-KEM和ML-DSA算法实现。
