<!-- 读取时机：写或改注释的示例时；读完能回答：完整案例：board.cpp；预算：一次只开这一份（125 行），不自动串联。 -->
# 完整案例：`board.cpp`

本案例把当前井字棋工程的 `board.cpp` 逐字作为注释规范基准；规则正文以 `../01-comment-rules.md` 与 `../02-style.md` 为准。

## `board.cpp`

```cpp
/// @file board.cpp
///
/// @brief 实现棋盘类的成员函数。

#include "board.h"

#include <algorithm>
#include <array>
#include <cstddef>
#include <format>
#include <stdexcept>

#include "position.h"
#include "square.h"

namespace tictactoe {

namespace {

/// 井字棋的获胜线：三行、三列和两条对角线。
constexpr std::array<std::array<std::size_t, 3>, 8> kWinningLines{{
        {0, 1, 2},  // 行 0
        {3, 4, 5},  // 行 1
        {6, 7, 8},  // 行 2
        {0, 3, 6},  // 列 0
        {1, 4, 7},  // 列 1
        {2, 5, 8},  // 列 2
        {0, 4, 8},  // 主对角线
        {2, 4, 6},  // 副对角线
}};

}  // namespace

bool Board::IsInRange(const Position& position) noexcept {
    return (0 <= position.row && position.row < static_cast<int>(kRowCount)) &&
           (0 <= position.column && position.column < static_cast<int>(kColumnCount));
}

void Board::CheckInRange(const Position& position) {
    if (!IsInRange(position)) {
        throw std::out_of_range{
                std::format("Board::CheckInRange: position {} is out of range for a tic-tac-toe board", position)};
    }
}

SquareValue Board::GetSquareValue(const Position& position) const {
    CheckInRange(position);

    const Square& square = squares_[ToIndex(position)];
    return square.GetValue();
}

void Board::SetSquareValue(const Position& position, SquareValue value) {
    CheckInRange(position);

    Square& square = squares_[ToIndex(position)];
    square.SetValue(value);
}

bool Board::IsSquareEmpty(const Position& position) const {
    CheckInRange(position);

    const Square& square = squares_[ToIndex(position)];
    return square.IsEmpty();
}

bool Board::IsFull() const {
    for (const Square& square : squares_) {
        if (square.IsEmpty()) {
            return false;
        }
    }

    return true;
}

bool Board::HasLine(SquareValue value) const {
    if (value == SquareValue::kEmpty) {
        return false;
    }

    const auto matches_value = [this, value](std::size_t square_index) {
        return squares_[square_index].GetValue() == value;
    };
    for (const auto& line : kWinningLines) {
        if (std::ranges::all_of(line, matches_value)) {
            return true;
        }
    }

    return false;
}

void Board::ClearSquare(const Position& position) {
    CheckInRange(position);

    Square& square = squares_[ToIndex(position)];
    square.SetValue(SquareValue::kEmpty);
}

void Board::Clear() {
    for (auto& square : squares_) {
        square.SetValue(SquareValue::kEmpty);
    }
}

constexpr std::size_t Board::ToIndex(const Position& position) {
    return static_cast<std::size_t>(position.row) * kColumnCount + static_cast<std::size_t>(position.column);
}

}  // namespace tictactoe
```

规则落点：

- 文件头与 `board.h` 同形：`@file`、空注释行、概括式 `@brief`；`@brief` 写「实现棋盘类的成员函数。」。
- `kWinningLines` 在声明上一行用 `///` 写「井字棋的获胜线：三行、三列和两条对角线。」；表项行尾用 `// 行 0`、`// 主对角线` 等标出，不在每项上重复类型、尺寸或检查方式。
- 成员函数定义处不写 `///`；契约已在 `board.h` 写清，实现体只写空行阶段注释。
