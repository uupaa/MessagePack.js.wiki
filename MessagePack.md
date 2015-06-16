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

- source には、null, undefined, Boolean, Number, String, Array, Object, Uint8Array 型の値を指定可能です。
- オブジェクトや配列のネストが512を超えると、循環参照エラーが発生します。
- options に指定可能な値は以下の通りです。

    | keyword                       |                    |
    |-------------------------------|--------------------|
    | options.askey:Boolean = false | 条件付きでObjectの変換処理を高速化します |
    | options.ascii:Boolean = false | 条件付きでStringの変換処理を高速化します |
    | options.buffer:Uint8Array = null | 内部で使用するバッファを指定します |
    | options.pack:Function = null | USER_DEFINED_TYPE で使用する関数を指定します |

- askey は Object型の `{ key: value }` の key 部分の変換処理に作用する最適化オプションです。
    - 全ての key の長さが 32byte 未満で、全ての文字が ASCII で出来ている場合に askey = true を指定できます
    - true を指定すると Object の変換処理が速くなります
    - key が 32byte 以上あったり、非ASCII文字でできている場合は true を指定してはいけません。復元できないデータが生成されてしまいます。

- ascii は String型に作用する最適化オプションです。
    - 全ての String が 32byte 未満で、ASCII で出来ている場合に ascii = true を指定できます
    - true を指定すると String の変換処理が速くなります
    - 1つの String の長さが 32byte 以上あったり、非ASCII文字でできている場合は true を指定してはいけません。復元できないデータが生成されてしまいます。

- buffer には MessagePack.encode 関数の内部で利用するバッファサイズを指定します。
    - デフォルトでは new Uint8Array(1024 * 4) を使用します。
    - 処理の途中にバッファサイズが不足した場合は自動的に拡張が行われます。
    - 扱うデータが大きい事が分かっている場合は、予め大きなバッファを指定してください。

- pack は MessagePack の仕様ではエラーになってしまう型をサポートするための仕組みです。
    - [USER_DEFINED_TYPE](./USER_DEFINED_TYPE)を参照してください。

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
- options に指定可能な値は以下の通りです。

    | keyword                       |                    |
    |-------------------------------|--------------------|
    | options.unpack:Function = null | USER_DEFINED_TYPE で使用する関数を指定します |
    | options.askey:Boolean = false | 条件付きでObjectの復元処理を高速化します |
    | options.ascii:Boolean = false | 条件付きでStringの復元処理を高速化します |
    | options.buffer:Uint8Array = null | 内部で使用するバッファを指定します |

- askey は `{ key: value }` の key に作用する最適化オプションです。
    - エンコード時に askey = true を指定した場合は、デコード時も askey = true を指定してください。

- ascii は String型に作用する最適化オプションです。
    - エンコード時に ascii = true を指定した場合は、デコード時も ascii = true を指定してください。

- copy は、TYPE_BIN で Uint8Array の実体のコピーを作成する(新たにmalloc)場合に true にします。
    - false を指定すると、コピーを作成せず、new Uint8Array(source.subaraay(...)) により作成されたビューを返します。

- unpack は MessagePack の仕様ではエラーになる型をサポートするための仕組みです。
    - [USER_DEFINED_TYPE](./USER_DEFINED_TYPE)を参照してください。
