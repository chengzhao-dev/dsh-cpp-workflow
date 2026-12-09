<!-- 读取时机：查语言细节时；读完能回答：整型角色的通用约定；预算：一次只开这一份（51 行），不自动串联。 -->
# 整型的角色与选型

| 角色 | 类型 | 理由 |
| --- | --- | --- |
| 不能为负的尺寸、容器长度、`std::array` 长度 | `std::size_t` | 与 STL 和 NTTP 一致 |
| 遍历标准容器的下标 | `std::size_t` | 与 `size()` 同类型，避免混合比较 |
| 坐标等允许表示范围外取值的下标 | `int` | 能表达负值；越界判断交给持有尺寸的类型 |
| 没有上面两种理由的整数 | `int` | 宽度足够，写起来最短 |
| 需要固定布局、序列化或前向声明的 `enum class` 的底层类型 | `std::uint8_t` | 只表达取值集合与布局，不参与算术；普通枚举用默认底层类型，见 `04-enum.md` |

- 协议、文件格式与跨平台布局仍用 `<cstdint>` 的定宽整数（如 `std::int32_t`）；工程内普通代码不必写定宽类型。
- 不用裸 `int` 承担跨平台协议或布局；它的宽度不可预测。
- 不用 `std::uint8_t` / `std::uint16_t` 当业务编号；负值无法表达，整数提升还会制造意外。
- 常量容器长度由有符号整数相乘得到时，操作数都是编译期常量，先相乘再整体转换：

```cpp
inline constexpr int kBatchSize{3};
inline constexpr int kItemsPerBatch{3};
inline constexpr std::size_t kItemCount{
    static_cast<std::size_t>(kBatchSize * kItemsPerBatch)};
std::array<TaskState, kItemCount> items_{};
```

溢出在常量表达式求值时就暴露，不必逐个转换；写成 `static_cast<std::size_t>(kBatchSize) * static_cast<std::size_t>(kItemsPerBatch)` 反而把同一件事拆成两次转换。

- 操作数里只要有一个是运行期值（普通 `int` 变量、参数或读到的数字），就逐个拓宽再乘加；先算后转会把乘加留在 `int` 里，溢出发生在转换之前。不要为了通过检查而关闭它，也不要改业务编号的类型。

```cpp
// 不要：乘加先在 int 里完成，溢出发生在转换之前
return static_cast<std::size_t>(row * column_count + col);

// 要：每个操作数先拓宽，乘加在 std::size_t 里做
return static_cast<std::size_t>(row) * static_cast<std::size_t>(column_count) +
       static_cast<std::size_t>(col);
```

- 编译期常量走整体转换，运行期值逐个拓宽；尺寸很小时两者结果相同，规则约束的是尺寸或坐标来源变化后的行为。有符号 `int` 溢出是未定义行为，拓宽后整个表达式按无符号回绕，行为有定义。
- `std::size_t{row}` 不能替代 `static_cast`：`row` 可能为负且不是常量表达式，花括号初始化会因窄化编译失败。先检查范围，再转换。
- 判断坐标是否落在尺寸范围内时方向相反：把尺寸收成 `int` 再比，不要把坐标拓宽成 `std::size_t`。下界写 `0 <= position.row`，上界写 `position.row < static_cast<int>(kRowCount)`，两个比较都留在 `int` 域；转成无符号后 `-1` 会变成极大的正数，只能靠前面的 `0 <=` 兜住，中间那次转换成了一个看不见的分支。

```cpp
// 要：上下界都在 int 域，坐标不转换
return (0 <= position.row && position.row < static_cast<int>(kRowCount)) &&
       (0 <= position.column && position.column < static_cast<int>(kColumnCount));

// 不要：把坐标拓宽成无符号再比
return 0 <= position.row && static_cast<std::size_t>(position.row) < kRowCount;
```

前提是尺寸放得进 `int`（棋盘边长这类个位到千位的维数都满足）。容器长度可能超过 `INT_MAX` 时不能用这条，改用 `std::cmp_less`。`[]` 前的下标仍要收成 `std::size_t`，那是「已经证明合法之后取值」，见 `09-subscript.md`。
- 工程另开 `bugprone-implicit-widening-of-multiplication-result` 时，先算后转会被这条检查报出；项目模板默认不启用 `bugprone-*`，本规则仍要遵守。
