# Quick Start

## Installation and start up

1. Ensure that [Java SE 8 Runtime environment（JRE）](http://www.oracle.com/technetwork/java/javase/downloads/index.html) is installed.
2. Download SillyTranslate
3. Unzip the downloaded file
4. Double click `SillyTranslate.jar`(In some system you may need to mark it executable)

## Choose a translation package

1. Click the `Settings` button
2. Click `Refresh` in the lower right corner
3. Click the translation package needed under the `Refresh` button
4. Click the translation package needed in the lower left corner

## Translate a document

1. Ensure a suitable translation package is chosen
2. Select the format of the document
3. Select the content to be translated:
    - Click `from file` and then choose a source file and a target file
    - Click `from network`，and then enter a source URL and target file
    - Enter or paste(using `Ctrl-v`)the text in the textarea below and then type `Ctrl-Enter`
4. If an input paragraph is shown:
    ![Screenshot](image/engines.png)
    , then you can make a choice(some may be hidden):
    - If you think a cloud translator have done a good job, after making corrections if you want, type `Ctrl-Enter`
    - If you think you can translate it easily, you can type the translation in the `Manual` textfield and then type`Ctrl-Enter`
    - Otherwise:
        1. Split into words. The paragraph is split into words and punctuation marks separated by space. After making corrections if needed, type `Ctrl-Enter`
        2. Translate words。Some hints based on a dictionary will be given, type `Ctrl-Enter` to apply(type `Alt-Enter` will apply and set as default). For a phrase, type `Alt-Pagedown`or`Alt-Pageup` to move in or out word from the phrase.
        3. Translate sentences. A good translation package should make some geuss, you can select one by double-clicking the candidate, or you can choose one and then make corrections and type`Ctrl-Enter` to confirm
5. If the source is not imported, the result will be shown, you can click `Save` to save it or click `Restart` to continue
6. Back to step 2

## Using cloud translators

1. Click the `Settings` button
2. Click the `Get one` button on the left of a service provider
3. Fill in the required infomation in order to get a ID and/or key
4. Fill in that ID and/or key back in the `Configure` window
5. Check the checkbox corresponding to that service provider

***

# 简易指南

## 安装和启动

1. 先确保你的机器安装了[Java SE 8或以上运行时环境（JRE）](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. 下载SillyTranslate压缩包
3. 把压缩包解压
4. 双击SillyTranslate.jar文件即可启动SillyTranslate(在一些系统，可能要先把它设为可执行)

## 选择翻译包

1. 点击右上方的`设置`按钮以打开配置窗口
2. 点击右下方的`刷新`按钮从网络获取可用的翻译包列表并显示在下方
3. 点击所需的翻译包就可下载它，成功安装后会在左下方显示它
4. 在左下方的已安装列表点击要使用的翻译包

## 翻译流程

1. 确保已经如上选好翻译包
2. 在主窗口中选取待翻译的文档格式
3. 选择待翻译的内容，方法为以下之一：
    - 点击`由文件导入`，然后在选取要翻译的文件，和翻译结果保存到哪
    - 点击`由网络导入`，然后在提示框输入要翻译内容所在的URL，和翻译结果保存到哪
    - 在下方文本域中输入或粘贴上（按Ctrl-v）要翻译的文本，然后按Ctrl-Enter键
4. 如显示了一段输入的待翻译文字如下：
    ![截屏](image/engines.png)
    则有几种翻译策略可用（配置窗口可设置隐藏一些）：
    - 如果你发现某个云翻译服务给出的结果大致满意，在必要时作修正后在该文本框按Ctrl-Enter键
    - 如果觉得容易手动翻译，在手动的文本框输入翻译后按Ctrl-Enter键
    - 分阶段的话依次：
        1. 分词。待翻译文字会先自动拆分为用空格分隔的单词、标点符号或其它标记，你可以修改它，确认正确后按Ctrl-Enter键
        2. 翻译每个词组。会利用字典提示可能的翻译，按Ctrl-Enter键应用翻译（按Alt-Enter键的话不仅这次应用翻译，以后见到这词也自动应用）。对于多个单词组成的词组，可按Alt-Pagedown或Alt-Pageup移入或移出词。
        3. 翻译整个句子。好的翻译包会给出一些建议，你可以在列表中双击选取一个，或者单击选取一个后在文本框作修正再按Ctrl-Enter键
5. 如果待翻译的内容不是导入的，会显示整个文档的翻译结果，可点击`保存`以存盘或者点`重启`继续
6. 回到第2步

## 使用云翻译服务

1. 点击右上方的`设置`按钮以打开配置窗口
2. 配置窗口中按服务提供商（如百度、有道和Yandex）条目右边的`马上获取`按钮，然后会在浏览器打开相应的申请接入页面
3. 按页面要求填写信息（应用名称和网址随便填，如填你的博客）并提交申请，获取ID和/或密钥
4. 把上一步获取的ID和/或密钥填入配置窗口中对应位置
5. 勾选该服务提供商条目和`云`条目
