<!-- 读取时机：写或改注释的示例时；读完能回答：完整案例：board.h；预算：一次只开这一份（127 行），不自动串联。 -->
# 完整案例：`board.h`

本案例把当前井字棋工程的 `board.h` 逐字作为注释规范基准；规则正文以 `../01-comment-rules.md` 与 `../02-style.md` 为准。

## `board.h`

```cpp
/// @file board.h
///
/// @brief 棋盘类型定义。

#pragma once

#include <array>
#include <cstddef>

#include "position.h"
#include "square.h"

namespace tictactoe {

/// @brief 棋盘类。
///
/// 棋盘由九个方格组成，按三行三列排列。
///
/// 每个方格用行列坐标定位：
///   - 行号范围：`[0, kRowCount)`
///   - 列号范围：`[0, kColumnCount)`
class Board {
public:
    /// 行数。
    static constexpr std::size_t kRowCount{3};

    /// 列数。
    static constexpr std::size_t kColumnCount{kRowCount};

    /// 方格总数。
    static constexpr std::size_t kSquareCount{kRowCount * kColumnCount};

    /// 查询坐标是否在棋盘范围内。
    ///
    /// @param position 待查询的坐标。
    ///
    /// @return 行号和列号都在棋盘范围内时返回 true，否则返回 false。
    [[nodiscard]] static bool IsInRange(const Position& position) noexcept;

    /// 校验坐标是否在棋盘范围内。
    ///
    /// @param position 待校验的坐标。
    ///
    /// @throws std::out_of_range 坐标不在棋盘范围内时抛出该异常。
    static void CheckInRange(const Position& position);

    /// 默认构造函数：初始化为空棋盘。
    Board() = default;

    /// 获取指定坐标上的方格值。
    ///
    /// @param position 待读取的方格坐标。
    ///
    /// @return 方格中保存的值。
    ///
    /// @throws std::out_of_range 坐标不在棋盘范围内时抛出该异常。
    [[nodiscard]] SquareValue GetSquareValue(const Position& position) const;

    /// 将方格值写入指定坐标上的方格。
    ///
    /// @param position 待写入的方格坐标。
    /// @param value 待写入的方格值。
    ///
    /// @throws std::out_of_range 坐标不在棋盘范围内时抛出该异常。
    void SetSquareValue(const Position& position, SquareValue value);

    /// 查询指定坐标上的方格是否为空。
    ///
    /// @param position 待查询的方格坐标。
    ///
    /// @return 方格为空时返回 true，否则返回 false。
    ///
    /// @throws std::out_of_range 坐标不在棋盘范围内时抛出该异常。
    [[nodiscard]] bool IsSquareEmpty(const Position& position) const;

    /// 查询棋盘是否已满。
    ///
    /// @return 棋盘已满时返回 true，否则返回 false。
    [[nodiscard]] bool IsFull() const;

    /// 查询棋盘上是否存在一条获胜线，其所有方格都为指定的非空值。
    ///
    /// @param value 待查询的方格值。
    ///
    /// @return 当方格值非空，且棋盘上有一行、一列或一条对角线全部为该值时，返回 true。
    /// 否则返回 false。
    [[nodiscard]] bool HasLine(SquareValue value) const;

    /// 清空指定坐标上的方格，其他方格保持不变。
    ///
    /// @param position 待清空的方格坐标。
    ///
    /// @throws std::out_of_range 坐标不在棋盘范围内时抛出该异常。
    void ClearSquare(const Position& position);

    /// 清空棋盘，把所有方格设为空。
    void Clear();

private:
    /// 计算坐标在方格数组中的下标。
    ///
    /// @param position 待计算下标的坐标。
    ///
    /// @return 按行优先顺序得到的下标，取值范围为 `[0, kSquareCount)`。
    ///
    /// @pre 调用方保证坐标在棋盘范围内。
    [[nodiscard]] static constexpr std::size_t ToIndex(const Position& position);

    /// 方格数组：按行优先排列。
    std::array<Square, kSquareCount> squares_;
};

}  // namespace tictactoe
```

规则落点：

- 类型注释以 `@brief 棋盘类。` 开头，空行后写「棋盘由九个方格组成，按三行三列排列。」；需要时再列行号、列号范围，不写成员清单。
- `CheckInRange` 的第一句只写「校验坐标是否在棋盘范围内。」；越界条件只写 `@throws std::out_of_range`，不在第一句重复。
- `kRowCount`、`kColumnCount`、`kSquareCount` 只写「行数」「列数」「方格总数」；`squares_` 写「方格数组：按行优先排列。」。
