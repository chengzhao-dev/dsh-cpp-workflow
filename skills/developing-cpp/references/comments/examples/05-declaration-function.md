<!-- 读取时机：写或改注释的示例时；读完能回答：正反例：函数声明注释；预算：一次只开这一份（140 行），不自动串联。 -->
# 正反例：函数声明注释

## 第一句：函数做什么

**差**：

```cpp
/// 检查坐标。
/// 坐标越界时抛出 `std::out_of_range`；合法坐标返回该格当前的值。
SquareValue GetSquareValue(const Position& position) const;
```

第一句只写“检查坐标”，没有说读取什么；第二句用抛出条件充当摘要，和 `@throws` 重复，读者仍然不知道正常路径返回什么。

**好**：

```cpp
/// 获取棋盘上指定坐标处的方格值。
///
/// @param position 待读取的坐标。
///
/// @return 该方格保存的方格值。
///
/// @throws std::out_of_range 坐标不在棋盘范围内时抛出该异常。
SquareValue GetSquareValue(const Position& position) const;
```

第一句先回答函数做什么；正常结果由 `@return` 补足，失败方式只写 `@throws`，不在摘要里重复。取值集合已由枚举注释说明时，`@return` 不重复枚举项。

**好**（返回值是一个范围，前置条件用 `@pre`）：

```cpp
/// 计算坐标在方格数组中的下标。
///
/// @param position 待计算的坐标。
///
/// @return 按行优先顺序计算的下标，取值范围为 `[0, kSquareCount)`。
///
/// @pre 调用方保证坐标在棋盘内。
[[nodiscard]] static constexpr std::size_t ToIndex(const Position& position);
```

`@param` → `@return` → `@pre` 只是本工作流的可读性顺序；Doxygen 不规定也不校验标签组先后，`checking-comments.mjs` 只检查组内空行。范围用「取值范围为 `[起, 止)`」，不写「取值为 0 至 …」。

**差**（比较函数却先写“比较”）：

```cpp
/// 比较两个坐标。
bool operator==(const Position& other) const = default;
```

**好**：

```cpp
/// 判断两个坐标是否相等。
///
/// @param other 待判断的坐标。
///
/// @return 当两个坐标的行号与列号都相同时返回 true，否则返回 false。
bool operator==(const Position& other) const = default;
```

布尔查询的第一句写「主体是否状态」，也可以在句首加「查询」或「判断」，写成「查询主体是否状态」「判断主体是否状态」；「查询」「判断」都只读取状态、不产生诊断，句中有「是否」，句首不用「检查」「校验」「验证」，让读者先看到被判断的条件；`operator==` 也写「判断…是否相等」，不写「相等运算符：」这类标签，成立条件直接写进 `@return`，不另写第二句。

函数注释默认不写 `@brief`：在本项目的注释规则里，单行 `///` 的第一段直接写动作、正常结果或查询条件；`@brief` 用于文件头、类型注释，以及多行 `///` 或 `/** ... */` 块注释需要把摘要与详细说明分开时的函数。同一实体只写一份 brief。

## 函数契约

**差**：

```cpp
/// 尝试执行一次落子。
///
/// @param move 落子。
///
/// @returns 落子执行成功返回 kPlaced，失败返回 kOccupiedSquare。
[[nodiscard]] PlaceResult TryPlace(Move move);
```

`@param move 落子` 是把参数名翻译成中文，没有信息；`@returns` 与 `@return` 同义，本契约统一写 `@return`；没有说被拒绝的条件，调用方只能读实现。

**差**（多值却只写一个 `@return`）：

```cpp
/// 执行一次落子。
///
/// 依次检查对局状态、玩家与目标方格；全部通过才写入棋盘、记录历史并轮换玩家。
///
/// @param move 要执行的落子。
///
/// @return 落子成功返回 `kPlaced`；其余值表示没有写入，原因见 `PlaceResult`。
///
/// @throws std::out_of_range 对局进行中且行或列超出棋盘时抛出。
[[nodiscard]] PlaceResult Place(Move move);
```

返回值不止一个时，不要只写一个 `@return`；按 `@retval` 每值一行，成功在前：

```cpp
/// 执行一次落子。
///
/// 依次检查对局状态、玩家与目标方格；全部通过才写入棋盘、
/// 记录历史并轮换玩家。任一检查不通过时对局不变。
///
/// @param move 要执行的落子。
///
/// @retval kPlaced 成功：落子玩家是当前玩家，值已写入方格
/// @retval kInvalidPlayer 失败：落子玩家不是当前玩家，没有写入
/// @retval kFinishedGame 失败：对局已经结束，没有写入
/// @retval kOccupiedSquare 失败：目标方格已有值，没有写入
///
/// @throws std::out_of_range 对局进行中且行或列超出棋盘时抛出。
[[nodiscard]] PlaceResult Place(Move move);
```

第一句必须说清这个函数做什么；如果一句只覆盖其中一次检查，补上动作再作简要描述。`@return` 写返回值，不写「对局不变」这种后置条件本身；多种结果时按 `@retval` 写清每种结果何时返回，说法与枚举项的行尾注释一致即可。布尔查询把条件映射成 true/false；失败结果写清没有写入与原因，不重复类型注释已经交代的共同后果。

第一段不写参数名，像「把 value 写到 position 对应的方格上」这种句子把签名里的名字搬进摘要，离开签名就读不懂；改成「把指定值写到指定坐标的方格上」，名字留给 `@param`。`@param` 里的参数名是绑定声明；枚举值只在 `@return` 里加反引号，`@param` 说明照常写 `kX`、`kO`。

## 用词：先找名词

**差**：

```cpp
/// 获取已经下过的每一次落子。
[[nodiscard]] std::span<const Move> GetHistory() const;
```

**好**：

```cpp
/// 获取落子历史。
///
/// 视图引用本对象；对象销毁或历史变化后，重新获取。
///
/// @return 历史的只读视图，按发生顺序排列。
[[nodiscard]] std::span<const Move> GetHistory() const;
```

领域里已经有名词（历史、棋盘、落子）时直接用它，不把集合摊成「已经下过的每一次…」这类短语：后者更长，读者还要自己把它归纳成「历史」。用词规则见 `references/comments/glossary/01-comment-terms.md`。
