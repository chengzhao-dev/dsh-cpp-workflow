<!-- 读取时机：排版或工具配置时；读完能回答：clang-format；预算：一次只开这一份（24 行），不自动串联。 -->
# clang-format

三件语言工具各管一段：`clang-format` 排版、`clang-tidy` 诊断、`clangd` 提供补全/跳转/诊断。它们都读同一份编译数据库，但职责不重叠。编辑器里的扩展分工见 `building-cpp` 的 `steps/04-vscode.md`，`.vscode/` 键值的作用与取值规则见 `04-clangd.md` 的键表；本文件只管命令行排版。

```bash
# 只列工程实际存在的源码根；目录不存在就删掉对应参数，不把 glob 原样留给工具。
clang-format --dry-run --Werror src/*.cpp include/*.h
```

- 检查用 `--dry-run --Werror`；需要自动修复时单独跑 `clang-format -i`，不要在构建脚本里悄悄改源码。
- 工程必须有根 `.clang-format`；缺失时先复制配置，不要回退到内置风格，回退会掩盖配置缺失。
- 只扫描项目源码：`src/`、`include/`、`app/`、`tests/` 等实际存在的目录；不扫描 `build/`、第三方、生成文件。
- 配置文件在工程根 `.clang-format`；不要依赖用户主目录或编辑器内置配置。
- `BasedOnStyle: Google`、`Standard` 按 `../cmake/standards/index.md` 的映射表：C++11–C++20 写 `c++NN`，C++23 写 `Latest`（clang-format 21/22 不认 `c++23`，直接写会报 `error: unknown enumerated scalar`）。列宽、缩进、短函数体与包含分块的键值以 `skills/building-cpp/assets/config/.clang-format` 为唯一清单，不在这里重抄；工程显式写 `ColumnLimit` 时按工程值执行。
- 构造函数初始化列表写 `PackConstructorInitializers: BinPack`：放得下时并入一行，超出列宽再按成员换行。Google 预设逐项换行，成员一多就占五六行，与「列宽内保持一行」冲突；这条只在配置里定，不在条文里规定手写位置。
- 空函数体写成一行，典型是只有初始化列表的简单构造函数，如 `Square::Square(SquareValue value) : value_{value} {}`；非空函数体保持多行。clang-format 没有构造函数专用开关，配置值取 `AllowShortFunctionsOnASingleLine: Empty`；不要改成 `All`，否则普通短函数也会并成一行。`Empty` 会允许任何空函数体一行，工程约定只对简单构造函数使用。
- 格式化失败就是失败，不要用 `// clang-format off` 绕过；确需关闭时只包住无法排版的宏或表格，并写一句理由。

## 依据

- [ClangFormat: Style Options](https://clang.llvm.org/docs/ClangFormatStyleOptions.html)：`BasedOnStyle`、`Standard`、`ColumnLimit` 等选项。
- [ClangFormat](https://clang.llvm.org/docs/ClangFormat.html)：`--dry-run`、`--Werror` 与 `-i` 的用法。
- [Google C++ Style Guide: Formatting](https://google.github.io/styleguide/cppguide.html#Formatting)：Google 基线的排版约定。
- [CLion: EditorConfig](https://www.jetbrains.com/help/clion/editorconfig.html)：`.editorconfig` 覆盖项目代码风格。
