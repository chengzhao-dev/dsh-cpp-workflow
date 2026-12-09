<!-- 读取时机：查语言细节时；读完能回答：遍历、算法与 ranges 的取舍；预算：一次只开这一份（34 行），不自动串联。 -->
# 循环、算法与 ranges

范围 `for` 是默认遍历；算法只在具名操作比循环更清楚时使用；`std::ranges` 是 C++20 起的范围形态，不是循环的替代品。

| 场景 | 默认写法 | 说明 |
| --- | --- | --- |
| 逐元素处理、维护多个中间变量、需要提前返回 | 范围 `for` | 优先于下标 `for`；只读大对象写 `const auto&` |
| 查找、计数、排序、变换、最值、累加、二分 | 标准算法 | 见下表；C++20 起整容器写 `std::ranges::sort(values)` |
| 任一、全部、没有 | 范围 `for` 提前 `return`，或 `std::any_of` / `std::all_of` / `std::none_of`（C++20 起有 `std::ranges` 版本） | 两种写法等价，按可读性选；C++23 另有按值 + 投影的 `std::ranges::contains` |
| 需要下标同时读多个容器 | 下标 `for` | 只有索引本身是意图时才用 |

| 意图 | 算法 |
| --- | --- |
| 查找 | `std::find` / `std::find_if` |
| 计数 | `std::count` / `std::count_if` |
| 变换 | `std::transform` |
| 排序 | `std::sort` / `std::stable_sort` |
| 最值 | `std::min_element` / `std::max_element` |
| 累加 | `std::accumulate`（注意初始值类型） |
| 二分查找 | `std::lower_bound` / `std::upper_bound`（要求已排序） |

- 经典算法接收迭代器区间 `[first, last)`，调用时写 `values.begin(), values.end()`；`std::ranges` 算法接收范围，省掉配对，也避免两端写错。
- 算法不是“更现代”的同义词：范围 `for` 已经能直接读懂时，不为了用算法把谓词拆成 lambda；ES.71 要求的是范围 `for` 优先于传统 `for`，不是算法优先于循环。
- 谓词只做判断，不改元素；需要修改时用 `transform`。
- 整组赋同一个值时，先看元素类型有没有专用修改入口：有（如 `Square::SetValue`）就用范围 `for` 逐格调用，避免用 `fill` 的赋值绕过入口；元素只是普通值类型时才用 `std::ranges::fill`，嵌套数组再配合 `std::views::join`。逐格做不同处理时仍用 `row` / `col` 循环。
- lambda 的捕获列表写法以 `../language-basics/06-functions.md`「lambda 捕获」为唯一出处；本文件不重复处方。
- 不在比较函数里写有副作用的逻辑；排序要求严格弱序，违反会导致未定义行为。

## 依据

- [ISO C++ `[algorithms]`](https://eel.is/c++draft/algorithms)：算法要求、复杂度与谓词契约。
- [C++ Core Guidelines: ES.71](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#es71-prefer-a-range-for-statement-to-a-for-statement-when-there-is-a-choice)：有选择时优先范围 `for`，不写下标或迭代器 `for`。
- [C++ Core Guidelines: P.3](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#p3-express-intent)：表达意图；具名算法有时比循环更好。
- [cppreference: Algorithms library](https://en.cppreference.com/w/cpp/algorithm)：算法分类与 `ranges` 版本。
