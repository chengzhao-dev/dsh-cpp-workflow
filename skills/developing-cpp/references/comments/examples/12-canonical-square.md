<!-- 读取时机：写或改注释的示例时；读完能回答：完整案例：square.h 与 square.cpp；预算：一次只开这一份（108 行），不自动串联。 -->
# 完整案例：`square.h` 与 `square.cpp`

本案例把当前井字棋工程的这两个文件逐字作为注释规范基准；规则正文以 `../01-comment-rules.md` 与 `../02-style.md` 为准。

## `square.h`

```cpp
/// @file square.h
///
/// @brief 方格类型定义。

#pragma once

#include <cstdint>

namespace tictactoe {

/// @brief 方格值枚举。
///
/// 枚举有三种取值：空、X 或 O。
enum class SquareValue : std::uint8_t {
    kEmpty, ///< 空
    kX,     ///< X
    kO,     ///< O
};

/// @brief 方格类。
///
/// 井字棋棋盘上的一个方格。
class Square {
public:
    /// 构造函数：用传入的值初始化方格；省略参数时初始化为空方格。
    ///
    /// @param value 方格的初始值。
    explicit Square(SquareValue value = SquareValue::kEmpty);

    /// 获取方格值。
    ///
    /// @return 方格中保存的值。
    [[nodiscard]] SquareValue GetValue() const;

    /// 设置方格值。
    ///
    /// @param value 待设置的方格值。
    void SetValue(SquareValue value);

    /// 判断方格是否为空。
    ///
    /// @return 方格为空时返回 true，否则返回 false。
    [[nodiscard]] bool IsEmpty() const;

private:
    /// 方格值。
    SquareValue value_;
};

}  // namespace tictactoe
```

规则落点：

- 文件头只写 `@file`、空注释行与概括式 `@brief`；`@brief` 不逐项列 `SquareValue`、`Square`，类型组成由下面的声明自己说明。
- `SquareValue`：`@brief` 一句「方格值枚举。」，空行后写「枚举有三种取值：空、X 或 O。」；三种取值用行尾 `///<` 逐项标出「空」「X」「O」，概括句与行尾短句并存，不逐项重复；同一枚举全写或全不写。
- `Square`：`@brief` 一句「方格类。」，空行后写「井字棋棋盘上的一个方格。」；类注释不列成员。
- 构造函数：一行「构造函数：用传入的值初始化方格；省略参数时初始化为空方格。」，并补 `@param value 方格的初始值。`；默认值写在摘要，`@param` 只说明参数含义；也可把默认值写在 `@param`，只写一处；不在成员上写初始化器。
- `GetValue`、`SetValue`、`IsEmpty`：首句分别是「获取方格值。」「设置方格值。」「判断方格是否为空。」；`GetValue` 的 `@return` 写「方格中保存的值。」，setter 只写 `@param`；布尔查询用「判断」或「查询」加「是否」，不用「检查」「校验」「验证」。
- 私有成员：`/// 方格值。` 紧贴声明上一行；默认值由默认实参 `SquareValue::kEmpty` 表达；摘要已写省略参数的结果，不在成员注释里重复，也不在成员上再写初始化器。

## `square.cpp`

```cpp
/// @file square.cpp
///
/// @brief 实现方格类的成员函数。

#include "square.h"

namespace tictactoe {

Square::Square(SquareValue value) : value_{value} {}

SquareValue Square::GetValue() const {
    return value_;
}

void Square::SetValue(SquareValue value) {
    value_ = value;
}

bool Square::IsEmpty() const {
    return value_ == SquareValue::kEmpty;
}

}  // namespace tictactoe
```

规则落点：

- 文件头与 `square.h` 同形：`@file`、空注释行、概括式 `@brief`；`@brief` 写「实现方格类的成员函数。」，不写具体类名。
- 只包含配对头 `"square.h"`；构造函数与三个成员函数定义按 `square.h` 的声明顺序排列。
- 定义处不写 `///`；`GetValue`、`SetValue`、`IsEmpty` 的契约已在头文件写清，实现体没有再写注释。

## 可选写法

- 简单类只写类注释、把默认状态写进类注释末段，见 `01-declaration-class.md`。
- 枚举项也可以整枚举全不写 `///<`，取舍见 `../01-comment-rules.md` 的枚举项一段。
- 实现文件文件头可省略空注释行写成两行，见 `02-style.md` 的文件头规则。
- 本案例只是选择其中一种写法，不否定这些变体；同一项目内保持一致。
