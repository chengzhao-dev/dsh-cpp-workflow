<!-- 读取时机：写或改注释的示例时；读完能回答：完整案例：position.h；预算：一次只开这一份（81 行），不自动串联。 -->
# 完整案例：position.h

本案例把当前井字棋工程的 `position.h` 逐字作为注释规范基准；规则正文以 `../01-comment-rules.md` 与 `../02-style.md` 为准。

## position.h

```cpp
/**
 *  @file position.h
 *
 *  @brief `Position` 类型定义。
 *
 *  本文件定义 `Position` 及其 `std::formatter` 特化。
 */

#pragma once

#include <format>

namespace tictactoe {

/**
 *  @brief 棋盘上的行列坐标。
 */
struct Position {
    int row{0};
    int column{0};

    bool operator==(const Position& other) const = default;
};

}  // namespace tictactoe

/**
 *  @brief `Position` 的 `std::formatter` 特化。
 *
 *  将坐标格式化为 `(行号, 列号)`。
 */
template <>
struct std::formatter<tictactoe::Position> {
    /**
     *  解析格式说明，只接受空格式说明。
     *
     *  @param context 格式说明的解析上下文，`begin()` 和 `end()` 分别指向开头和尾后位置。
     *
     *  @return 已解析格式说明的尾后迭代器。
     *
     *  @throws std::format_error 格式说明非空时抛出。使用字面量格式串时会在编译期报错；
     *  使用运行期格式串时则会在格式化时抛出。
     */
    constexpr auto parse(std::format_parse_context& context) {
        if (context.begin() != context.end() && *context.begin() != '}') {
            throw std::format_error{"Position: format specifier is not supported, use {} instead"};
        }
        return context.begin();
    }

    /**
     *  把坐标格式化后写入输出缓冲区。
     *
     *  @param position 待格式化的坐标。
     *  @param context 本次格式化的上下文，其 `out()` 返回输出迭代器。
     *
     *  @return 已写入输出的尾后迭代器。
     */
    template <typename FormatContext>
    auto format(const tictactoe::Position& position, FormatContext& context) const {
        return std::format_to(context.out(), "({}, {})", position.row, position.column);
    }
};
```

规则落点：

- 文件头用类型定义句 `@brief`「`Position` 类型定义。」，空行后另起一段用「本文件定义…」说明组成；类型职责仍写在 `Position` 上，文件头不复述。
- `Position` 的职责已由类型名和成员声明说明，类型注释只写 `@brief 棋盘上的行列坐标。`；行号、列号由成员初始化器给出，相等比较由函数签名自明，不再逐项注释。
- `std::formatter` 特化的 `@brief` 写「`Position` 的 `std::formatter` 特化。」，空行后用一句说明输出形态「将坐标格式化为 `(行号, 列号)`。」。
- `parse` 与 `format` 按普通函数写契约，不写 `@brief`，摘要也不写参数名。`parse` 的 `@param context` 说明 `begin()` 和 `end()` 各自指向哪里，`@return` 写「已解析格式说明的尾后迭代器。」；`@throws std::format_error` 同时说明字面量格式串在编译期报错、运行期格式串在格式化时抛出。
- `format` 第一句写「把坐标格式化后写入输出缓冲区。」；`@param position` 写「待格式化的坐标。」，`@param context` 写「本次格式化的上下文，其 `out()` 返回输出迭代器。」，`@return` 写「已写入输出的尾后迭代器。」。
- `format` 的模板参数类型已由签名和 `@param context` 说明，不另写 `@tparam`；模板参数确有额外约束或语义时再写。
- 本案例采用项目选定的 `/** ... */` 块注释；同一函数只有一段契约时不写 `@brief`，块内每行以 ` * ` 对齐。注释符号由设置决定，`///` 的写法相同。
