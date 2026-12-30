<!-- 读取时机：写或改注释的示例时；读完能回答：完整案例：player.h；预算：一次只开这一份（90 行），不自动串联。 -->
# 完整案例：player.h

本案例按最终确定的 `position.h` 的注释写法，展示 `player.h` 的完整注释示例；本案例选用 `///`，规则正文以 `../01-comment-rules.md` 与 `../02-style.md` 为准。

## `player.h`

```cpp
/// @file player.h
///
/// @brief 定义玩家与玩家换算函数。

#pragma once

#include <cstdint>
#include <format>

#include "square.h"

namespace tictactoe {

/// @brief 玩家枚举。
enum class Player : std::uint8_t {
    kX, ///< X 玩家
    kO, ///< O 玩家
};

/// 返回指定玩家的对手。
///
/// @param player 指定玩家。
///
/// @return 与指定玩家对局的另一名玩家。
[[nodiscard]] constexpr Player PlayerToOpponent(Player player) {
    return player == Player::kX ? Player::kO : Player::kX;
}

/// 把玩家换算成方格值。
///
/// @param player 待换算的玩家。
///
/// @return 玩家对应的方格值。
[[nodiscard]] constexpr SquareValue PlayerToSquareValue(Player player) {
    return player == Player::kX ? SquareValue::kX : SquareValue::kO;
}

}  // namespace tictactoe

/// @brief `Player` 的 `std::formatter` 特化。
///
/// 将玩家格式化为 `X` 或 `O`。
template <>
struct std::formatter<tictactoe::Player> {
    /// 解析格式说明，只接受空格式说明。
    ///
    /// @param context 格式说明的解析上下文，`begin()` 和 `end()` 分别指向开头和尾后位置。
    ///
    /// @return 已解析格式说明的尾后迭代器。
    ///
    /// @throws std::format_error 格式说明非空时抛出。使用字面量格式串时会在编译期报错；
    /// 使用运行期格式串时则会在格式化时抛出。
    constexpr auto parse(std::format_parse_context& context) {
        if (context.begin() != context.end() && *context.begin() != '}') {
            throw std::format_error{"Player: format specifier is not supported, use {} instead"};
        }
        return context.begin();
    }

    /// 把玩家格式化后写入输出缓冲区。
    ///
    /// @param player 待格式化的玩家。
    /// @param context 本次格式化的上下文，其 `out()` 返回输出迭代器。
    ///
    /// @return 已写入输出的尾后迭代器。
    template <typename FormatContext>
    auto format(tictactoe::Player player, FormatContext& context) const {
        return std::format_to(context.out(), "{}", player == tictactoe::Player::kX ? "X" : "O");
    }
};
```

规则落点：

- 文件头只写 `@file`、空注释行与概括式 `@brief`；`@brief` 写「定义玩家与玩家换算函数。」，概括枚举与两个换算函数。
- 玩家枚举：`@brief` 写「玩家枚举。」；取值行尾用 `///<` 写「X 玩家」「O 玩家」；同一枚举全写，不另列取值清单。
- `PlayerToOpponent` 首句写「返回指定玩家的对手。」；`@param` 写「指定玩家。」；`@return` 写「与指定玩家对局的另一名玩家。」；不写 `@brief`，不重复实现里的条件表达式。
- `PlayerToSquareValue` 首句写「把玩家换算成方格值。」；`@param` 写「待换算的玩家。」；`@return` 写「玩家对应的方格值。」；用「换算」，不写「转换」。
- `std::formatter` 特化的 `@brief` 写「`Player` 的 `std::formatter` 特化。」，空行后用一句说明输出形态「将玩家格式化为 `X` 或 `O`。」。
- `parse` 与 `format` 按普通函数写契约，不写 `@brief`，摘要也不写参数名。`parse` 的 `@param context` 说明 `begin()` 和 `end()` 各自指向哪里，`@return` 写「已解析格式说明的尾后迭代器。」；`@throws std::format_error` 同时说明字面量格式串在编译期报错、运行期格式串在格式化时抛出。
- `format` 第一句写「把玩家格式化后写入输出缓冲区。」；`@param player` 写「待格式化的玩家。」，`@param context` 写「本次格式化的上下文，其 `out()` 返回输出迭代器。」，`@return` 写「已写入输出的尾后迭代器。」。
- `format` 的模板参数类型已由签名和 `@param context` 说明，不另写 `@tparam`；模板参数确有额外约束或语义时再写。
- 两个换算函数与格式化器的函数体直接写在头文件里，函数体只有 `return`，定义处不再重复注释。
