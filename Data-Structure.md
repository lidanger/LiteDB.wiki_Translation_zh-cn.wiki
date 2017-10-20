LiteDB 将数据存储为文档，这是一种 JSON-like 的键值对。文档一种无模式的数据结构，每一个文档同时包含数据和结构。

```JS
{
    _id: 1,
    name: { first: "John", last: "Doe" },
    age: 37,
    salary: 3456.0,
    createdDate: { $date: "2014-10-30T00:00:00.00Z" },
    phones: ["8000-0000", "9000-0000"]
}
```

- `_id` contains document primary key - an unique value in collection
- `name` containts an embedded document with `first` and `last` fields
- `age` contains a `Int32` value
- `salary` contains a `Double` value
- `createDate` contains a `DateTime` value
- `phones` contains an array of `String`

LiteDB 将文档存储在集合中。集合是一组相关的文档，这些文档之间共享同一组索引。可以将集合看作关系数据库的一个表。

### BSON

LiteDB 使用 BSON (二进制 JSON) 数据格式存储文档。BSON 是 JSON 的二进制表示式，但它比 JSON 多了一些额外的类型信息。在文档中，字段值可以是任何 BSON 数据类型，包括其他文档、数组、文档数组。BSON 是一种简单、快速地序列化文档为二进制的方法。

LiteDB 只使用了 [BSON 数据类型](http://bsonspec.org/spec.html) 的一个子集。以下是所有受 LiteDB 支持的 BSON 数据类型，以及它们与 .NET 数据类型的对应。

|BSON 类型 |.NET 类型                                                   |
|----------|------------------------------------------------------------|
|MinValue  |-                                                           |
|Null      |任何具有 `null` 值的 .NET 对象                               |
|Int32     |`System.Int32`                                              |
|Int64     |`System.Int64`                                              |
|Double    |`System.Double`                                             |
|Decimal   |`System.Decimal`                                            |
|String    |`System.String`                                             |
|Document  |`System.Collection.Generic.Dictionary<string, BsonValue>`   |
|Array     |`System.Collection.Generic.List<BsonValue>`                 |
|Binary    |`System.Byte[]`                                             |
|ObjectId  |`LiteDB.ObjectId`                                           |
|Guid      |`System.Guid`                                               |
|Boolean   |`System.Boolean`                                            |
|DateTime  |`System.DateTime`                                           |
|MaxValue  |-                                                           |

### DateTime 注意事项
由于 BSON 标准中 `DateTime` 使用 **ms** 精度 **而没有** `DateTimeKind`存储。<br>
所以在存储对象以及检索对象并转换回本地对象前，所有 `DateTime` 值会被转换为 UTC 时间。

### JSON 扩展

要将一个文档序列化为 JSON，LiteDB 使用了 JSON 的扩展版本，这样就不会丢失那些在 JSON 中不存在的 BSON 类型信息。扩展数据类型使用一个嵌入式文档来表示，它们的键以 `$` 开头，并且值是字符串。

|BSON data type|JSON representation                                   |Description                        |
|--------------|------------------------------------------------------|-----------------------------------|
|ObjectId      |`{ "$oid": "507f1f55bcf96cd799438110" }`              |12 bytes in hex format             |
|Date          |`{ "$date": "2015-01-01T00:00:00Z" }`                 |UTC and ISO-8601 format            |
|Guid          |`{ "$guid": "ebe8f677-9f27-4303-8699-5081651beb11" }` |                                   |
|Binary        |`{ "$binary": "VHlwZSgaFc3sdcGFzUpcmUuLi4=" }`        |Byte array in base64 string format |
|Int64         |`{ "$numberLong": "12200000" }`                       |                                   |
|Decimal       |`{ "$numberDecimal": "122.9991" }`                    |                                   |
|MinValue      |`{ "$minValue": "1" }`                                |                                   |
|MaxValue      |`{ "$maxValue": "1" }`                                |                                   |

LiteDB 在它的 `JsonSerializer` 表态类中实例 JSON。序列化和反序列化只接受 `BsonValue` 作为输入/输出。如果想转换自定义对象类型为 BsonValue 值，那你需要使用 `BsonMapper`。

```C#
var customer = new Customer { Id = 1, Name = "John Doe" };

var doc = BsonMapper.Global.ToDocument(customer);

var jsonString = JsonSerialize.Serialize(doc, pretty, includeBinaryData);
```

`JsonSerialize` 同时支持使用 `TextReader` 和 `TextWriter` 从文件或 `Stream` 来读/写。

### ObjectId

`ObjectId` 是一种12字节的 BSON 类型：

- `Timestamp`: 值表示 Unix 时间的秒数 (4 字节)
- `Machine`: 机器标识 (3 字节)  
- `Pid`: 处理器标识 (2 字节)
- `Increment`: 计数器，开始于一个随机值 (3 字节)

在 LiteDB 中，文档存储在集合中，需要一个唯一的 `_id` 字段来扮演主键角色。因为 `ObjectIds` 既小，又在很大的程度上能保证唯一，生成起来又很快，所以，如果`_id`未指定的话， LiteDB 使用 `ObjectIds` 作为 `_id` 字段的默认值。

与 Guid 类型不同，ObjectId 是有序的，因此更适用于索引。ObjectId 使用十六进制数的字符串表示形式。

```C#

var id = ObjectId.NewObjectId();

// 你可以从 ObjectId 获取创建时间
var date = id.CreationTime;

// ObjectId 用16进制值表示
Debug.WriteLine(id);
"507h096e210a18719ea877a2"

// 基于16进制表示法创建一个实例
var nid = new ObjectId("507h096e210a18719ea877a2");
```