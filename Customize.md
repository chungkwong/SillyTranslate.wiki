# Customize translators

In the `Configure` window:

- Check `Manual` to enable manual translation
- Check `Cloud` to enable cloud translators
    - Check service provider an fill in parameters to enable each service
- Check `Staged` to enable interactive translation
    - Choose the method to split paragraph in to word in `Lex`
        - `Java default` is suitable for european languages
        - `Prefix` is suitable for CJK languages, must be used with a dictionary
        Check `Auto select` to skip the confirm step
    - Choose the ways to translate word in `Word`
        - `Dictionary` will provide hints based on dictionary
        - `Fine tune` will automatically select translation and keep the unknown words
        If `Translate date/time/number` is checked, format conversion result will also be prompted
    - Select methods to translate sentence and limit of candidate shown in `Sentence`
        - `Brute force` will list permutation of the translated phrase
        - `Rule based` will generate candidate using the prolog predicate `translate` stated in `Rules file`, you can choose a prolog engine(if yap,gprolog or swi-prolog is installed, otherwise a pure Java engine included can be used)
        Check `Auto select` to skip the confirm step

You can also customize the language data:

- Input language
- Output language
- Cache path(cache can be modified by `View`)
- Dictionary(Use `Dictionary lookup` to view it content)
    - Modified the order(click the direction sign)
    - Remove a dictionary(Click `×`)
    - Add a dictionary(Click `+`)
        - Choose a directory fot stardict dictionary containing `.idx`, `.dict`, and `.ifo` file (unzipped)
        - Choose a text file with the format `key=value` on each line
- Package plain(classes loaded before each document is translated, separated by `:`, the classpath is any JAR file under the directory `.SillyTranslate` in user's home)
- Global plugin(classes loaded when SillyTranslate is starting up, separated by `:`, the classpath is any JAR file under the directory `.SillyTranslate` in user's home)

Current preference can be exported and then imported later. On normal exit, current preference is saved.

# 配置

在配置窗口中可以定制翻译流程：

- 勾选`手动`以容许全人工翻译
- 勾选`云`以容许尝试云翻译服务
    - 勾选服务提供商并填入有关参数（没有则先`马上获取`）以启用该服务
- 勾选`分阶段`以容许交互式辅助翻译
    - `分词`中选取分词方法
        - `Java默认`适合单词间有明显分界的语言，如常见的欧洲语言
        - `前缀`适合中日韩等语言，但需配合词典使用
        选取`自动选取`会导致跳过自动分分词后的确认步骤
    - `字`中选择翻译词的方法
        - `字典`会根据字典提示候选翻译
        - `微调`会根据字典自动选取翻译，对于查不到的保持原样，例如用于繁简转换和英美式英文转换
        选取`日期、时间和数值`翻译的话，也会提示日期、时间和数值的自动格式转换结果
    - `句子`中选择翻译句子的方法和建议个数的上限
        - `穷举`会列出各翻译后词组的各种排列
        - `基于规则`会按指定的`规则文件`中prolog程序计算候选翻译，可以选取用的Prolog引擎（如安装了yap或gprolog或swi-prolog，可以用它们之一，否则用较慢的自带的纯Java的Prolog引擎）
        选取`自动选取`会导致跳过确认步骤

也可以定制翻译用数据：

- 输入语言
- 输出语言
- 缓存路径（在`查看`中甚至可修改其中数据）
- 字典（在`查字典`中可查阅其内容）
    - 可调整各字典的顺序（点击上下按钮）
    - 可取消使用某字典（点击`×`按钮）
    - 可增加使用某字典（点击`+`按钮）
        - 选择目录表示stardict字典，其中有`.idx`、`.dict`、`.ifo`文件（已解压的）
        - 选择其它文件视为每行如`键=值`格式的文本文件
- 包插件（在开始翻译前加载的类，用`:`分隔，类路径为放在用户目录下`.SillyTranslate`子目录中的任一JAR）
- 初始化插件（在启动SillyTranslate时加载的类，用`:`分隔，类路径为放在用户目录下`.SillyTranslate`子目录中的任一JAR）

当前配置可以导出为xml文件，并在以后可重新导入。在正常退出情况下，配置会被自动保存并在下次启动时使用。。
