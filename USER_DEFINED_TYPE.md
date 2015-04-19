ユーザ定義型(USER_DEFINED_TYPE)は、ユーザが独自に定義した型やクラスのインスタンスを、
MessagePack#encode と MessagePack#decode で変換できるようにする仕組みです。

この機能を使うためには、以下の手順に従い toJSON, pack, unpack 関数をあなたの定義したクラスに実装してください。

例として Foo クラスに toJSON, pack, unpack を追加してみましょう。

```js
    function Foo(a, b) {
        this._a = a;
        this._b = b;
    }
```

1. Foo#toJSON 関数を実装してください

    ```js
    Foo.prototype.toJSON = function() {
        return { a: this._a, b: this._b };
    };
    ```

2. Foo.pack 関数を実装してください。  
   Foo.pack 関数では source で受け取った Foo クラスのインスタンスを、バイナリデータに変換してください。

    ```js
    Foo.pack = function(source) { // @arg Any (Foo class instance)
                                  // @ret Uint8Array
        // 先ほど実装した toJSON と MessagePack.encode を使います
        return MessagePack.encode(source.toJSON());


        // または自前でバイナリデータ化してもよいでしょう
        var result = new Uint8Array(2);
        result[0] = source._a;
        result[1] = source._b;
        return result;
    };
    ```

3. Foo.unpack 関数を実装してください。  
   Foo.unpack 関数はバイナリデータから、Foo クラスのインスタンスを復元し返してください。

    ```js
    Foo.unpack = function(source) { // @arg Uint8Array
                                    // @ret Any
        // MessagePack.decode を使いバイナリデータからインスタンスの復元に必要なデータを取り出します
        var json = MessagePack.decode(source);
        return new Foo(json.a, json.b);


        // または自前でバイナリデータからインスタンスを復元してもよいでしょう
        var a = source[0];
        var b = source[1];
        return new Foo(a, b);
    };
    ```

4. toJSON, pack, unpack 関数を実装した Foo クラスを global 名前空間に export してください

    ```js
    global.Foo = Foo;
    ```
