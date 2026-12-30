<!-- 读取时机：写或改注释的示例时；读完能回答：完整案例：board.h；预算：一次只开这一份（136 行），不自动串联。 -->
# 完整案例：board.h

本案例把当前井字棋工程的 `board.h` 逐字作为注释规范基准；规则正文以 `../01-comment-rules.md` 与 `../02-style.md` 为准。

## `board.h`

```cpp
/// @file board.h
///
/// @brief 定义棋盘。

#pragma once

#include <array>
#include <cstddef>

#include "position.h"
#include "square.h"

namespace tictactoe {

/// @brief 棋盘类。
///
/// 一个棋盘对象保存九个方格，按三行三列排列。每个方格用行列坐标定位：
/// 行号范围 `[0, kRowCount)`，列号范围 `[0, kColumnCount)`。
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
    [[nodiscard]] static bool IsInBounds(const Position& position) noexcept;

    /// 校验坐标是否在棋盘范围内，越界时抛出异常。
    ///
    /// @param position 待校验的坐标。
    ///
    /// @throws std::out_of_range 当坐标不在棋盘范围内时抛出。
    static void CheckInBounds(const Position& position);

    /// 初始化为空棋盘。
    Board() = default;

    /// 获取棋盘上指定坐标处的方格值。
    ///
    /// @param position 待读取的坐标。
    ///
    /// @return 该方格保存的方格值。
    ///
    /// @throws std::out_of_range 坐标不在棋盘范围内时抛出该异常。
    [[nodiscard]] SquareValue GetSquareValue(const Position& position) const;

    /// 设置棋盘上指定坐标处的方格值，覆盖当前值。
    ///
    /// @param position 待写入的坐标。
    /// @param value 待写入的方格值。
    ///
    /// @throws std::out_of_range 坐标不在棋盘范围内时抛出该异常。
    ///
    /// @post 其他方格保持不变。
    void SetSquareValue(const Position& position, SquareValue value);

    /// 查询棋盘上指定坐标处的方格是否为空。
    ///
    /// @param position 待查询的坐标。
    ///
    /// @return 方格为空时返回 true，否则返回 false。
    ///
    /// @throws std::out_of_range 坐标不在棋盘范围内时抛出该异常。
    [[nodiscard]] bool IsSquareEmpty(const Position& position) const;

    /// 判断棋盘是否已满。
    ///
    /// @return 九个方格都不为空时返回 true，否则返回 false。
    [[nodiscard]] bool IsBoardFull() const;

    /// 查询棋盘上是否存在一条获胜线，其所有方格都为指定的非空值。
    ///
    /// @param value 待查询的方格值。
    ///
    /// @return 当方格值非空且棋盘上有一行、一列或一条对角线全部为该值时返回 true，否则返回 false。
    [[nodiscard]] bool HasWinningLine(SquareValue value) const;

    /// 清空棋盘上指定坐标处的方格。
    ///
    /// @param position 待清空的坐标。
    ///
    /// @throws std::out_of_range 坐标不在棋盘范围内时抛出该异常。
    ///
    /// @post 其他方格保持不变。
    void ClearSquare(const Position& position);

    /// 清空棋盘。
    ///
    /// @post 九个方格均为空。
    void ClearBoard();

private:
    /// 计算坐标在方格数组中的下标。
    ///
    /// @param position 待计算下标的坐标。
    ///
    /// @return 按行优先顺序得到的下标，取值范围为 `[0, kSquareCount)`。
    ///
    /// @pre 调用方保证坐标在棋盘范围内。
    [[nodiscard]] static constexpr std::size_t PositionToIndex(const Position& position);

    /// 当前保存的方格数组：按行优先排列。
    std::array<Square, kSquareCount> squares_;
};

}  // namespace tictactoe
```

规则落点：

- 文件头只写 `@file`、空注释行与概括式 `@brief`；`@brief` 写「定义棋盘。」。
- 类型注释以 `@brief 棋盘类。` 开头，空行后写「一个棋盘对象保存九个方格，按三行三列排列。每个方格用行列坐标定位：行号范围 `[0, kRowCount)`，列号范围 `[0, kColumnCount)`。」；不写成员清单。
- `IsInBounds` 首句写「查询坐标是否在棋盘范围内。」，`@return` 写「行号和列号都在棋盘范围内时返回 true，否则返回 false。」。
- `CheckInBounds` 首句写「校验坐标是否在棋盘范围内，越界时抛出异常。」；异常类型与具体条件仍写在 `@throws std::out_of_range`。
- 默认构造函数写「初始化为空棋盘。」。
- `GetSquareValue` 首句写「获取棋盘上指定坐标处的方格值。」，`@param` 写「待读取的坐标。」，`@return` 写「该方格保存的方格值。」。
- `SetSquareValue` 首句写「设置棋盘上指定坐标处的方格值，覆盖当前值。」，`@param` 写「待写入的坐标。」与「待写入的方格值。」，`@post` 写「其他方格保持不变。」。
- `IsSquareEmpty` 首句写「查询棋盘上指定坐标处的方格是否为空。」，`@param` 写「待查询的坐标。」，`@return` 写「方格为空时返回 true，否则返回 false。」。
- `IsBoardFull`、`HasWinningLine`、`ClearSquare`、`ClearBoard` 各用一句写职责；`ClearSquare` 的 `@param` 写「待清空的坐标。」，`@post` 写「其他方格保持不变。」；`ClearBoard` 的 `@post` 写「九个方格均为空。」。
- `kRowCount`、`kColumnCount`、`kSquareCount` 只写「行数」「列数」「方格总数」；`PositionToIndex` 写 `@pre` 与下标范围；`squares_` 写「当前保存的方格数组：按行优先排列。」。
