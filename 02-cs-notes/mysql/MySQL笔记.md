# MySQL 学习笔记总整理

> 来源：原 `SQL语句.md` 原始草稿（内容已全部并入本文件）。
> 整理方式：按「连接与规范 → 库 → 表 → 数据 → 查询 → 约束 → 多表 → 事务 → 权限 → 备份 → 日志」重排，同一知识点合并到一处；修正明显的笔误与语法错误；补充第 16 章「日志」与第 17 章「常用命令速查」。
> 版本说明：以 MySQL 8.0 为主，涉及 5.7 差异的地方单独标注。

---

## 第一部分 基础

### 1. 连接与 SQL 分类

#### 1.1 启动与停止服务（Windows）

```sql
net start 服务名
net stop  服务名
```

服务名通常是 `MySQL80`、`MySQL`，也可以在「服务」管理器里查看。

#### 1.2 登录与连接

```bash
mysql -u<username> -p<password> -h<hostname> -P<port>
```

| 参数 | 含义 |
| --- | --- |
| `-u` | 用户名 |
| `-p` | 密码，**必须紧贴**，中间不能有空格；只写 `-p` 表示回车后交互输入，更安全 |
| `-h` | MySQL 服务器主机名或 IP，默认连接本地 |
| `-P` | 端口号，默认 3306（大写 `P` 是端口，小写 `p` 是密码） |
| `<databasename>` | 登录后直接进入的数据库名，可省略 |

```bash
mysql -uroot -p -h 127.0.0.1 -P 3306
```

#### 1.3 SQL 语句的五大分类

| 分类 | 全称 | 作用对象 | 代表语句 |
| --- | --- | --- | --- |
| DDL | 数据定义语言 | 库、表的结构 | `CREATE`、`ALTER`、`DROP`、`TRUNCATE` |
| DML | 数据操纵语言 | 表中的行数据 | `INSERT`、`UPDATE`、`DELETE` |
| DQL | 数据查询语言 | 表中的行数据 | `SELECT` |
| DCL | 数据控制语言 | 用户与权限 | `GRANT`、`REVOKE`、`CREATE USER` |
| TCL | 事务控制语言 | 事务 | `START TRANSACTION`、`COMMIT`、`ROLLBACK` |

---

### 2. 命名与书写规范

#### 2.1 硬性规定

1. 数据库名、表名不超过 30 个字符，变量名不超过 29 个字符。
2. 只能包含 `A-Z`、`a-z`、`0-9`、`_`，且不能以数字开头。
3. 库名、表名、字段名等对象名中间不能包含空格。
4. 同一个 MySQL 中数据库不能重名，同一个库中表不能重名，同一个表中字段不能重名。
5. 不能与保留字、数据库系统名或常用方法名冲突；必须使用时要加反引号 `` ` `` 引起来。

#### 2.2 约定俗成

- 库名、表名、列名统一小写，用下划线 `_` 分隔。
- 名字简洁明了、具有描述性，能反映所存储数据的含义。
- 库名与对应的程序名一致，例如程序 `EcommercePlatform` → 库 `ecommerce_platform`。
- 表名遵循「业务名称_表」，例如 `alipay_task`、`force_project`、`trade_config`。
- 列名遵循「表实体_属性」，例如 `product_name`；项目里也可以统一用驼峰 `productName`，但不要混用。
- 注释应清晰、简洁地说明 SQL 语句的意图、功能和影响。

---

## 第二部分 DDL 数据定义

### 3. DDL 之库管理

#### 3.1 创建数据库

```sql
CREATE DATABASE 数据库名;
CREATE DATABASE IF NOT EXISTS 数据库名;
CREATE DATABASE 数据库名 CHARACTER SET 字符集;
CREATE DATABASE 数据库名 COLLATE 排序规则;
CREATE DATABASE 数据库名 CHARACTER SET 字符集 COLLATE 排序规则;
```

字符集与排序规则：

| 项 | 说明 |
| --- | --- |
| `utf8mb4` | 推荐使用，支持 emoji 和生僻字（MySQL 中的 `utf8` 实际是 `utf8mb3`，最多 3 字节） |
| `gbk` | 中文环境的老项目常见 |
| `utf8mb4_0900_ai_ci` | 8.0 默认，`ai` 不区分重音、`ci` 不区分大小写 |
| `utf8mb4_0900_as_cs` | 区分重音与大小写 |
| `utf8mb4_general_ci` | 5.7 默认排序规则 |

```sql
show variables like 'character_set_database';
show variables like 'collation_database';
```

#### 3.2 查看

```sql
show databases;                    -- 查看当前所有库
select database();                 -- 查看当前使用的库
show tables from 数据库名;          -- 查看指定库下的所有表
show create database 数据库名;      -- 查看建库语句
use 数据库名;                       -- 切换库
```

#### 3.3 修改

```sql
alter database 数据库名 character set 字符集;
alter database 数据库名 collate 排序规则;
```

数据库没有修改名称的指令。要改名只能：备份数据 → 删除旧库 → 创建新库 → 恢复数据。

#### 3.4 删除

```sql
drop database 数据库名;             -- 直接删除
drop database if exists 数据库名;   -- 判断后再删除
```

删除是不可恢复的危险命令，确认无误后再执行。

---

### 4. DDL 之表管理：建表与数据类型

#### 4.1 建表语法

```sql
CREATE TABLE 表名(
    列名 类型 [列约束] [COMMENT '列注释'],
    列名 类型 [列约束] [COMMENT '列注释'],
    ...
    [表级约束]
) [COMMENT '表注释'];
```

#### 4.2 整数类型

| 类型 | 字节 | 有符号范围 | 无符号范围 |
| --- | --- | --- | --- |
| `TINYINT` | 1 | -128 ~ 127 | 0 ~ 255 |
| `SMALLINT` | 2 | -32768 ~ 32767 | 0 ~ 65535 |
| `MEDIUMINT` | 3 | -8388608 ~ 8388607 | 0 ~ 16777215 |
| `INT` | 4 | -2147483648 ~ 2147483647 | 0 ~ 4294967295 |
| `BIGINT` | 8 | 很大 | 很大 |

- 以上都可以加 `unsigned` 修饰，表示无符号（只存非负数）。
- 默认是有符号的，存储范围减半的问题要留意。
- `INT(11)` 里的数字只是显示宽度，不限制存储范围，8.0.17 起已废弃。

#### 4.3 浮点与定点

| 类型 | 字节 | 说明 |
| --- | --- | --- |
| `FLOAT` | 4 | 单精度浮点，近似值 |
| `DOUBLE` | 8 | 双精度浮点，近似值 |
| `DECIMAL(M,D)` | — | 定点数，精确存储，无二进制浮点误差 |

- 价格、金额等严格精度场景用 `DECIMAL`，不要用 `FLOAT` / `DOUBLE`。
- `DECIMAL(10,2)` 表示总共 10 位，其中小数 2 位。

#### 4.4 字符串类型

```sql
char(M)      -- 定长，M 表示字符数，M 不写默认 1，0 <= M <= 255
varchar(M)   -- 变长，M 必须写
```

- `CHAR(M)`：定长，不够会补空格，读取时会删掉最后的空格，适合长度固定的数据（如性别、身份证号）。
- `VARCHAR(M)`：变长，字符不够不会补空格，适合长度不固定的数据。
- 一行所有列的总长度最多 65535 字节（`TEXT`、`BLOB` 类型的列不占用这 65535，只占少量指针）。
- `utf8mb4` 下单字符最多 4 字节，所以单个 `VARCHAR` 的 M 实际远小于 65535。

| 文本类型 | 特点 | 长度范围 | 占用存储 |
| --- | --- | --- | --- |
| `TINYTEXT` | 小文本、可变长度 | 0 <= L <= 255 | L + 1 字节 |
| `TEXT` | 文本、可变长度 | 0 <= L <= 65535 | L + 2 字节 |
| `MEDIUMTEXT` | 中等文本、可变长度 | 0 <= L <= 16777215 | L + 3 字节 |
| `LONGTEXT` | 大文本、可变长度 | 0 <= L <= 4294967295 | L + 4 字节（最大 4G） |

> 备注：`TINYTEXT` 的额外开销，官方文档写的是 1 字节，部分国内资料写作 2 字节，考试以教材为准、笔记里知道有这 1 字节差异即可。

#### 4.5 时间类型

| 类型 | 名称 | 字节 | 格式 | 最小值 | 最大值 |
| --- | --- | --- | --- | --- | --- |
| `YEAR` | 年 | 1 | YYYY 或 YY | 1901 | 2155 |
| `TIME` | 时间 | 3 | HH:MM:SS | -838:59:59 | 838:59:59 |
| `DATE` | 日期 | 3 | YYYY-MM-DD | 1000-01-01 | 9999-12-31 |
| `DATETIME` | 日期时间 | 8 | YYYY-MM-DD HH:MM:SS | 1000-01-01 00:00:00 | 9999-12-31 23:59:59 |
| `TIMESTAMP` | 时间戳 | 4 | YYYY-MM-DD HH:MM:SS | 1970-01-01 00:00:00 | 2038-01-19 03:14:07 |

- `TIMESTAMP` 只占 4 字节，受时区影响，范围到 2038 年；`DATETIME` 占 8 字节，与时区无关。
- 需要跨时区一致就用 `DATETIME` 在应用层统一处理，需要自动时区换算用 `TIMESTAMP`。

插入默认当前时间、修改时自动更新为当前时间：

```sql
ts TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
dt DATETIME  DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
```

只默认当前时间、不自动更新：

```sql
ts TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
dt DATETIME  DEFAULT CURRENT_TIMESTAMP
```

> `ON UPDATE` 只在「该行其他列被修改」时才触发；如果这次 `UPDATE` 没有改动任何列的值，时间列不会刷新。

---

### 5. DDL 之表管理：修改与删除

#### 5.1 修改表结构

```sql
-- 增加列，可指定位置
alter table 表名 add 字段名 字段类型 [first | after 字段名];

-- 修改列名和类型
alter table 表名 change 原列名 新列名 新字段类型 [first | after 字段名];

-- 只修改类型或位置，不改列名
alter table 表名 modify 列名 新字段类型 [first | after 字段名];

-- 删除列
alter table 表名 drop 列名;
```

`change` 与 `modify` 的区别：`change` 能改列名，`modify` 只能改类型和位置。

#### 5.2 修改表名

```sql
alter table 表名 rename [to] 新表名;
```

#### 5.3 删除表

```sql
drop table [if exists] 数据表1, 数据表2, ...;
truncate table 表名;   -- 清空表数据
```

`DELETE` / `TRUNCATE` / `DROP` 的对比：

| 对比项 | `DELETE` | `TRUNCATE` | `DROP` |
| --- | --- | --- | --- |
| 语句类型 | DML | DDL | DDL |
| 删除内容 | 满足条件的行 | 全部行 | 表结构加数据 |
| 能否回滚 | 能（在事务中） | 不能 | 不能 |
| 自增计数器 | 不重置 | 重置 | 表都没了 |
| 是否触发触发器 | 触发 | 不触发 | 不触发 |
| 速度 | 慢（逐行） | 快 | 快 |

---

## 第三部分 DML 数据操纵

### 6. DML 数据操纵

#### 6.1 插入

```sql
-- 为一行所有字段插入（字段顺序必须与表结构一致）
insert into 表名 values (...);

-- 为一行指定字段插入
insert into 表名 (列1, 列2) values (...);

-- 一次插入多条记录
insert into 表名 values (...), (...), (...);
```

示例：

```sql
insert into student values('张三','男',18,180,'2006-12-26',null,null);

insert into student (stu_name, stu_sex, stu_age) values('李四','男',19);

insert into student values
('王五','男',18,180,'2006-12-26',null,null),
('老黑','男',18,180,'2006-12-26',null,null);
```

#### 6.2 更新

```sql
update 表名
set 列1 = 值1, 列2 = 值2
[where 条件];
```

```sql
update student set stu_name = '老王' where stu_age = 19;
update student set stu_height = stu_height + 2 where stu_age < 19;
```

> 不加 `WHERE` 会修改表中所有行的该列，执行前先 `select` 确认范围。

#### 6.3 删除

```sql
delete from 表名;                 -- 删除所有行
delete from 表名 where 条件;       -- 删除满足条件的行
```

---

## 第四部分 DQL 数据查询

### 7. DQL 单表查询

#### 7.1 查询的分类

- 单表查询：单张真实表 → 虚拟表。
- 多表查询：多张真实表 → 中间虚拟表 → 虚拟表。
- 非表查询：不依赖任何表，例如 `select 1;`、`select 9/2;`、`select version();`。

#### 7.2 基本语法

```sql
select 列名1, 列名2, ... from 表名;
```

```sql
select * from student;
select student.* from student;
select student.stu_name, student.stu_sex, student.stu_age from student;
```

#### 7.3 列别名

```sql
select 列名 as 别名 from 表名;   -- as 可以省略
```

```sql
select student.stu_name as name, student.stu_sex as sex, student.stu_age as age from student;
```

#### 7.4 去重

```sql
select distinct 列名 from 表名;
```

```sql
select distinct student.stu_age, student.stu_height from student;
```

> `distinct` 作用于后面所有列的组合，多列时是「组合去重」。

#### 7.5 查询常数

```sql
select '尚硅谷' as company, student.stu_name, student.stu_age from student;
```

#### 7.6 空值处理

空值与任何运算结果都为空：

```sql
select ifnull(stu_height, 0) + stu_age as newheight from student;
```

#### 7.7 显示表结构

```sql
describe 表名;   -- 可简写为 desc 表名;
```

#### 7.8 过滤数据

```sql
select 字段1, 字段2 from 表名 where 过滤条件;
```

#### 7.9 运算符

**算术运算符**

| 运算符 | 说明 |
| --- | --- |
| `+` `-` `*` `/` | `/` 是浮点除法 |
| `DIV` | 整数除法 |
| `%` / `MOD` | 取余 |

- 除数为 0 时不抛异常，结果为 `NULL`。
- 浮点数参与运算，结果仍是浮点。
- 用 `()` 提高优先级。
- 空值参与任何运算，结果都是 `NULL`。

**比较运算符**

| 运算符 | 说明 |
| --- | --- |
| `=` | 等于 |
| `<>` / `!=` | 不等于 |
| `<=>` | 安全等于，可用于 `NULL` 判断 |
| `IS NULL` | 空值测试 |
| `IS NOT NULL` | 非空值测试 |
| `BETWEEN ... AND ...` | 在闭区间内 |
| `NOT BETWEEN ... AND ...` | 不在区间内 |
| `IN (...)` / `NOT IN (...)` | 在 / 不在列表中 |
| `LIKE` / `NOT LIKE` | 简单模式匹配 |

`LIKE` 的通配符：

- `%`：匹配 0 个或多个字符。
- `_`：只匹配 1 个字符。

```sql
select 'aaa' like '%';     -- 1
select 'aaa' like '_';     -- 0（长度不符）
select 'aaa' like '___';   -- 1
select 'aaa' like 'a%';    -- 1
```

`LIKE` 后面的字符串如果是具体字符（如 `a`），就按具体字符匹配。

**逻辑运算符**

| 运算符 | 说明 |
| --- | --- |
| `AND` / `&&` | 与 |
| `OR` / `\|\|` | 或 |
| `NOT` / `!` | 非 |
| `XOR` | 逻辑异或，两边一真一假时为真 |

`FIND_IN_SET(str, str2)`：`str2` 是用逗号分隔的字符串，返回 `str` 在其中出现的位置。**不支持模糊匹配**，只能匹配完整元素。

```sql
select find_in_set('b', 'a,b,c');   -- 2
select find_in_set('b', 'ab,bc');   -- 0（不是完整元素）
```

---

### 8. 函数：单行函数与多行函数

#### 8.1 概念

- 内置函数：MySQL 自带，如 `abs()`、`now()`。
- 自定义函数：用户自己创建，用 `CREATE FUNCTION`。
- 单行函数：对一行中的某列操作，返回单一值，行数不变。
- 多行函数（聚合函数）：对多行操作，返回单一值，行数被压缩。

#### 8.2 数字函数

| 函数 | 用法 / 描述 |
| --- | --- |
| `ABS(x)` | 返回 x 的绝对值 |
| `SIGN(x)` | 返回符号，正数 `1`，负数 `-1`，0 返回 `0` |
| `PI()` | 返回圆周率 |
| `CEIL(x)` / `CEILING(x)` | 向上取整 |
| `FLOOR(x)` | 向下取整 |
| `LEAST(e1, e2, e3, ...)` | 返回列表中的最小值 |
| `GREATEST(e1, e2, e3, ...)` | 返回列表中的最大值 |
| `MOD(x, y)` | 返回 x 除以 y 的余数 |
| `RAND()` | 返回 0~1 的随机值 |
| `RAND(x)` | 带种子的随机值，相同 x 产生相同随机数 |
| `ROUND(x)` | 四舍五入到整数 |
| `ROUND(x, y)` | 四舍五入并保留 y 位小数 |
| `TRUNCATE(x, y)` | 截断为 y 位小数，不四舍五入 |
| `SQRT(x)` | 返回平方根，x 为负数时返回 `NULL` |

#### 8.3 字符串函数

| 函数 | 用法 / 描述 |
| --- | --- |
| `CHAR_LENGTH(s)` | 返回字符数，同 `CHARACTER_LENGTH(s)` |
| `LENGTH(s)` | 返回字节数，和字符集有关 |
| `CONCAT(s1, s2, ..., sn)` | 拼接字符串 |
| `INSERT(str, idx, len, replacestr)` | 把 str 从第 idx 位开始的 len 个字符替换为 replacestr |
| `REPLACE(str, a, b)` | 把 str 中所有 a 替换为 b |
| `UPPER(s)` / `UCASE(s)` | 转大写 |
| `LOWER(s)` / `LCASE(s)` | 转小写 |
| `LEFT(str, n)` | 返回最左边 n 个字符 |
| `RIGHT(str, n)` | 返回最右边 n 个字符 |
| `TRIM(s)` | 去掉首尾空格 |
| `SUBSTR(s, index, len)` | 从 index 起取 len 个字符，同 `SUBSTRING`、`MID` |
| `FIND_IN_SET(s1, s2)` | 返回 s1 在逗号分隔串 s2 中的位置 |
| `REVERSE(s)` | 字符串反转 |
| `NULLIF(value1, value2)` | 两者相等返回 `NULL`，否则返回 value1 |

#### 8.4 日期时间函数

**当前日期与时间**

| 函数 | 说明 |
| --- | --- |
| `CURDATE()` / `CURRENT_DATE()` | 当前日期，只有年月日 |
| `CURTIME()` / `CURRENT_TIME()` | 当前时间，只有时分秒 |
| `NOW()` / `SYSDATE()` | 当前系统日期和时间 |
| `UTC_DATE()` | UTC 日期 |
| `UTC_TIME()` | UTC 时间 |

> `NOW()` 取的是语句开始执行的时间，`SYSDATE()` 取的是函数被调用的实际时间，一条语句里多次调用 `SYSDATE()` 可能得到不同值。

**提取日期时间部分**

| 函数 | 说明 |
| --- | --- |
| `YEAR(date)` / `MONTH(date)` / `DAY(date)` | 年 / 月 / 日 |
| `HOUR(time)` / `MINUTE(time)` / `SECOND(time)` | 时 / 分 / 秒 |
| `MONTHNAME(date)` | 月份名称，如 January |
| `DAYNAME(date)` | 星期名称，如 MONDAY |
| `WEEKDAY(date)` | 星期几，**周一为 0**，周日为 6 |
| `QUARTER(date)` | 季度，1~4 |
| `WEEK(date)` / `WEEKOFYEAR(date)` | 一年中的第几周 |
| `DAYOFYEAR(date)` | 一年中的第几天 |
| `DAYOFMONTH(date)` | 所在月份的第几天 |
| `DAYOFWEEK(date)` | 星期几，**周日为 1**，周六为 7 |

> `WEEKDAY` 和 `DAYOFWEEK` 的起始值不一样，这是易错点。

**日期计算**

| 函数 | 说明 |
| --- | --- |
| `DATE_ADD(datetime, INTERVAL expr type)` / `ADDDATE(...)` | 返回相差 `INTERVAL` 时间段的日期时间 |
| `DATE_SUB(date, INTERVAL expr type)` / `SUBDATE(...)` | 返回相差 `INTERVAL` 时间间隔的日期 |
| `ADDTIME(time1, time2)` | time1 加 time2，time2 为数字时代表秒，可为负数 |
| `SUBTIME(time1, time2)` | time1 减 time2，time2 为数字时代表秒，可为负数 |
| `DATEDIFF(date1, date2)` | 返回 date1 - date2 的间隔天数 |
| `TIMEDIFF(time1, time2)` | 返回 time1 - time2 的时间间隔 |
| `FROM_DAYS(N)` | 返回从 0000 年 1 月 1 日起 N 天后的日期 |
| `TO_DAYS(date)` | 返回日期距 0000 年 1 月 1 日的天数 |
| `LAST_DAY(date)` | 所在月份最后一天的日期 |
| `MAKEDATE(year, n)` | 由年份和该年第 n 天返回日期 |
| `MAKETIME(hour, minute, second)` | 由时分秒组合成时间 |

```sql
select adddate(current_date(), interval 1 month);
select subdate(current_date(), interval 20 day);
select datediff(current_date(), '2024-11-11');
```

**格式化与解析**

```sql
date_format(date, fmt)   -- 把标准时间按 fmt 格式转成字符串
time_format(time, fmt)   -- 把时间按 fmt 格式转成字符串
str_to_date(str, fmt)    -- 把 fmt 格式的字符串转成标准时间
```

| 格式符 | 说明 | 格式符 | 说明 |
| --- | --- | --- | --- |
| `%Y` | 4 位年份 | `%y` | 2 位年份 |
| `%M` | 月名（January） | `%m` | 2 位月份（01） |
| `%b` | 缩写月名（Jan.） | `%c` | 数字月份（1） |
| `%D` | 带英文后缀的天（1st） | `%d` | 2 位天（01） |
| `%e` | 数字天（1, 2, 3） | `%h` / `%l` | 12 小时制（01） |
| `%H` | 24 小时制（01） | `%k` | 24 小时制（1, 2, 3） |
| `%N` | 分钟（00） | `%S` / `%s` | 秒（00） |
| `%W` | 星期名称（Sunday） | `%a` | 星期缩写（Sun） |
| `%w` | 周中天数（0=Sunday） | `%U` | 年中的第几周，周日为一周第一天 |
| `%j` | 3 位表示年中天数（001） | `%u` | 年中的第几周，周一为一周第一天 |
| `%T` | 24 小时制 | `%r` | 12 小时制 |
| `%p` | AM 或 PM | `%%` | 百分号 |

应用：查询所有和今天同月同日生日的学生

```sql
select * from student
where day(stu_birth) = day(now()) and month(stu_birth) = month(now());

select * from student
where date_format(stu_birth, '%m-%d') = date_format(now(), '%m-%d');
```

#### 8.5 流程函数

```sql
if(condition, true_value, false_value)   -- condition 成立返回 true_value，否则 false_value
ifnull(column, null_value)               -- column 为 NULL 时返回 null_value
```

`CASE` 两种写法：

```sql
-- 写法一：条件判断
case
    when condition1 then result1
    when condition2 then result2
    else default_result
end [as alias_name]

-- 写法二：等值判断
case 列名
    when value1 then result1
    when value2 then result2
    else default_result
end [as alias_name]
```

#### 8.6 信息函数

| 函数 | 说明 |
| --- | --- |
| `database()` | 当前所在库名 |
| `user()` / `current_user()` | 当前连接用户（含主机） |
| `version()` | MySQL 版本 |
| `connection_id()` | 当前连接 ID |
| `last_insert_id()` | 最近一次 `INSERT` 生成的自增值 |

#### 8.7 聚合函数（多行函数）

| 函数 | 说明 |
| --- | --- |
| `avg(列名)` | 计算某列平均值 |
| `sum(列名)` | 计算某列之和 |
| `min(列名)` | 计算某列最小值 |
| `max(列名)` | 计算某列最大值 |
| `count(...)` | 统计数量 |

`COUNT` 的几种写法：

| 写法 | 统计内容 | NULL 处理 | 性能 |
| --- | --- | --- | --- |
| `COUNT(*)` | 所有行数 | 计入 | 最优（有优化） |
| `COUNT(1)` | 所有行数 | 计入 | 与 `COUNT(*)` 等价 |
| `COUNT(字段)` | 该字段非 NULL 的行数 | 忽略 | 依赖索引 |
| `COUNT(DISTINCT 字段)` | 去重后非 NULL 的行数 | 忽略 | 较慢（需去重） |

注意事项：

- 聚合函数**之间不可叠加使用**，例如 `sum(count(*))` 非法。
- 聚合函数会忽略 `NULL`，`avg` 的分母是非空行数。
- 没有 `GROUP BY` 时，聚合函数作用于全表。

---

### 9. 高级查询：分组、排序、分页、窗口函数

#### 9.1 分组查询

```sql
select 分组列, 聚合函数
from 表名
where 分组前的筛选条件
group by 分组列
having 分组后的筛选条件;
```

```sql
select stu_sex, count(*), round(avg(stu_height), 1) from student group by stu_sex;

select stu_age, count(*), round(avg(stu_height), 1)
from student
where stu_age >= 18
group by stu_age
having round(avg(stu_height), 1) > 180;
```

`WHERE` 与 `HAVING` 的区别：

| 对比项 | `WHERE` | `HAVING` |
| --- | --- | --- |
| 执行时机 | 分组前 | 分组后 |
| 能否用聚合函数 | 不能 | 能 |
| 能否用列别名 | 不能 | 能 |
| 作用对象 | 原始行 | 分组结果 |

> 8.0 默认开启 `ONLY_FULL_GROUP_BY`，`select` 列表中的非聚合列必须出现在 `group by` 中，否则报错。

#### 9.2 排序查询

```sql
order by 列名 asc | desc;
```

- `asc` 从小到大，是默认值，可以不写。
- `desc` 从大到小。
- 多列排序：`order by 列1 desc, 列2 asc`，前一个值相同时才按后一个排。

#### 9.3 分页（数据切割）

```sql
select 列, 列, 函数
from 表名
where 条件
limit 位置偏移量, 行数;
```

```sql
limit 10;          -- 前 10 行
limit 0, 10;       -- 从第 0 行起取 10 行
limit 20, 10;      -- 跳过 20 行取 10 行，等价于 limit 10 offset 20
```

分页公式：第 n 页、每页 m 条 → `limit (n-1) * m, m`。

#### 9.4 列别名的使用范围

标准 SQL 不允许在 `WHERE` 子句中引用列别名，因为此时别名还没生成。

- 可以用别名的地方：`select` 列表、`group by`、`having`、`order by`。
- 不可以用别名的地方：`where`。

#### 9.5 查询的执行顺序

书写顺序：

```sql
select ... from ... where ... group by ... having ... order by ... limit ...
```

实际执行顺序：

```text
FROM → WHERE → GROUP BY → 聚合计算 → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```

理解了执行顺序，就能解释「为什么 `where` 不能用别名、不能用聚合函数」。

#### 9.6 窗口函数

窗口函数在结果集上做聚合、排序、排名，但**不改变查询结果的行数**，必须配合 `OVER` 子句指定窗口大小和排序。

按功能分类：

| 分类 | 函数 | 说明 |
| --- | --- | --- |
| 序号函数 | `ROW_NUMBER()` | 顺序排序，1、2、3，不重复 |
| | `RANK()` | 并列排序，会跳号，如 1、1、3 |
| | `DENSE_RANK()` | 并列排序，不跳号，如 1、1、2 |
| 分布函数 | `PERCENT_RANK()` | 等级值百分比 |
| | `CUME_DIST()` | 累积分布值 |
| 前后函数 | `LAG(expr, n)` | 返回当前行前 n 行的 expr 值 |
| | `LEAD(expr, n)` | 返回当前行后 n 行的 expr 值 |
| 首尾函数 | `FIRST_VALUE(expr)` | 返回窗口中第一个 expr 值 |
| | `LAST_VALUE(expr)` | 返回窗口中最后一个 expr 值 |
| 其他函数 | `NTH_VALUE(expr, n)` | 返回窗口中第 n 个 expr 值 |
| | `NTILE(n)` | 把分区内有序数据分成 n 个桶，返回桶编号 |

语法：

```sql
-- 语法一
聚合函数 OVER ([PARTITION BY 字段 ORDER BY 字段 ASC|DESC])

-- 语法二：命名窗口，便于复用
聚合函数 OVER 窗口名 ... WINDOW 窗口名 AS (PARTITION BY 字段 ORDER BY 字段 ASC|DESC)
```

示例：

```sql
-- 不分区：和整表的平均值对比
select id, name, price, category_id, avg(price) over() as avg_all from goods;

-- 按分类分区：和本分类的平均值对比
select id, name, price, category_id,
       avg(price) over(partition by category_id) as avg_cat
from goods;

-- 每个分类内部按价格降序排名
select id, category_id, name, price,
       row_number() over(partition by category_id order by price desc) as rn,
       rank()       over(partition by category_id order by price desc) as rk,
       dense_rank() over(partition by category_id order by price desc) as drk
from goods;

-- 每组取价格最高的前 3 名（窗口函数不能直接写在 where 里，需要套一层）
select * from (
    select id, category_id, name, price,
           row_number() over(partition by category_id order by price desc) as rn
    from goods
) t
where t.rn <= 3;
```

注意事项：

- 窗口函数只能在 `SELECT` 列表和 `ORDER BY` 中使用，不能写在 `WHERE` 或 `GROUP BY` 里。
- `ROW_NUMBER` / `RANK` / `DENSE_RANK` 的区别是并列时的处理方式，取「前 N 名」时要想清楚用哪个。
- 窗口函数是 8.0 才有的特性，5.7 需要改用自连接或变量模拟。

---

## 第五部分 约束与多表

### 10. 约束

#### 10.1 概念

约束是表级别的规定，是对数据的限制语法。

- 作用：确保表数据的准确性、可靠性、正确性。
- 添加时机：建表时直接添加；建表后通过 `alter table` 添加。
- 分类：
  - **域（列）级约束**：非空 `not null`、默认值 `default`、检查 `check`。
  - **实体（行）级约束**：主键 `primary key`、唯一 `unique`、自增 `auto_increment`。
  - **引用（多表）级约束**：外键 `foreign key`，需要对比其他表的列才有效。

#### 10.2 非空约束 NOT NULL

```sql
create table 表名(
    字段名 数据类型 not null
);

-- 添加：改列定义即可
alter table 表名 modify 字段名 数据类型 not null;

-- 删除：改成允许为空
alter table 表名 modify 字段名 数据类型 null;
```

#### 10.3 默认值约束 DEFAULT

```sql
字段名 数据类型 default 默认值
```

- 插入数据时没有显式赋值，就走默认值。
- 显式插入 `NULL` 不会给默认值（除非列又加了 `NOT NULL`，此时会报错）。
- 默认值的类型要与列类型匹配。
- 主键、唯一约束的列一般不加默认值：主键靠自增或显式赋值，硬加默认值容易造成重复主键。

#### 10.4 检查约束 CHECK

```sql
check (表达式)
```

```sql
create table emp3(
    gender char,
    age int,
    check (gender in ('男', '女'))
);

alter table emp3 add constraint age_ck check (age > 18);
```

- 检查约束属于表级约束，不属于某一列。
- 8.0.16 起才真正强制执行；5.7 只解析不生效。
- 不推荐大量使用，复杂的业务校验建议交给程序做。

查看与删除：

```sql
select * from information_schema.TABLE_CONSTRAINTS
where TABLE_SCHEMA = 'test04_lib' and TABLE_NAME = 'emp3';

alter table emp3 drop constraint emp3_chk_1;
```

#### 10.5 唯一约束 UNIQUE

```sql
create table emp4(
    name varchar(50),
    phone varchar(11) unique
);

-- 表级写法
create table emp7(
    name varchar(20),
    phone varchar(11),
    unique key (phone, name)
);
```

- 限定某列或组合列的值在表中唯一。
- 一个表可以有多个唯一约束，也可以做组合列唯一。
- 唯一约束列**允许为 NULL**，且可以有多个 `NULL`（`NULL` 不参与唯一性比较）。
- 创建时约束名默认是列名，组合约束默认取第一列名。
- 加约束：`alter table emp7 add constraint uk_phone_name unique key (phone, name);`
- 删约束：`alter table emp7 drop constraint 约束名;` 或 `alter table emp7 drop index 索引名;`

#### 10.6 主键约束 PRIMARY KEY

确保表中行数据至少有一列不重复，这一列就是主键列，如身份证号、学号。

```sql
create table emp8(
    e_id int primary key,
    e_name varchar(20),
    e_age int
);

-- 表级写法（复合主键也这样写）
create table emp9(
    e_id int,
    e_name varchar(20),
    e_age int,
    primary key (e_id)
);

alter table emp8 add primary key (e_id);
alter table emp8 drop primary key;
```

要点：

- 主键约束 = 唯一 + 非空。
- 每个表只能有一个主键，但主键可以由多列组成（复合主键）。
- 主键列类型可以是任意类型，只要唯一且不为空。
- 命名习惯：`xxid` 或 `xx_id`，如 `stu_id`、`e_id`，没有强制要求。
- 创建主键约束时，系统自动在对应列上建立主键索引，名字固定为 `PRIMARY`。
- 删除主键约束时，对应的主键索引会自动删除；但如果有 `auto_increment`，要先去掉自增才能删主键。
- 索引能提升查询效率，建议每张表都建主键。

#### 10.7 自增约束 AUTO_INCREMENT

```sql
create table emp9(
    e_id int primary key auto_increment,
    e_name varchar(10)
);
```

```sql
alter table 表名 modify 列名 int auto_increment;
alter table 表名 modify 列名 int;   -- 取消自增
```

要点：

- 一张表只能有一个自增列。
- 自增列必须建在主键或唯一列（被索引的列）上。
- 自增列必须是整数类型。
- 插入时不指定该列、或插入 `0`、或插入 `NULL`，都走自增；显式给值则用给的值。
- 删除数据后自增值不会回退；`TRUNCATE` 会重置。

#### 10.8 外键约束 FOREIGN KEY

引用其他表主键列值的列称为外键，外键的取值必须落在被引用主键的取值范围内。

```sql
create table emp11(
    sid int primary key auto_increment,
    sname varchar(20)
);

create table emp12(
    cid int primary key auto_increment,
    number int,
    sid int,
    constraint s_s_1_kf foreign key (sid) references emp11(sid)
);
```

```sql
-- 建表后添加
alter table emp12 add constraint s_s_1_kf foreign key (sid) references emp11(sid);

-- 删除外键（分两步：先删约束，再删索引）
alter table emp12 drop foreign key s_s_1_kf;
show index from emp12;                 -- 确认索引是否还在
alter table emp12 drop index s_s_1_kf;
```

要点：

- 每个表可以有多个外键。
- 被引用的表叫主表，拥有外键的表叫子表。
- 外键类型必须与被引用主键类型严格一致（`INT` 对 `INT`），字段名尽量保持一致。
- 外键列上会自动创建索引；删除外键约束后索引不会自动消失，需要手动 `drop index`。
- 关系型数据库中的「关系」指的就是主外键关系，有主外键关联的两张表可以做水平联查（`JOIN`）。
- 有外键约束时，删除主表数据可能因子表引用而失败：必须先删除子表中关联的引用数据，再删主表。

级联选项（写在 `on delete` / `on update` 后面）：

| 选项 | 行为 |
| --- | --- |
| `CASCADE` | 父表 `update` / `delete` 时，同步 `update` / `delete` 子表的匹配记录 |
| `SET NULL` | 父表 `update` / `delete` 时，把子表匹配记录的外键列设为 `NULL`（该列不能是 `NOT NULL`） |
| `NO ACTION` | 子表有匹配记录时，不允许父表更新或删除 |
| `RESTRICT` | 同 `NO ACTION`，都是立即检查外键约束 |
| `SET DEFAULT` | 父表有变更时，把子表外键列设为默认值，但 InnoDB 不能识别 |

```sql
constraint fk_did foreign key (did) references dept(did)
    on delete cascade on update cascade
```

> 日常调试可以临时关闭外键检查：`set foreign_key_checks = 0;`，做完记得改回 `1`。

---

### 11. 多表关系与多表查询

#### 11.1 三种表关系

| 关系 | 实现方式 |
| --- | --- |
| 一对一 | ① 外键加唯一约束；② 外键直接当主键 |
| 一对多 | 正常加外键约束，不加唯一约束 |
| 多对多 | 建中间表，中间表包含两个外键，主表数据之间间接关联；中间表外键不能加唯一约束 |

#### 11.2 垂直合并（结果集纵向拼接）

```sql
create database if not exists multitable;

create table a(aid int, name varchar(20));
create table b(bid int, bname varchar(20));

insert into a values(1, 'aaa'), (2, 'bbb'), (3, 'ccc');
insert into b values(1, 'aaa'), (2, 'ddd'), (3, 'ccc');
```

```sql
-- 去重
select aid, name from a
union
select bid, bname from b;

-- 不去重
select aid, name from a
union all
select bid, bname from b;
```

要点：

- `union` 会去重并排序，`union all` 直接拼接、不排序，性能更好。
- 上下两个查询的**列数必须相同、类型要兼容**，列名以第一个查询为准。
- 垂直合并不要求主外键。

#### 11.3 水平合并（连接查询）

**内连接**：只保留两边都匹配上的行。

```sql
select * from 表1 别名1
[inner] join 表2 别名2 on 别名1.主键 = 别名2.外键;

-- 隐式内连接（老写法）
select * from 表1, 表2 where 表1.主键 = 表2.外键;
```

多张表继续往后追加 `join ... on ...` 即可。

> 多表中可能存在相同列名，所以要用「表.列名」的形式；如果不加连接条件，会做笛卡尔积，所有行两两组合一遍。

**外连接**：保留一侧的全部行，另一侧匹配不上就补 `NULL`。

```sql
select * from 表1 left  join 表2 on 表1.主键 = 表2.外键;   -- 左外连接
select * from 表1 right join 表2 on 表1.主键 = 表2.外键;   -- 右外连接
```

- 细节 1：用 `left` / `right` 选择一个逻辑主表，主表的数据一定会被查出来（这能解决外键为 `NULL` 的数据丢失问题）。
- 细节 2：一旦用了外连接，后面的连接就都按外连接处理。
- MySQL 没有 `full join`，全外连接要用 `left join union right join` 模拟。

**自然连接**：自动找两个表中相同的列名做等值连接，可以省略 `on`。

```sql
select * from emp natural join dept;
select * from emp natural left  join dept;
select * from emp natural right join dept;
```

> 除了主外键，其他同名且值相等的列也会被自动当成连接条件，容易出错，实际项目里少用。

**自连接**：不是独立语法，是一种查询场景——同一张表自己连接自己。

典型场景：员工表里有「领导编号」，要查出每个员工及其领导姓名。

```sql
select e.ename as 员工, m.ename as 领导
from emp e
left join emp m on e.manager_id = m.emp_id;
```

#### 11.4 连接方式对比

| 连接方式 | 关键字 | 结果 |
| --- | --- | --- |
| 内连接 | `inner join` / `join` | 只保留双方匹配的行 |
| 左外连接 | `left join` | 保留左表全部行 |
| 右外连接 | `right join` | 保留右表全部行 |
| 自然连接 | `natural join` | 自动按同名列做内连接 |
| 交叉连接 | `cross join` | 笛卡尔积 |

---

### 12. 子查询

#### 12.1 概念

子查询是指在 SQL 语句中嵌套另一个完整的 `SELECT` 语句，被嵌套的查询称为子查询或内部查询。

按返回结果形态分四类：

| 类型 | 返回结果 | 常见比较方式 |
| --- | --- | --- |
| 标量子查询 | 一个值 | `= > < >= <= <>` |
| 行子查询 | 一行（多列） | `(a, b) = (子查询)` |
| 列子查询 | 一列（多行） | `IN` / `NOT IN` / `ANY` / `ALL` |
| 表子查询 | 一张表 | 当作派生表放在 `from` 后面 |

#### 12.2 四类示例

**标量子查询**：返回值可以参与运算或比较。

```sql
select ename, salary
from employees
where salary > (select avg(salary) from employees);
```

**行子查询**：查询与某个特定员工拥有相同 `job_id` 和 `salary` 的员工。

```sql
select *
from employees
where (job_id, salary) = (
    select job_id, salary
    from employees
    where employee_id = 100
);
```

**列子查询**：查询所有属于 IT 部门的员工信息。

```sql
select employee_id, last_name, department_id
from employees
where department_id in (
    select department_id
    from departments
    where department_name = 'IT'
);
```

**表子查询**：查询各部门中工资最高的员工信息。

```sql
select t1.department_id, t1.last_name, t1.salary
from employees t1
join (
    select department_id, max(salary) as max_sal
    from employees
    group by department_id
) t2 on t1.department_id = t2.department_id and t1.salary = t2.max_sal;
```

> 表子查询必须起别名（这里叫 `t2`），否则 MySQL 会报错。

#### 12.3 DML 中嵌套子查询

**UPDATE 中嵌套**：MySQL 不允许在 `update` 的子查询里直接查同一张表，需要再套一层派生表绕过检查。

```sql
update t_employee
set salary = (
    select salary from (
        select salary from t_employee where ename = 'xxx'
    ) as temp
);
```

原理：把「从原表查数据」变成「从原表的查询结果（临时表）中查数据」，骗过 MySQL 的语法检查器，相当于再套一层释放表引用。

**DELETE 中嵌套**：同理。

```sql
delete from t_employee
where did = (
    select did from (
        select did from t_employee where ename = 'xxx'
    ) as temp
);
```

**INSERT 中嵌套**：复制表结构与数据。

```sql
-- 只复制表结构，不带数据
create table employee like t_employee;

-- 复制数据（表已存在）
insert into employee select * from t_employee;

-- 建表的同时复制数据
create table employee as (select * from t_employee);
```

> `create table ... like` 会复制结构、索引和自增属性；`create table ... as select` 只复制列定义和数据，不复制索引、主键、自增。

---

## 第六部分 事务与安全

### 13. 事务与隔离级别

#### 13.1 概念

事务是一套操作数据命令的有序集合，是一个不可分割的工作单位。

- 事务中单条命令不会立即改变数据库数据；内部全部命令执行成功，才统一更新数据。
- 任意一条命令失败，就进行状态回滚。
- 事务由「事务开始」与「事务结束」之间执行的全部数据库操作组成。

#### 13.2 ACID 四大特性

| 特性 | 含义 |
| --- | --- |
| 原子性 Atomicity | 事务内的操作要么全部成功，要么全部失败回滚 |
| 一致性 Consistency | 事务执行前后，数据从一个合法状态变到另一个合法状态 |
| 隔离性 Isolation | 并发事务之间互不干扰 |
| 持久性 Durability | 事务提交后，修改永久保存 |

#### 13.3 手动提交模式

```sql
show variables like 'autocommit';   -- 默认 ON
set autocommit = false;             -- 或 set autocommit = 0;
set autocommit = true;              -- 或 set autocommit = 1;
```

```sql
select * from courses;
update students set gender = '女' where gender = '男';
rollback;
```

> 注意：如果没有 `commit` / `rollback` 就把 `autocommit` 改回 1，之前的语句会逐条生效，而不是整体回滚。

#### 13.4 显式事务

```sql
start transaction;   -- 开启事务
-- 一系列 DML
commit;              -- 提交
rollback;            -- 回滚
```

回滚到指定保存点：

```sql
start transaction;
insert into t values (1);
savepoint sp1;
insert into t values (2);
rollback to sp1;     -- 只回滚到 sp1，第 1 条插入仍然有效
commit;
```

#### 13.5 DDL 不支持事务

`create`、`drop`、`alter`、`truncate` 都是 DDL，会隐式提交，无法回滚；事务只对 `insert`、`update`、`delete` 有效。

```sql
start transaction;
truncate t_employee;
rollback;            -- 回滚无效，表数据已经清空
```

#### 13.6 隔离性

一个事务内部的操作及使用的数据，对并发的其他事务是隔离的，并发执行的各个事务之间不能互相干扰。

| 隔离级别 | 概述 | 脏读 | 不可重复读 | 幻读 |
| --- | --- | --- | --- | --- |
| `READ-UNCOMMITTED` | 读未提交的事务数据 | 是 | 是 | 是 |
| `READ-COMMITTED` | 读已提交的事务数据（Oracle 默认） | 否 | 是 | 是 |
| `REPEATABLE-READ` | 可重复读（MySQL 默认） | 否 | 否 | 是（小概率） |
| `SERIALIZABLE` | 串行化 | 否 | 否 | 否 |

- `SERIALIZABLE` 把并行改成串行，本质是加互斥锁，能防止脏读、不可重复读和幻读，但并发性能最差。
- 隔离级别越高，数据一致性越好，并发性能越弱。

三种并发问题：

| 问题 | 定义 |
| --- | --- |
| 脏读 | 一个事务读到了另一个事务**未提交**的数据（数据本身可能是错的） |
| 不可重复读 | 一个事务内两次读同一行，结果不同，因为另一事务**提交了修改**（针对已存在的行） |
| 幻读 | 一个事务内两次读同一范围，记录数不一样，因为另一事务**提交了新增或删除**（针对行数） |

查看与修改隔离级别：

```sql
-- 查看
select @@transaction_isolation;
select @@global.transaction_isolation;

-- 修改
set transaction_isolation = 'repeatable-read';                 -- 当前会话
set global transaction_isolation = 'read-committed';           -- 全局，对新连接生效
```

5.7 中变量名是 `tx_isolation`，8.0 改为 `transaction_isolation`。

---

### 14. 用户与权限管理

#### 14.1 常用权限

| 权限项 | 说明 |
| --- | --- |
| `SELECT` | 查询表中的数据 |
| `INSERT` | 插入新数据到表中 |
| `UPDATE` | 更新表中的现有数据 |
| `DELETE` | 从表中删除数据 |
| `CREATE` | 创建新的数据库或表 |
| `DROP` | 删除数据库或表 |
| `GRANT OPTION` | 把自己拥有的权限授予其他用户 |
| `ALL PRIVILEGES` | 所有操作权限 |

#### 14.2 用户管理

```sql
-- 创建用户：'用户名'@'主机'，% 表示任意主机
create user 'zhao'@'%' identified by '123456';

-- 授权
grant select on multitable.* to 'zhao'@'%';
grant insert on multitable.* to 'zhao'@'%';

-- 回收权限
revoke insert on multitable.* from 'zhao'@'%';

-- 删除用户
drop user 'zhao'@'%';
```

常用辅助命令：

```sql
select user, host from mysql.user;          -- 查看所有用户
show grants for 'zhao'@'%';                 -- 查看某用户的权限
flush privileges;                           -- 重载权限表（直接改表后需要）
alter user 'zhao'@'%' identified by 'new_pwd';   -- 改密码
```

> MySQL 8.0 移除了 `grant ... identified by ...` 的用法，必须先 `create user` 再 `grant`；`grant` 之后一般不需要手动 `flush privileges`。

---

### 15. 数据备份与还原

#### 15.1 逻辑备份 mysqldump

```bash
# 备份单库中的单表
mysqldump -u username -p database_name 表名 > backup.sql

# 备份单库中的多表
mysqldump -u username -p database_name 表名1 表名2 ... > backup.sql

# 备份整个库的所有表
mysqldump -u username -p database_name > backup.sql

# 备份多个库
mysqldump -u username -p --databases db1 db2 > backup.sql

# 例如
mysqldump -uroot -proot studb > d:/backup.sql
```

要点：

- `-p` 后面如果直接写密码，必须紧贴 `-p`，不能有空格。
- 以上命令要在**未连接 mysql** 的状态下执行（打开 cmd 直接跑）。
- 备份文件是 SQL 文本，可以直接阅读、编辑。

#### 15.2 还原

```bash
mysql -u username -p database_name < backup.sql
```

- 需要提前建好对应的数据库（除非备份时用了 `--databases`，那样备份文件自带 `create database`）。
- 迁移时确保源服务器和目标服务器的 MySQL 版本兼容。

#### 15.3 生产常用参数

```bash
mysqldump -uroot -p123456 --set-gtid-purged=OFF --single-transaction \
          --routines --triggers multitable > D:\multi.sql

mysql -uroot -p123456 newdatabase < D:\multi.sql
```

| 参数 | 作用 | 默认 |
| --- | --- | --- |
| `--set-gtid-purged=OFF` | 不写入 GTID 位点那一行 `SET @@GLOBAL.GTID_PURGED` | `AUTO`：服务端 `gtid_mode=ON` 就写入 |
| `--single-transaction` | 用一致性快照导出，不锁表（仅 InnoDB 有效） | 关闭 |
| `--routines` | 导出存储过程和函数 | 关闭 |
| `--triggers` | 导出触发器 | 开启（`--skip-triggers` 才关） |
| `--events` | 导出事件调度器 | 关闭 |
| `--flush-logs` | 导出前刷新日志，便于配合 binlog 做时间点恢复 | 关闭 |

#### 15.4 逻辑备份与物理备份

| 对比项 | 逻辑备份（`mysqldump`） | 物理备份（冷备 / XtraBackup） |
| --- | --- | --- |
| 备份内容 | SQL 语句 | 数据文件、日志文件 |
| 跨版本迁移 | 方便 | 要求版本、平台接近 |
| 速度 | 慢（数据量大时很慢） | 快 |
| 恢复粒度 | 库、表 | 整个实例 |

#### 15.5 增量与局部恢复

全量备份只能恢复到备份那一刻的状态。备份之后到故障之前的数据，要靠 **binlog** 重放，这部分见第 16.7 节。

---

## 第七部分 日志与速查

### 16. 日志

#### 16.1 日志总览

| 日志 | 记录内容 | 默认状态 | 主要用途 |
| --- | --- | --- | --- |
| 错误日志 error log | 启动、运行、崩溃过程中的错误与警告 | 开启（不可关闭） | 排查启动失败、崩溃 |
| 通用查询日志 general query log | 所有客户端连接与收到的每条 SQL | 关闭 | 调试、审计 |
| 慢查询日志 slow query log | 执行时间超过阈值的语句 | 关闭 | 性能优化 |
| 二进制日志 binary log（binlog） | 所有更改数据的语句或行镜像 | 开启 | 主从复制、数据恢复、审计 |
| 中继日志 relay log | 从库收到的、待重放的主库 binlog | 从库自动 | 主从复制 |
| 重做日志 redo log | 数据页的物理修改 | InnoDB 必备 | 崩溃恢复、保证持久性 |
| 回滚日志 undo log | 修改前的旧值 | InnoDB 必备 | 回滚、MVCC 一致性读 |

日志文件默认都在数据目录（`datadir`）下，先确认位置：

```sql
select @@datadir;
show variables like 'log_error';
```

#### 16.2 错误日志

记录 MySQL 启动、关闭、运行期间的错误、警告和异常，是排查问题的第一站。

```sql
show variables like 'log_error';            -- 日志文件位置
show variables like 'log_error_verbosity';  -- 日志级别，默认 2
```

- 错误日志默认开启，**不能关闭**，只能修改路径和级别。
- Windows 下默认在数据目录中，文件名为 `主机名.err`；Linux 常见路径为 `/var/log/mysql/error.log`。
- 级别：`1` 只记错误，`2` 记错误和警告，`3` 记错误、警告和提示。
- 常见内容：版本与端口、启动参数、InnoDB 初始化、表损坏、崩溃堆栈。

#### 16.3 通用查询日志

记录每个客户端连接和它发来的每条 SQL（包括语法错误、未执行的语句），用于调试和审计。

```sql
show variables like 'general_log%';
show variables like 'log_output';       -- FILE / TABLE / NONE，默认 FILE

set global general_log = on;
set global general_log = off;
```

- 默认关闭，**开销很大**（每条语句都要写盘），生产环境不要常开，只在排查问题时临时打开。
- `log_output = 'TABLE'` 时日志写入 `mysql.general_log` 表，方便直接查询：

```sql
select event_time, user_host, argument
from mysql.general_log
order by event_time desc
limit 20;

truncate table mysql.general_log;       -- 清理
```

> `log_output` 是全局变量，改完立即生效，不需要重启；查询 `mysql.general_log` 表之前要先确认 `log_output` 包含 `TABLE`。

#### 16.4 慢查询日志

记录执行时间超过 `long_query_time` 的语句，是做 SQL 优化的主要依据。

```sql
show variables like 'slow_query_log%';
show variables like 'long_query_time';   -- 单位秒，默认 10

set global slow_query_log = on;
set global long_query_time = 2;          -- 只对新连接生效
set session long_query_time = 0.5;       -- 当前会话立即生效
```

常用参数：

| 参数 | 作用 | 默认值 |
| --- | --- | --- |
| `slow_query_log` | 是否开启慢查询日志 | `OFF` |
| `slow_query_log_file` | 日志文件路径 | `数据目录/主机名-slow.log` |
| `long_query_time` | 慢查询阈值（秒，可带小数） | `10` |
| `log_queries_not_using_indexes` | 记录未使用索引的语句 | `OFF` |
| `log_slow_admin_statements` | 记录 `ALTER`、`ANALYZE` 等管理语句 | `OFF` |
| `min_examined_row_limit` | 扫描行数低于该值不记录 | `0` |
| `log_slow_replica_statements` | 从库上记录慢查询（旧名 `log_slow_slave_statements`） | `OFF` |
| `log_output` | 输出到文件还是表 | `FILE` |

查看与分析：

```bash
# 按总耗时排序，取前 10 条
mysqldumpslow -s t -t 10 /var/lib/mysql/hostname-slow.log

# 按执行次数排序
mysqldumpslow -s c -t 10 /var/lib/mysql/hostname-slow.log
```

`mysqldumpslow` 常用选项：`-s` 排序方式（`t` 总时间、`c` 次数、`at` 平均时间），`-t` 取前 N 条，`-g` 按正则过滤。

也可以输出到表里直接查：

```sql
set global log_output = 'TABLE';
select start_time, query_time, rows_examined, sql_text
from mysql.slow_log
order by query_time desc
limit 10;
```

> 慢查询日志只告诉你「哪条慢」，要搞清楚「为什么慢」，还要配合 `EXPLAIN` 看执行计划。

#### 16.5 二进制日志 binlog

记录所有造成数据变更的操作（DDL 和 DML，不含纯查询），是复制和恢复的基础。

**作用**

1. 主从复制：从库拉取主库 binlog 重放，保持数据一致。
2. 数据恢复（PITR）：全量备份 + binlog 重放，可恢复到任意时间点。
3. 审计：追溯谁在什么时候改了数据。

**开启与查看**

```sql
show variables like 'log_bin';           -- 8.0 默认 ON
show variables like 'binlog%';
show variables like 'sync_binlog';
```

- 8.0、5.7 都默认开启（`log_bin = ON`）；如果被关闭，需要在 `my.ini` / `my.cnf` 的 `[mysqld]` 下加 `log-bin=mysql-bin` 后重启。
- `sync_binlog = 1` 表示每次提交都刷盘，最安全；`0` 由系统决定刷盘时机，性能好但可能丢日志。

**日志格式**

| 格式 | 记录内容 | 优点 | 缺点 |
| --- | --- | --- | --- |
| `STATEMENT` | 原始 SQL 语句 | 日志小、易读 | 含 `NOW()`、`UUID()`、`RAND()` 等不确定函数时主从不一致 |
| `ROW` | 每一行数据修改前后的镜像 | 最安全，主从强一致 | 日志体积大，批量操作时膨胀明显 |
| `MIXED` | 由 MySQL 自动选择 | 折中 | 行为不完全可预期 |

```sql
show variables like 'binlog_format';     -- 8.0 默认 ROW
set global binlog_format = 'ROW';
```

> 生产环境推荐 `ROW`，并且设置 `binlog_row_image = FULL`（记录完整前后镜像），否则部分恢复场景拿不到完整数据。

**查看日志列表与内容**

```sql
show binary logs;                        -- 列出所有 binlog 文件（旧写法 show master logs）
show master status;                      -- 当前正在写的文件和位点
show binlog events in 'binlog.000001' limit 10;
show binlog events in 'binlog.000001' from 1234 limit 10;
```

> 命名变更：8.0.22 起 `show slave status` 改名 `show replica status`；8.2 起 `show master status` 改名 `show binary log status`。旧名在 8.0 中仍可用，只是标记为废弃。

**用 mysqlbinlog 解析**

```bash
# 解析成可读的 SQL（ROW 格式需要 -v 才能看到行变更）
mysqlbinlog --base64-output=DECODE-ROWS -v binlog.000001 > b1.sql

# 按时间范围截取
mysqlbinlog --start-datetime="2026-10-24 09:00:00" \
            --stop-datetime="2026-10-24 10:00:00" \
            binlog.000001 > part.sql

# 按位点范围截取（恢复时更精确）
mysqlbinlog --start-position=1234 --stop-position=5678 binlog.000001 > part.sql
```

**清理与切换**

```sql
flush binary logs;                                     -- 关闭当前文件，新建一个
purge binary logs to 'binlog.000010';                  -- 删除此文件之前的所有日志
purge binary logs before '2026-10-01 00:00:00';         -- 删除指定时间之前的日志

show variables like 'binlog_expire_logs_seconds';       -- 8.0 自动过期时间，默认 30 天
reset master;                                           -- 清空全部 binlog 并重置编号，慎用
```

- 5.7 用 `expire_logs_days` 按天设置过期，8.0 改为 `binlog_expire_logs_seconds` 按秒，默认 2592000（30 天）。
- 主从环境下不要手工 purge 还没被从库消费的日志，否则从库会报错中断。
- `reset master` 会清空所有 binlog，等于放弃所有基于 binlog 的恢复能力，只能在没有复制、且已确认备份可用时执行。

#### 16.6 中继日志 relay log

只在从库上存在。从库的 IO 线程把主库 binlog 拉取下来写成 relay log，SQL 线程再重放 relay log 中的事件。

```sql
show variables like 'relay_log%';
show replica status\G        -- 8.0.22+；旧版本为 show slave status\G
```

- 由系统自动管理，正常情况不需要手工干预。
- 复制中断（如主键冲突、表不存在）时，常见处理是 `stop replica;` 排查并修复数据，再 `start replica;`。
- 需要重建复制时用 `reset replica all;` 清空复制配置和 relay log。

#### 16.7 redo log 与 undo log

**redo log（重做日志）**

- 属于 InnoDB 存储引擎，记录「某个数据页做了什么修改」，是物理日志。
- 顺序写、循环使用，容量固定；写满后触发检查点，把脏页刷盘。
- 作用：崩溃恢复时前滚，保证已提交事务不丢失，对应 ACID 的**持久性**。

| 参数 | 作用 |
| --- | --- |
| `innodb_log_file_size` | 单个 redo 日志文件大小，越大写入越平缓，但恢复越慢 |
| `innodb_log_files_in_group` | 日志文件个数 |
| `innodb_flush_log_at_trx_commit` | `1` 每次提交都刷盘（默认，最安全）；`0` 每秒刷盘，可能丢 1 秒事务；`2` 写入系统缓存，每秒刷盘 |

**undo log（回滚日志）**

- 记录修改前的旧值，是逻辑日志，存放在 undo 表空间中。
- 作用：事务回滚时恢复原值，保证**原子性**；同时为 MVCC 提供历史版本，支撑一致性读和隔离性。

**日志与 ACID 的对应关系**

| 特性 | 主要依赖 |
| --- | --- |
| 原子性 Atomicity | undo log |
| 一致性 Consistency | 由原子性、隔离性、约束共同保证 |
| 隔离性 Isolation | 锁 + MVCC（基于 undo log） |
| 持久性 Durability | redo log |

**两阶段提交**：事务提交时，先写 redo log 并置为 `prepare`，再写 binlog，最后把 redo log 置为 `commit`。这样崩溃恢复时能保证 redo log 与 binlog 一致，不会出现「主库有、从库没有」或恢复后多出数据的情况。

#### 16.8 用 binlog 做时间点恢复（PITR）

场景：误删数据、误更新，需要把库恢复到误操作**之前**的那一刻。

思路：先恢复最近一次全量备份，再用 binlog 重放备份之后到误操作之前的变更。

**步骤 1：准备全量备份，并记录位点**

```bash
mysqldump -uroot -p --single-transaction --routines --triggers \
          --source-data=2 --databases shop > full.sql
```

- `--source-data=2`（8.0.26 之前叫 `--master-data=2`）会把当时的 binlog 文件名和位点以注释形式写进备份文件，恢复时据此确定重放起点。
- 备份期间用 `--single-transaction` 保证快照一致，不锁表。

**步骤 2：故障后先保住现场**

```bash
# 立即把当前 binlog 备份出来，防止被轮转或 purge 掉
cp /var/lib/mysql/binlog.000007 /backup/binlog.000007.bak
```

```sql
flush binary logs;    -- 让后续写入进入新文件，旧文件更安全
```

**步骤 3：在测试库上恢复到误操作前**

```bash
# 1) 先还原全量备份
mysql -uroot -p shop < full.sql

# 2) 从备份位点重放到误操作前一刻
mysqlbinlog --start-position=<备份文件里的位点> \
            --stop-datetime="2026-10-24 10:29:59" \
            binlog.000007 > inc.sql

# 3) 应用增量
mysql -uroot -p shop < inc.sql
```

**注意事项**

- `--stop-datetime` 要卡在误操作语句**执行之前**，通常比误操作时间早 1~2 秒，宁少勿多。
- 恢复过程中不能有新的写入，否则数据会再次错位；必要时先停业务或锁库。
- binlog 必须完整保留；如果 binlog 丢失，只能恢复到最近一次全量备份。
- 恢复前先在测试实例上验证，确认无误后再操作正式库。
- `ROW` 格式下 `mysqlbinlog` 输出的是行变更，需要 `--base64-output=DECODE-ROWS -v` 才能看懂。

#### 16.9 日志相关的常用查询

```sql
-- 所有日志相关的系统变量
show variables like '%log%';

-- 日志文件位置
select @@datadir;
select @@log_error;
show variables like 'slow_query_log_file';

-- 当前 InnoDB 状态（含日志、锁、事务信息）
show engine innodb status\G

-- 当前事务与锁等待
select * from information_schema.innodb_trx;
select * from performance_schema.data_locks;
```

> `show engine innodb status\G` 是排查锁等待、长事务、redo 使用率的常用入口，输出里的 `TRANSACTIONS`、`LOG` 两段信息量最大。

---

### 17. 常用命令速查

#### 17.1 库与表

| 目的 | 命令 |
| --- | --- |
| 查看所有库 | `show databases;` |
| 进入某个库 | `use 库名;` |
| 查看当前库 | `select database();` |
| 查看库里的表 | `show tables;` |
| 查看表结构 | `desc 表名;` |
| 查看建表语句 | `show create table 表名\G` |
| 查看表索引 | `show index from 表名;` |
| 查看在建表时的约束 | `select * from information_schema.TABLE_CONSTRAINTS where TABLE_NAME='表名';` |

#### 17.2 变量、连接与状态

| 目的 | 命令 |
| --- | --- |
| 查看系统变量 | `show variables like 'xxx%';` |
| 查看当前连接 | `show processlist;` |
| 查看 InnoDB 状态 | `show engine innodb status\G` |
| 查看当前用户 | `select user();` |
| 退出 | `exit;` 或 `quit;` |

#### 17.3 日志

| 目的 | 命令 |
| --- | --- |
| 查看 binlog 列表 | `show binary logs;` |
| 刷新日志 | `flush logs;` / `flush binary logs;` |
| 查看 binlog 内容 | `show binlog events in 'binlog.000001' limit 10;` |
| 清理 binlog | `purge binary logs to 'binlog.000010';` |
