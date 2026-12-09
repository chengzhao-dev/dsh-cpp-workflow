<!-- 读取时机：写或改注释的示例时；读完能回答：正反例：构造函数与析构函数：标签 + 职责；预算：一次只开这一份（35 行），不自动串联。 -->
# 正反例：构造函数与析构函数：标签 + 职责

**差**：

```cpp
/// 构造函数：创建一个空方格。
explicit Square(SquareValue value = SquareValue::kEmpty);
```

「创建」复述了声明，读者仍不知道 `value` 被写到哪里；参数可以是 X 或 O，写成「空方格」也不准确。

**好（一行标签）**：

```cpp
/// 构造函数：用传入的方格值初始化方格；省略参数时初始化为空方格。
///
/// @param value 方格的初始值。
explicit Square(SquareValue value = SquareValue::kEmpty);

/// 析构函数：保证通过接口指针正确删除派生类对象。
virtual ~Base();
```

**好（`@brief` 两行）**：

```cpp
/// @brief 构造函数。
///
/// 用传入的方格值初始化方格；省略参数时初始化为空方格。
///
/// @param value 方格的初始值。
explicit Square(SquareValue value = SquareValue::kEmpty);
```

默认值由默认实参给出；摘要或 `@param` 写一次，另一处不重复。本案例把「省略参数时初始化为空方格」写在摘要，`@param` 只说明参数含义；成员 `value_` 不再写初始化器。标签说明这是哪一类特殊成员，冒号后写构造完成后的状态；两行写法把后置条件放在空行后的段落，`@brief` 行只写成员类别。构造定义在 `square.cpp`，头文件只留声明。本案例的 `Square` 声明与 `square.h` 一致。
