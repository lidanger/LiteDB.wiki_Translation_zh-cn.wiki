`BsonDocument` 类是 LiteDB 的文档实现。在 LiteDB 内部，`BsonDocument` 将键-值对存储一个 `Dictionary<string, BsonValue>` 中。

```C#
var customer = new BsonDocument();
customer["_id"] = ObjectId.NewObjectId();
customer["Name"] = "John Doe";
customer["CreateDate"] = DateTime.Now;
customer["Phones"] = new BsonArray { "8000-0000", "9000-000" };
customer["IsActive"] = true;
customer["IsAdmin"] = new BsonValue(true);
customer.Set("Address.Street", "Av. Protasio Alves, 1331");
```

关于文档字段 **keys**:

- 键只能包含字母、数字或 `_`、`-`
- 键大小写敏感
- 不允许重复键
- LiteDB 保持原始的键序，包括映射的类。只有一个例外，`_id` 字段总是第一个字段。 

关于文档字段 **values**:

- 值可以是任何 BSON 值类型：Null, Int32, Int64, Double, String, 嵌入式文档, 数组, Binary, ObjectId, Guid, Boolean, DateTime, MinValue, MaxValue
- 如果字段建立了索引，字段值必须在 BSON 序列化后小于512字节。
- 非索引值自身没有大小限制，但是整个文档限制为 BSON 序列化后小于1Mb。这个大小包含所有被 BSON 使用的额外字节。
- `_id` 字段不能是：`Null`, `MinValue` or `MaxValue`
- `_id` 是唯一索引字段，因此值必须小于512字节

关于 .NET 类

- `BsonValue` 
    - 此类可以保持任何 BSON 数据类型，包括 null、数组和文档。
    - 对所有支持的 .NET 数据类型有隐式构造
    - 值从不变化
    - `RawValue` 属性返回内部 .NET 对象实例
- `BsonArray` 
    - 支持 `IEnumerable<BsonValue>`
    - 每个数组项可以是不同的 BSON 类型对象
- `BsonDocument`
    - 缺失的字段总是返回 `BsonValue.Null` 值
    - `Set` 和 `Get` 方法可以使用点分表示法（xx.yy）来获取/创建内部文档

```C#
// 测试 BSON 值的数据类型
if(customer["Name"].IsString) { ... }

// 辅助获取 .NET 类型
string str = customer["Name"].AsString;
```

要使用其他 .NET 类型，你需要自定义一个 `BsonMapper` 类。