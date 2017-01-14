# Creating translation package

Translation package is a ZIP archive, the structure is as follow:

- a top level xml document,the format is the same as the ones exported form `Configure` window, noted that:
    - file path should use relative path based on the top level of the archive
    - Should not contains option that is not supposed to be set by a package(e.g. Global plugin and parameters for cloud service provider)
- maybe some JAR files
- A directory, including
    - Cache file
    - Rules file(optional)
    - Dictionary(optional)

Top level file should be named using the package name to prevent conflict of name。

# Using translation package

Unzip the package to `~/.SillyTranslate`, it should be detected next time you start SillyTranslate.

# 创建翻译包

翻译包就是个ZIP压缩包，其中结构如下：

- 在顶层有一个xml文件，格式与配置窗口导出的相同，但要注意：
    - 引用文件都用以压缩包根为参考点的相对路径
    - 不要有不应由翻译包设置的选项（如初始化插件、云翻译服务提供商特定的参数）
- 可能有若干个JAR文件
- 一个目录，其中有
    - 缓存文件
    - 可选的规则文件
    - 可选的字典

其中顶层文件的命名应以翻译包名字为前缀以减低名字冲突的机会。

## Prolog规则文件

规则文件是一个Prolog文件，其中至少定义了谓词`translate/2`，`translate(X,Y)`表示句子X可翻译成Y。其中句子X表示为一个整数列表，各整数依次对应于输入的翻译过的词；句子Y表示为一个由整数或整数列表组成的列表，依次表示句子的成分：
- 整数n表示引用句子X的相应词，`text(n,X)`为真当且仅当X为该词的Unicode数组，`性质(n)`为真当且仅当该词有指定性质
- 整数列表则表示一个字符串的Unicode数组（因为一些Prolog引擎不原生支持Unicode，故出此下策）

# 使用翻译包

把翻译包解压到`~/.SillyTranslate`即可，下次启动SillyTranslate就会被发现。
