## API

MessagePack オブジェクトは WebModule 名前空間に配置されています。  
利用時は `window.WebModule.MessagePack.xxx` と記述してください。




```js
var MessagePack = {
    "encode": MessagePack_encode, // MessagePack.encode(source:Any, options:Object = {}):Uint8Array
    "decode": MessagePack_decode, // MessagePack.decode(source:Uint8Array, options:Object = {}):Any
    "pack":   MessagePack_pack,   // MessagePack.pack(source:Any):Object - { data:Uint8Array, type:INT8 }
    "unpack": MessagePack_unpack, // MessagePack.unpack(data:Uint8Array, type:INT8):Any
};
```


### MessagePack.encode

MessagePack.encode(...) は、source を受け取り MessagePack でエンコードした新しい Unit8Array を返します。

```js
function MessagePack_encode(source,    // @arg Any
                            options) { // @arg Object = {} - { pack, askey, ascii, buffer }
                                       // @options.pack Function = MessagePack.pack - TYPE_EXT encode function.
                                       // @options.askey Boolean = false - Map key encode to FIX_STR ASCII.
                                       // @options.ascii Boolean = false - String encode to FIX_STR ASCII.
                                       // @options.buffer Uint8Array = null - encode buffer.
                                       // @ret Uint8Array - return new view of buffer.
}
```

- source には、null, undefined, Boolean, Number, String, Array, Object, Uint8Array 型の値を指定可能です
- オブジェクトや配列のネストが512を超えると、循環参照エラーが発生します
- options に指定可能な値は以下の通りです。詳細は [EncodeOptions](./EncodeOptions#encodeoptions) を参照してください

    | keyword                       |                    |
    |-------------------------------|--------------------|
    | options.askey:Boolean = false | 条件付きでObjectの変換処理を高速化します |
    | options.ascii:Boolean = false | 条件付きでStringの変換処理を高速化します |
    | options.buffer:Uint8Array = null | 内部で使用するバッファを指定します |
    | options.pack:Function = null | USER_DEFINED_TYPE で使用する関数を指定します |


```js
var packed = MessagePack.encode("Hello world"); // Uint8Array [171, 72, 101, 108, 108, 111, 32, 119, 111, 114, 108, 100]

console.log( MessagePack.decode(packed) ); // "Hello world"
```


### MessagePack.decode

MessagePack.decode(...) は MessagePack バイナリをデコードし元のオブジェクトを復元します。

```js
function MessagePack_decode(source,    // @arg Uint8Array - source
                            options) { // @arg Object = {} - { unpack, askey, ascii, copy }
                                       // @options.unpack Function = MessagePack.unpack - TYPE_EXT decode function.
                                       // @options.askey Boolean = false - Map key decode to FIX_STR ASCII.
                                       // @options.ascii Boolean = false - String decode to FIX_STR ASCII.
                                       // @options.copy Boolean = false - copy memory.
                                       // @ret Any
}
```

- source には MessagePack.encode の戻り値を指定します。
- options に指定可能な値は以下の通りです。詳細は [EncodeOptions](./EncodeOptions#decodeoptions) を参照してください

    | keyword                       |                    |
    |-------------------------------|--------------------|
    | options.unpack:Function = null | USER_DEFINED_TYPE で使用する関数を指定します |
    | options.askey:Boolean = false | 条件付きでObjectの復元処理を高速化します |
    | options.ascii:Boolean = false | 条件付きでStringの復元処理を高速化します |
    | options.buffer:Uint8Array = null | 内部で使用するバッファを指定します |


