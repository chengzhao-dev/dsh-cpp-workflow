<!-- 读取时机：写或改注释的示例时；读完能回答：完整案例：position.h；预算：一次只开这一份（74 行），不自动串联。 -->
# 完整案例：position.h

本案例把当前井字棋工程的 `position.h` 逐字作为注释规范基准；规则正文以 `../01-comment-rules.md` 与 `../02-style.md` 为准。

## position.h

```cpp
/// @file position.h
///
/// @brief 行列坐标类型定义。

#pragma once

#include <format>

namespace tictactoe {

/// @brief 行列坐标结构体。
///
/// 表示井字棋棋盘上的行列坐标。
struct Position {
    /// 行号：默认值为 0。
    int row{0};

    /// 列号：默认值为 0。
    int column{0};

    /// 相等运算符。
    ///
    /// @param other 另一个行列坐标。
    ///
    /// @return 当两个坐标的行号和列号都相同时返回 true，否则返回 false。
    bool operator==(const Position& other) const = default;
};

}  // namespace tictactoe

/// @brief tictactoe::Position 的格式化器特化。
///
/// 本格式化器使用格式字符串 `({}, {})`，把行列坐标格式化为 `(行号, 列号)`。
template <>
struct std::formatter<tictactoe::Position> {
    /// 解析格式说明，只接受空格式说明。
    ///
    /// @param context 格式解析上下文：`begin()` 指向待解析格式说明的起点，`end()` 指向格式说明范围的末尾。
    ///
    /// @return 指向已解析格式说明范围末尾之后的迭代器。
    ///
    /// @throws std::format_error 当格式说明非空时抛出该异常。
    constexpr auto parse(std::format_parse_context& context) {
        if (context.begin() != context.end() && *context.begin() != '}') {
            throw std::format_error{"Position: format specifier is not supported, use {} instead"};
        }
        return context.begin();
    }

    /// 格式化行列坐标，并写入输出缓冲区。
    ///
    /// @param position 待格式化的行列坐标。
    /// @param context 格式化上下文：`out()` 返回指向输出缓冲区的迭代器。
    ///
    /// @return 指向输出范围末尾之后的迭代器。
    template <typename FormatContext>
    auto format(const tictactoe::Position& position, FormatContext& context) const {
        return std::format_to(context.out(), "({}, {})", position.row, position.column);
    }
};
```

规则落点：

- 类型注释以 `@brief` 写职责；需要时再加一句用途，不展开成员组成、0 基准或默认值。
- `parse` 与 `format` 各写函数契约；函数摘要不写参数名，`format` 摘要只写格式化动作与写入输出缓冲区。
- 注释统一用「格式说明」，不写带「符」的旧说法；「特化」只用于类型的 `@brief`。
