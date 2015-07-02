MessagePack.js is [MessagePack][] implementation.

## SupportTypes

|                                   | [MessagePack.js][]        | [msgpack.js][]    |
|-----------------------------------|---------------------------|-------------------|
| undefined (as nil)                | ✅                         | ✅                 |
| null (as nil)                     | ✅                         | ✅                 |
| Boolean                           | ✅                         | ✅                 |
| Number                            | ✅                         | ✅                 |
| &nbsp;&nbsp;  FIX_INT             | ✅                         | ✅                 |
| &nbsp;&nbsp;  INT8                | ✅                         | ✅                 |
| &nbsp;&nbsp;  INT16               | ✅                         | ✅                 |
| &nbsp;&nbsp;  INT32               | ✅                         | ✅                 |
| &nbsp;&nbsp;  INT64               | ✅                         | ✅                 |
| &nbsp;&nbsp;  FIX_UINT            | ✅                         | ✅                 |
| &nbsp;&nbsp;  UINT8               | ✅                         | ✅                 |
| &nbsp;&nbsp;  UINT16              | ✅                         | ✅                 |
| &nbsp;&nbsp;  UINT32              | ✅                         | ✅                 |
| &nbsp;&nbsp;  UINT64              | ✅                         | ✅                 |
| &nbsp;&nbsp;  Infinity            | ✅                         | ✅                 |
| String                            | ✅                         | ✅                 |
| &nbsp;&nbsp;  FIX_STR             | ✅                         | ✅                 |
| &nbsp;&nbsp;  STR8                | ✅                         |                   |
| &nbsp;&nbsp;  STR16               | ✅                         | ✅                 |
| &nbsp;&nbsp;  STR32               | ✅                         | ✅                 |
| Array                             | ✅                         | ✅                 |
| &nbsp;&nbsp;  FIX_ARRAY           | ✅                         | ✅                 |
| &nbsp;&nbsp;  ARRAY32             | ✅                         | ✅                 |
| &nbsp;&nbsp;  ARRAY64             | ✅                         | ✅                 |
| Object                            | ✅                         | ✅                 |
| &nbsp;&nbsp;    FIX_MAP           | ✅                         | ✅                 |
| &nbsp;&nbsp;    MAP32             | ✅                         | ✅                 |
| &nbsp;&nbsp;    MAP64             | ✅                         | ✅                 |
| Uint8Array                        | ✅                         |                   |
| &nbsp;&nbsp;    BIN8              | ✅                         |                   |
| &nbsp;&nbsp;    BIN16             | ✅                         |                   |
| &nbsp;&nbsp;    BIN32             | ✅                         |                   |
| Uint16Array                       | ✅  (USER_EXT_TYPE)        |                   |
| Uint32Array                       | ✅  (USER_EXT_TYPE)        |                   |
| Int8Array                         | ✅  (USER_EXT_TYPE)        |                   |
| Int16Array                        | ✅  (USER_EXT_TYPE)        |                   |
| Int32Array                        | ✅  (USER_EXT_TYPE)        |                   |
| Float32Array                      | ✅  (USER_EXT_TYPE)        |                   |
| Float64Array                      | ✅  (USER_EXT_TYPE)        |                   |
| ArrayBuffer                       | ✅  (USER_EXT_TYPE)        |                   |
| Date                              | ✅  (USER_EXT_TYPE)        |                   |
| Other type                        | ✅                         |                   |
| &nbsp;&nbsp;    FIX_EXT           | ✅  (USER_EXT_TYPE)        |                   |
| &nbsp;&nbsp;    EXT8              | ✅  (USER_EXT_TYPE)        |                   |
| &nbsp;&nbsp;    EXT16             | ✅  (USER_EXT_TYPE)        |                   |
| &nbsp;&nbsp;    EXT32             | ✅  (USER_EXT_TYPE)        |                   |


## SupportFunctions

|                                   | [MessagePack.js][] | [msgpack.js][]    |
|-----------------------------------|--------------------| ------------------|
| [MessagePack Spec][]              | 2013-04-21         | 2010              |
| UNICODE Surrogate Pairs           | ✅                  |                   |
| Closure Compiler<br />[ADVANCED_OPTIMIZATIONS][]        | ✅                  |                   |
| [Encode and Decode speed](./Benchmark)    | 😃                 | 😧                |
| [USER_DEFINED_TYPE](./USER_DEFINED_TYPE)  | ✅                |                  |

## SupportEnvironments

|                                   | [MessagePack.js][] | [msgpack.js][]    |
|-----------------------------------|--------------------| ------------------|
| Browser                           | ✅                  | ✅                 |
| WebWorkers                        | ✅                  |                   |
| Node.js / io.js                   | ✅                  |                   |
| NW.js                             | ✅                  |                   |
| Travis-CI                         | ✅                  |                   |


[MessagePack]: http://msgpack.org/
[MessagePack.js]: ./Home
[MessagePack spec]: https://github.com/msgpack/msgpack/blob/master/spec.md
[msgpack.js]: https://github.com/uupaa/msgpack.js
[ADVANCED_OPTIMIZATIONS]: https://developers.google.com/closure/compiler/docs/compilation_levels



