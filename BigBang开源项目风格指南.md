[英文版](https://github.com/BigBang-Foundation/BigBang/wiki/BigBang-Open-source-Style-Guides)

## 目录
 - [前言](#前言)
 - [Issue](#issue)
 - [Pull request](#pull-request)
 - [Wiki](#wiki)
 - [Commit](#commit)
 - [开发文档](#开发文档)
 - [代码](#代码)

## 前言
本文旨在让[Bigbang](https://github.com/BigBang-Foundation/BigBang)项目的源码贡献者更好的参与到项目中。指南参照了项目原有代码风格、[Google开源项目风格指南](https://zh-google-styleguide.readthedocs.io/en/latest/google-cpp-styleguide/headers/)、参与者交流习惯等。内容包括Github上的交流、代码的编写及提交。

指南的授权协议是[CC-By 3.0](https://creativecommons.org/licenses/by/3.0/)。

## Issue
[Issue](https://github.com/BigBang-Foundation/BigBang/issues)可以让参与者提出问题并参与讨论，或发布开发任务。
 - issue建议使用英文或中文。
 - 提出问题或发布任务时，应清楚描述问题或任务的背景（诸如环境、版本等）、细节（操作流程，日志等）。
 - 任务类的issue，当功能完成并合并到主开发分支后，应由合并者在issue中注明合并的commit ID并关闭issue。
 - 问题类的issue，当问题重复、或讨论结束、或转化为任务issue、或已过时，由问题提出者或者管理员附上其他issue链接并关闭。

## Pull Request
[Pull Request(PR)](https://github.com/BigBang-Foundation/BigBang/pulls)是将提交到主开发分支的唯一途径。
 - PR的标题和内容只能用英文。
 - PR应描述清楚代码变动的核心内容和目的。
   + 如果是针对某个issue的改动，应标注该issue的链接。
   + 显而易见的代码改动可以只有标题
   + 复杂的bug需要在PR或对应的issue描述bug的产生原因和修复思路
   + 新增的功能需要在开发文档中描述新功能的设计并附上文档链接。开发文档放在`doc`文件夹下。
 - PR的审核者应包括代码相关人员（github默认功能），复杂的代码变动应指定两名以上的审核者。
 - 审核者如果对PR有疑问，在RP后面增加注释。如果代码出现以下情况坚决不予合并：
   + 描述或设计与代码不符。
   + 代码除了描述的部分外，还提交了额外的内容。
   + 代码风格不符合本文的[代码](#代码)风格约定。
   + 存在无意义或有歧义的commit。
 - 从开发主分支同步到子分支时，建议用`git merge rebase`或`git pull -r`。

## Wiki
[Wiki](https://github.com/BigBang-Foundation/BigBang/wiki)是关于项目的内容展示，除了开发文档之外的内容都在这里。
 - Wiki的改动和新增都由核心开发团队操作。
 - Wiki每项内容必须包含英文版本，可选包含中文版本。
 - 非核心开发团队人员贡献wiki内容，可以先在fork出去的repo上更改，并通过新增issue来提议核心开发团队查看与合并。

## Commit
在开发过程中，需要开发者新增自己的分支开发并通过PR来合并到主开发分支。在自己分支上的commit应遵循以下约定：
 - Commit只能使用英文。
 - Commit应准确的表达代码变动的内容。
 - 每一个Commit最好只做一件事情。
 - 如果commit的内容需要修改或合并，应通过`git rebase`在提交PR之前修改。

## 开发文档
每个新功能的开发需对应一份开发文档，开发文档存放在代码的doc目录下。
 - 开发文档至少包含英文版本。
 - 开发文档中至少包含功能的设计。
 - 如果有影响其他功能的参数或API，需要在开发文档中标出。

## 代码
### 语言
 - repository中所有文件名、源码、注释都是英文。
### 自动化工具
 - 代码的布局使用clang-format来格式化，推荐clang-format 8.0以上版本。
   **注意：使用IDE时需设置format只对c++源代码有效，以免修改其他文件。例如vscode可以在setting.json中设置：**
   ```json
    ...
    "[cpp]": {
    "editor.formatOnSave": true
    }
    ...
   ```
 - 编译时应打开`-Werror`选项，即将警告当成错误处理。
### 头文件
 - \#define保护，命名格式是全大写的`<PATH>_<FILE>_H`。`<PATH>`是相对于`src`的路径。
   例如`src/common/template/delegate.h`可按如下方式保护：
   ```
   #ifndef COMMON_TEMPLATE_DELEGATE_H
   #define COMMON_TEMPLATE_DELEGATE_H
   ...
   #endif // COMMON_TEMPLATE_DELEGATE_H
   ```
 - 头文件中除了**inline函数**和**模版**，只有类和函数的**声明**。实现放在.cpp中。
### 变量
 - 变量的命名是小写开头、带前缀的驼峰式结构。
 - 整型的前缀是`n`，如`int nCount`。
 - 浮点型的前缀是`f`，如`float fAmount`。
 - 字符串的前缀是`str`，如`string strKey`。
 - vector的前缀是`vec`，如`vector<string> vecCmd`。
 - map的前缀是`map`，如`map<string, string> mapCookie`。
 - 字符串流类型的前缀是`ss`，如`boost::asio::streambuf ssRecv`。IO流类型的前缀是`io`，如`iostream ioRead`。
 - 读写锁类型的前缀是`rw`，如`CBlockheadRWAccess rwAccess`。
 - 函数类型对象前缀是`fn`，如`CompltFunc fnComplt`。
 - 其他类对象可以使用没有前缀的名字。
### 函数
 - 函数命名是大写开头的驼峰式结构。
 - 函数的入参应用`const`修饰。
 - 函数参数数量如果过多，考虑用结构代替。
### 类
 - 类名以`C`开头，采取驼峰式，如`CTemplateDelegate`。
 - 如果类的使用可以通过移动来改进性能，应提供移动构造函数和赋值函数。
### 指针
 - 被多个线程共用的指针或很难控制生存周期的指针对象，应使用智能指针。
 - 空指针一律使用`nullptr`。
### 模版
 - 不鼓励模版元编程，除非开发者完全明确这所带来的代码编译量级。
### auto
 - 在不影响可读性的情况下，可以用`auto`绕过繁琐的类型名。
### Boost
 - 优先选择标准库，而后考虑Boost库，不鼓励造轮子。
 - 只使用Boost中被认可的库。
### 命名空间
 - 头文件中不能使用`using namespace`来解除整个命名空间。
 - cpp文件中鼓励使用别名的方式来重定义过长的命名空间。
 - 在cpp中建议使用匿名空间或`static`来约定函数或变量的作用域。
### 注释
 - 每个文件顶部都有copyright的注释，和其他文件保持一致即可。
 - 头文件中声明的函数和类都应注释。由于历史原因，暂不执行这一条，以后拟使用doxygen的注释方式。
 - 对于算法或逻辑复杂的函数或语句，需要增加注释。
 - 枚举类型中每个类型都应有注释。
### 文件
 - 文件和目录名为全英文小写和`_`。
 - 头文件后缀为`.h`。
 - cpp文件后缀为`.cpp`。
 - 文档文件后缀为`.md`。
### 平台
 - 现支持64位平台，包括Linux、MacOS、Windows。
 - 如果编写平台特有代码需用宏来隔开：
   + Linux宏`__linux__`。
   + MacOS宏`__APPLE__`。
   + Windows宏`__WIN64__`。
 - 编译器需支持`__uint128_t`类型

 