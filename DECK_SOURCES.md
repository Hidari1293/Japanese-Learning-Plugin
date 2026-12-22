# N3 / N2 参考词库数据说明 / Reference data

分级词汇仅供学习参考，并非官方 JLPT 出题范围：[JLPT FAQ](https://www.jlpt.jp/e/faq/)。
原 N3 220 词保留；N3 扩展在使用时去除原词库同词（1292），N2 1274 词独立记进度。

## 来源与声明许可 / Sources and declared licenses

- 分级：Jonathan Waller, [JLPT Resources](http://www.tanos.co.uk/jlpt/)（Creative Commons BY，见上游说明），由 stephenmk 的 [yomitan-jlpt-vocab](https://github.com/stephenmk/yomitan-jlpt-vocab) 整理，仓库 [LICENSE.txt](https://github.com/stephenmk/yomitan-jlpt-vocab/blob/main/LICENSE.txt) 标注 **CC BY-SA 4.0**。从 original_data/n2.csv、n3.csv 取词形、读音、级别与 JMdict ID，进行匹配与筛选。
- 中文释义与词性：[lxl66566/Japanese-Chinese-thesaurus](https://github.com/lxl66566/Japanese-Chinese-thesaurus)，仓库 [LICENSE](https://github.com/lxl66566/Japanese-Chinese-thesaurus/blob/main/LICENSE) 声明 **Unlicense**。原仓库为多来源整合，未提供逐条的原始出处；此处保留其来源及声明许可，不主张对未独立核实的上游材料享有额外版权。
- 例句：[lratusa/wordmaster-wordlists](https://github.com/lratusa/wordmaster-wordlists)，[README](https://github.com/lratusa/wordmaster-wordlists/blob/main/README.md#license) 声明 **MIT**。仅保留词形和读音匹配且确含目标词的日文例句；原仓库称 JLPT 词汇来自社区列表，未标注逐条例句原始出处。

## 转换及分发 / Adaptation and distribution

deck-reference.js 由上述来源匹配、筛选、清洗、重排并独立打包。词库内容不属于本项目专有软件许可；本项目对参考数据的可授权改编和集合贡献以 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 分发，并保留原来源相应许可、署名及声明。完整声明见 [DATA_LICENSES.txt](DATA_LICENSES.txt)。第三方权利不因本仓库的许可而改变。原项目软件许可维持不变。

No official JLPT coverage is implied. The reference dataset is an adapted compilation of the above sources; the project's own licensable data adaptation is CC BY-SA 4.0, separately from the proprietary extension code. Upstream declarations were reviewed, but the merged sources do not identify every originating gloss or sentence. No claim of additional rights in unidentified upstream content is made.

## 质量限制

参考释义和例句未经逐义人工校订，可能存在同音异义、语境或词性错误。无合适例句时不出语境题。建议结合教材与原文核对。
