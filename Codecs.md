Codecs
========

Lettuce supports pluggable codecs responsible for encoding and decoding keys
and values. The default codec supports UTF-8 encoded String keys and values.

Each connection may have its own codec passed to the extended
RedisClient.connect methods:

```java
RedisConnection<K, V> connect(RedisCodec<K, V> codec)
RedisAsyncConnection<K, V> connectAsync(RedisCodec<K, V> codec)
RedisPubSubConnection<K, V> connectPubSub(RedisCodec<K, V> codec)
```

For pub/sub connections channel names and patterns are treated as keys,
messages are treated as values.

## Multi-Threading
Keep in mind, that codecs are shared resources used by multiple threads. Your
codec has to be thread-safe (by shared-nothing or synchronization).


### Examples


*** Binary codec ***

```java
public class BitStringCodec extends Utf8StringCodec {
    @Override
    public String decodeValue(ByteBuffer bytes) {
        StringBuilder bits = new StringBuilder(bytes.remaining() * 8);
        while (bytes.remaining() > 0) {
            byte b = bytes.get();
            for (int i = 0; i < 8; i++) {
                bits.append(Integer.valueOf(b >>> i & 1));
            }
        }
        return bits.toString();
    }
}

RedisConnection<String, String> redis = client.connect(new BitStringCodec());

redis.setbit(key, 0, 1);
redis.setbit(key, 1, 1);
redis.setbit(key, 2, 0);
redis.setbit(key, 3, 0);
redis.setbit(key, 4, 0);
redis.setbit(key, 5, 1);

redis.get(key) == "00100011"
```

*** Java serialized object ***

```java
public class SerializedObjectCodec extends RedisCodec<String, Object> {
    private Charset charset = Charset.forName("UTF-8");

    @Override
    public String decodeKey(ByteBuffer bytes) {
        return charset.decode(bytes).toString();
    }

    @Override
    public Object decodeValue(ByteBuffer bytes) {
        try {
            byte[] array = new byte[bytes.remaining()];
            bytes.get(array);
            ObjectInputStream is = new ObjectInputStream(new ByteArrayInputStream(array));
            return is.readObject();
        } catch (Exception e) {
            return null;
        }
    }

    @Override
    public byte[] encodeKey(String key) {
        return charset.encode(key).array();
    }

    @Override
    public byte[] encodeValue(Object value) {
        try {
            ByteArrayOutputStream bytes = new ByteArrayOutputStream();
            ObjectOutputStream os = new ObjectOutputStream(bytes);
            os.writeObject(value);
            return bytes.toByteArray();
        } catch (IOException e) {
            return null;
        }
    }
}
```
