<!-- 读取时机：写或改注释的示例时；读完能回答：正反例：实现注释；预算：一次只开这一份（125 行），不自动串联。 -->
# 正反例：实现注释

实现注释只写本层为什么停在这里；声明注释、文件头与配置注释见 `references/comments/examples/` 里的 `04-declaration-file.md`、`01-declaration-class.md` 等案例。

**差**：

```cpp
// 遍历所有空格
for (const auto& position : empty_squares) {
    // 尝试落子
    const bool wins = game.PreviewWin(position, state) == WinPreviewResult::kWouldWin;
    // 如果能赢
    if (wins) {
        // 返回这次落子的位置
        return position;
    }
}
```

每行都在复述代码。

**好**：

```cpp
PlaceResult Game::Place(Move move) {
    // 先判终局，再判玩家与方格：失败结果的优先级由此决定。
    if (!IsInProgress()) {
        return PlaceResult::kFinishedGame;
    }

    if (current_player_ != move.player) {
        return PlaceResult::kInvalidPlayer;
    }

    const SquareValue target_value = board_.GetSquareValue(move.position);
    if (target_value != SquareValue::kEmpty) {
        return PlaceResult::kOccupiedSquare;
    }

    // 写入棋盘并记录这一步，然后轮到对方。
    board_.SetSquareValue(move.position, PlayerToSquareValue(move.player));
    history_.push_back(move);
    current_player_ = PlayerToOpponent(current_player_);
    return PlaceResult::kPlaced;
}
```

每一条拒绝各写一条独立 `if`；普通拒绝分支的结果由 `return` 表达，不再写与 `if` 同义的「检查…是否…」；值域白名单的合法值写在 `case` 上，不在注释里写允许范围。只有失败结果的优先级需要说明时，在第一条 `if` 上方写一句总起；没有真实防御分支时不硬加。局部值由上一行赋值取出、赋值与上一个阶段之间又有空行时，注释写在赋值那一行上方，说明赋值与紧随其后的分支这整块，`if` 上不再重复。`//` 里的枚举值不包反引号。分支的完整规则见 `references/comments/01-comment-rules.md` 的「实现」节。

**好（多条件）**：

```cpp
std::array<SquareValue, 3> values{};
for (std::size_t i = 0; i < line.size(); ++i) {
    values[i] = board_.GetSquareValue(line[i]);
}
// 先确认第一个方格有值，再核对三个方格的取值是否相同。
if (values[0] != SquareValue::kEmpty && values[0] == values[1] && values[1] == values[2]) {
    return values[0] == SquareValue::kX ? GameResult::kXWin : GameResult::kOWin;
}
```

多条件判断按代码的判定顺序写：先确认的条件在前，后核对的在后；结果由分支里的 `return` 表达，不在注释里重复。三个同类取值存进 `values` 数组并按下标读取，不写 `value0`、`value1`、`value2`。

**好（成功路径）**：

```cpp
// 写入棋盘并记录这一步，然后轮到对方。
board_.SetSquareValue(move.position, target_square_value);
history_.push_back(move);
current_player_ = PlayerToOpponent(current_player_);
return PlaceResult::kPlaced;
```

成功路径有多步状态更新时，用一句阶段注释概括整段；不在每一步上方逐行解释 `push_back` 与赋值。

**好（逐条对应）**：

```cpp
void Console::EnterAlternateScreen() {
    output_ << "\033[?1049h";  // 进入备用屏幕。
    output_ << "\033[?25l";    // 隐藏光标。
    output_.flush();
}

void Console::ExitAlternateScreen() {
    // 先恢复光标再退出，避免退出后短暂看不到光标。
    output_ << "\033[?25h";    // 恢复光标。
    output_ << "\033[?1049l";  // 退出备用屏幕。
    output_.flush();
}
```

几条语句各写一件读者要分别知道的事时，事实落在对应语句的行尾；整段共有的次序或防护理由仍只在段首写一句。两段的区别在事实的数量：上一段的赋值与 `push_back` 是同一件事的步骤，共写一句；这里每条序列做的是不同的事，才逐条写在行尾。

## 从函数体注释到函数头注释

函数体里的普通「检查…是否…」不再写；值域白名单不在注释里重复允许范围。如果这句话确实是函数头的契约，把条件写成声明注释的「主体是否状态」和 `@return`，实现里只留 `return`、`throw` 或赋值。

## 只在 .cpp 出现的函数

```cpp
/// 从输入流读一行。
///
/// @param input 输入流。
/// @return 读到的行；输入结束为空。
std::optional<std::string> GetLine(std::istream& input) {
    std::string line;
    return std::getline(input, line) ? std::optional{line} : std::nullopt;
}
```

头文件里已经声明的函数，定义处默认不再写 `///`，契约留在声明处；确需补实现细节时只写 detailed 正文，不写 `@brief`，也不重复 `@param`、`@return`。头文件没有文档时，可以在定义前写 `@brief` 与完整契约。只在 `.cpp` 出现、且有参数或返回值的函数，定义上一行写完整契约。

## 简单访问器不写注释

```cpp
SquareValue Square::GetValue() const { return value_; }

void Square::SetValue(SquareValue value) { value_ = value; }

bool Square::IsEmpty() const { return value_ == SquareValue::kEmpty; }
```

`square.cpp` 里这三个成员函数只返回或写入成员，契约已在 `square.h` 写清，定义处不再写 `///`；实现注释只在有本层理由时写。
