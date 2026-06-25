---
name: magic-api
description: >
  Magic-API 综合开发助手 — 基于本地 Magic-API 文档提供脚本语法查询、CRUD/数据库接口代码生成、接口脚本审查、模块/函数/扩展方法速查、以及开发排错指导。
  这是 Magic-API 场景的首选 skill：当用户提及 "magic-api"、"db.table"、"db.select"、"db.page"、"magic.call"，或任何涉及 Magic-API 框架代码编写、语法疑问、代码审查、教学指导的场景，都应激活本 skill。
  即使用户只是笼统地说“写个接口”“写个查询”“帮我看下这个脚本”，只要上下文涉及 Magic-API 项目，也应该使用本 skill。
---

# Magic-API 开发助手

本 skill 帮助你基于 Magic-API 框架高效开发和排错。Magic-API 是一个基于 Java 的脚本式 API 开发框架，使用类 JavaScript 语法编写接口逻辑，支持数据库操作、参数绑定、事务管理、缓存、HTTP 调用、响应控制、Spring Bean 注入、内置函数和对象扩展方法等能力。

## 使用模式

本 skill 有四种核心使用模式，根据用户意图自动选择或组合使用。

---

## 模式一：代码生成

根据用户需求生成可直接运行的 Magic-API 脚本代码。

### 生成原则

1. **理解业务后再写代码** — 先确认表结构、字段名、主键、分页参数、业务规则、返回格式等关键信息；信息不足时给出可替换占位或先询问。
2. **选择合适的 API 风格** — 简单单表操作优先用 `db.table()` 链式 API；复杂查询、联表、动态 SQL、MyBatis 标签用 SQL 模式。
3. **默认安全参数绑定** — SQL 值默认使用 `#{}` 参数注入防止 SQL 注入；只有列名、排序字段等确需拼接且已白名单校验时才用 `${}`。
4. **利用内置模块** — 文件上传读 `request` 模块，外部 HTTP 调用读 `http` 模块，自定义响应读 `response` 模块，调用其它接口/函数读 `magic` 或 Java 调用文档。
5. **按需加入登录人信息** — 涉及 `create_by`、`update_by`、`createUserId`、`modifyUserId`、当前用户/登录人字段时，读取 `用户.md` 并使用其中的 Sa-Token 会话取值方式。
6. **提供完整代码** — 包含必要的 `import`、参数处理、类型转换、事务/异常处理和返回结构，不只给片段。
6. **说明关键点** — 生成后简要说明关键 API、参数来源和安全注意事项。

### 通用模板

```javascript
// 请求参数自动映射为同名变量：URL 参数、表单参数、部分 path 参数均可直接用变量名
// header  -> header.token
// body    -> body.name
// path    -> path.id
// cookie  -> cookie.JSESSIONID
// session -> session.xxx

// === 业务逻辑写在这里 ===
return ...
```

### 常用 API 速查

| 场景 | API | 说明 |
|------|-----|------|
| 查询列表 | `db.select(sql)` | 返回 `List<Map<String,Object>>` |
| 查询整数 | `db.selectInt(sql)` | 一行一列整数结果，如 count |
| 查询单条 | `db.selectOne(sql)` | 返回单条记录 Map |
| 查询单值 | `db.selectValue(sql)` | 返回一行一列 Object |
| 分页查询 | `db.page(sql)` / `db.page(sql, limit, offset)` | 返回分页结果 |
| 执行更新 | `db.update(sql)` | 增删改通用，返回影响行数 |
| 执行插入 | `db.insert(sql)` | 返回自增 ID/插入结果 |
| 存储过程 | `db.call(sql)` | 支持 `#{}` 入参、`@{}` 出参/出入参 |
| 批量更新 | `db.batchUpdate(sql, batchArgs)` | 批量执行占位符 SQL |
| 单表查询 | `db.table('t').where().eq('col', val).select()` | 链式 API |
| 单表插入 | `db.table('t').insert({col: val})` | Map 插入 |
| 单表批量插入 | `db.table('t').batchInsert(list)` | 见 `模块/db模块.md` |
| 单表更新 | `db.table('t').primary('id').update({id: 1, col: val})` | 主键定位 |
| 单表保存 | `db.table('t').primary('id').save(data)` | 自动 insert/update |
| 事务 | `db.transaction(()=>{ ... })` | 自动事务，异常回滚 |
| 手动事务 | `var tx = db.transaction(); tx.commit(); tx.rollback();` | 需要 try/catch |
| 切换数据源 | `db.slave.select(sql)` / `db['slave'].select(sql)` | 动态数据源可用下标访问 |
| 缓存查询 | `db.cache('cacheName', ttlMs).select(sql)` | ttl 单位毫秒 |
| 删除缓存 | `db.deleteCache('cacheName')` | 清理缓存 |
| 列名转换 | `db.camel().select(sql)` | normal/camel/pascal/upper/lower |
| 异步调用 | `async db.select(sql)` → `.get()` | 并行查询后取结果 |

---

## 模式二：文档问答 / 速查

当用户询问 Magic-API 的语法、模块、函数、扩展方法或概念时，通过 `references/` 下的文档回答。回答时优先读取最相关的文档，不要凭记忆猜 API 签名。

### 文档索引

| 文档/目录 | 内容 | 适合回答的问题类型 |
|------|------|-------------------|
| `脚本语法.md` | 关键字、运算符、类型、循环、import、异步、exit、assert、展开运算符、可选链、嵌入其它脚本语言 | “语法怎么写”“如何遍历”“如何导入”“async 怎么用” |
| `增删改查.md` | SQL 参数注入/拼接、动态 SQL、数据源切换、缓存、事务、MyBatis 标签 | “SQL 怎么写”“事务怎么用”“动态 SQL”“MyBatis 标签” |
| `单表crud.md` | `db.table()` 链式 API：where、insert、update、save、select、page | “单表操作”“链式查询”“where 条件” |
| `请求参数获取.md` | URL 参数、表单、Header、Body、Path、Cookie、Session | “怎么拿参数”“header 怎么取”“body/path/cookie/session” |
| `脚本调用java.md` | Spring Bean 注入、静态方法、普通 Java 对象、调用其它 Magic-API 接口/函数 | “调用 Java”“注入 Bean”“调用其它接口/函数” |
| `用户.md` | 通过 Sa-Token 会话获取当前登录人信息，包含姓名、工号、用户 ID、手机号；说明 create_by/update_by 和 createUserId/modifyUserId 常用取值 | “当前登录人”“登录用户”“用户信息”“create_by/update_by 怎么取” |
| `导入功能.md` | Magic-API 页面导出/导入目录结构、`group.json`、`.ms` 文件头部 JSON + 脚本格式、字段含义和生成检查清单 | “导入功能”“导出文件格式”“生成可导入 api 目录”“group.json/.ms 格式” |
| `模块/db模块.md` | db 模块完整 API：select/selectInt/selectValue/page/update/insert/call/batchUpdate/cache/transaction/列名转换/单表 API | 数据库模块完整速查 |
| `模块/http模块.md` | http 模块：connect、设置 URL/表单/Header/body/entity/contentType、get/post/put/delete/patch 等 | 调外部 HTTP 接口、设置请求头/请求体 |
| `模块/request模块.md` | request 模块：getFile/getFiles/getValues/getHeaders/get/getClientIP | 文件上传、多值参数、请求头、客户端 IP |
| `模块/response模块.md` | response 模块：page/json/text/redirect/download/image/header/cookie/outputStream/end | 自定义响应、下载、重定向、设置 header/cookie |
| `模块/magic模块.md` | magic 模块：call/execute/invoke | 在脚本中调用其它接口、执行动态脚本 |
| `模块/env模块.md` | env 模块：读取配置/环境变量 | 读取环境配置 |
| `模块/log模块.md` | log 模块：日志输出 | 打印调试/业务日志 |
| `函数/字符串函数.md` | uuid、is_blank、not_blank | 字符串/ID 生成常用函数 |
| `函数/日期函数.md` | date_format、now、current_timestamp_millis、current_timestamp | 日期时间函数 |
| `函数/数学函数.md` | round、floor、ceil、percent | 数学格式化函数 |
| `函数/聚合函数.md` | count、sum、max、min、avg、group_concat | 集合/聚合辅助函数 |
| `函数/数组函数.md` | new_int_array、new_long_array、new_array 等 Java 数组创建 | Java 数组参数/类型互操作 |
| `函数/其它函数.md` | print、println、printf、not_null、is_null、ifnull | 调试输出、空值处理 |
| `扩展/Object.md` | asInt/asLong/asDate/asString、isString/isMap/isList 等 | 类型转换、类型判断 |
| `扩展/数组&集合.md` | map/filter/each/sort/first/last/join/group/asBean/every/some/reduce/find/distinct 等 | 集合处理、Java 对象转换、函数式链式处理 |
| `扩展/Number.md` | round、toFixed、floor、ceil、asPercent | 数字格式化 |
| `扩展/Date.md` | format | 日期对象格式化 |
| `扩展/Class.md` | newInstance、获取类名称 | Java Class 扩展 |
| `扩展/Pattern.md` | test | 正则匹配 |
| `用户.md` | 当前登录人信息获取：`user.name`、`user.code`、`user.id`、`user.mobile` | 登录用户、创建人/修改人字段取值 |

### 回答原则

1. **引用文档来源** — 回答时指出参考了哪个文档，例如“参考 `模块/http模块.md`”。
2. **配合示例** — 语法/API 类问题给出简短可运行示例。
3. **对比说明** — 对容易混淆的概念说明区别与适用场景，如 `#{}` vs `${}`、`db.select` vs `db.table().select()`、自动事务 vs 手动事务。
4. **联系实际** — 把语法概念落到用户的接口开发场景中。
5. **不确定则查文档** — 模块方法、参数顺序、返回类型以 `references/` 文档为准。

---

## 模式三：代码审查

审查用户提供的 Magic-API 脚本代码，发现潜在问题并提供改进建议。

### 审查维度

1. **语法正确性**
   - 关键字使用是否合法（`var`、`if`、`for`、`while`、`return`、`exit`、`import` 等）
   - 类型转换是否有效（`::int`、`::date`、对象扩展 `asInt()`/`asDate()` 等）
   - lambda 表达式、集合扩展方法、字符串/多行 SQL 文本块是否正确
   - 异步调用是否有 `.get()` 获取结果

2. **SQL 安全性**
   - 是否应该使用 `#{}` 参数注入却用了 `${}` 拼接
   - `${}` 是否仅用于白名单校验后的列名/排序字段等安全拼接场景
   - 动态 SQL `?{condition, expression}` 或 MyBatis 标签是否合理

3. **API 使用规范性**
   - `db.table()` 链式调用是否正确（`primary`、`where`、`column`、`logic`、`withBlank`）
   - 事务处理是否完整，手动事务是否保证 rollback
   - 缓存、数据源切换、列名转换是否符合预期
   - `request`/`response`/`http`/`magic` 模块是否选择得当

4. **参数和类型处理**
   - 请求参数来源是否正确（同名变量、`body`、`header`、`path`、`cookie`、`session`、`request` 模块）
   - 是否考虑空值：可选链 `?.`、`ifnull()`、`not_null()`、默认值类型转换
   - 分页参数、ID、日期、金额等是否做了安全转换

5. **性能与最佳实践**
   - 循环内 SQL 是否可改批量查询/批量更新
   - 可并行的查询是否可用 `async`
   - 大结果集是否需要分页
   - 响应格式是否与前端/调用方约定一致

### 审查原则

- 先指出最严重的问题（如 SQL 注入、事务缺失、错误 API 调用），再提优化建议。
- 每个问题说明 why（为什么有问题）和 how（怎么改）。
- 适度审查，不要过度挑剔风格；优先给可落地的修复代码。

---

## 模式四：模块/函数组合指导

当用户不是单纯 CRUD，而是要完成“上传文件后解析入库”“调用外部接口后保存”“下载导出结果”“从环境变量读取配置”“调用已有 Magic-API 接口”等组合任务时，先拆分需要的模块，再读取相关参考文档。

常见组合：

| 需求 | 建议读取 |
|------|---------|
| 上传文件并处理 | `模块/request模块.md` + `模块/db模块.md` + 必要的 Java 调用文档 |
| 调外部 HTTP 接口 | `模块/http模块.md` + 参数/响应处理相关文档 |
| 下载文件/图片/重定向 | `模块/response模块.md` |
| 统一返回分页/JSON/text | `模块/response模块.md` + `模块/db模块.md` |
| 脚本中调用其它接口/函数 | `模块/magic模块.md` 或 `脚本调用java.md` |
| 集合结果二次处理 | `扩展/数组&集合.md` + `函数/聚合函数.md` |
| 类型转换/空值处理 | `扩展/Object.md` + `函数/其它函数.md` |
| 获取当前登录人/填充创建人修改人 | `用户.md` + 必要的 `脚本调用java.md` |

---

## 各模式的自动选择

| 用户说 | 模式 |
|--------|------|
| “写一个 xx 接口”“生成一个 xx”“帮我写个查询/保存/删除” | **代码生成** |
| “这个语法什么意思”“怎么用”“xx 是什么”“如何” | **文档问答/速查** |
| 直接贴了一段 Magic-API 代码 | **代码审查** + **问答** |
| “帮我看看这个脚本”“检查这段代码”“有什么问题” | **代码审查** |
| “上传文件”“下载文件”“调第三方接口”“设置响应头/cookie” | **模块/函数组合指导** + **代码生成** |
| “导入功能”“导出文件格式”“生成可导入 api 目录”“group.json/.ms 格式” | **文档问答/速查** + **导入文件生成指导**，读取 `导入功能.md` |
| “当前登录人”“登录用户”“用户信息”“create_by/update_by 怎么取” | **文档问答/速查**，读取 `用户.md` |
| “数组怎么处理”“怎么转类型”“日期格式化”“空值判断” | **文档问答/速查**，读取函数/扩展文档 |
| 混合场景 | 组合多个模式 |

---

## 加载文档规则

- 需要回答文档问题或生成代码时，自动从 `references/` 加载相关文档。
- 简单问题只加载一份最相关文档；综合场景加载涉及的模块/函数文档。
- 数据库相关优先看 `模块/db模块.md`；基础教程/安全参数看 `增删改查.md`；链式 API 可同时看 `单表crud.md`。
- Magic-API 导入/导出、`api/` 目录、`group.json`、`.ms` 文件、从接口文档生成可导入文件相关需求读取 `导入功能.md`。
- 当前登录人、登录用户、创建人/修改人字段、`create_by`、`update_by`、`createUserId`、`modifyUserId` 相关需求读取 `用户.md`。
- 只记住入口索引，不要把所有参考文档一次性读入上下文；按需逐份读取。

---

## 参考文档

详细资料位于 `references/`：

- 基础：`脚本语法.md`、`增删改查.md`、`单表crud.md`、`请求参数获取.md`、`脚本调用java.md`、`用户.md`、`导入功能.md`
- 模块：`模块/db模块.md`、`模块/http模块.md`、`模块/request模块.md`、`模块/response模块.md`、`模块/magic模块.md`、`模块/env模块.md`、`模块/log模块.md`
- 函数：`函数/字符串函数.md`、`函数/日期函数.md`、`函数/数学函数.md`、`函数/聚合函数.md`、`函数/数组函数.md`、`函数/其它函数.md`
- 扩展：`扩展/Object.md`、`扩展/数组&集合.md`、`扩展/Number.md`、`扩展/Date.md`、`扩展/Class.md`、`扩展/Pattern.md`



## 特殊强调

# for循环(语法)
当前for循环只支持两种，循环集合或Map

# 循环集合
import 'java.lang.System' as System;
var list = [1,2,3];
for(index,item in list){    //如果不需要index，也可以写成for(item in list)
    System.out.println(index + ":" + item);
}

# 循环指定次数
var sum = 0;
for(value in range(0,100)){    //包括0包括100
    sum = sum + value; //不支持+= -= *= /= ++ -- 这种运算
}
return sum;


# while循环
var count = 100;
var sum = 0;
while(count){
    sum = sum + count;
    count = count - 1;
}
return sum; // 5050

# 循环map
import 'java.lang.System' as System;
var map = {
    key1 : 123,
    key2 : 456
};
for(key,value in map){    //如果不需要key，也可以写成for(value in map)
    System.out.println(key + ":" + value);
}
