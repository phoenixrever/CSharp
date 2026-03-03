# HelloWorldConsoleApp

简单的 C# 控制台示例项目，运行后输出 `Hello, World!`。

## 要求
- .NET 10 SDK（请安装对应版本的 SDK）
- C# 14.0（项目已使用该语言版本）

## 快速开始
在仓库根目录或进入 `HelloWorldConsoleApp` 目录后运行：

```bash
# 在项目目录运行
cd HelloWorldConsoleApp
dotnet run

# 或从仓库根目录指定项目运行
dotnet run --project HelloWorldConsoleApp
```

## 构建

```bash
dotnet build HelloWorldConsoleApp
```

## 项目结构
- `HelloWorldConsoleApp/Program.cs` - 示例程序入口，打印 `Hello, World!`。

## 修改目标框架或语言版本
在 `.csproj` 文件中使用：

```xml
<TargetFramework>net10.0</TargetFramework>
<LangVersion>14.0</LangVersion>
```

## 贡献和许可
欢迎提交 Issue 或 PR；如需添加许可证，请在仓库中添加 `LICENSE` 文件。
