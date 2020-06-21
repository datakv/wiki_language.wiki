# 使用grammars-v4中的java语法文件解析java

> 2020-6-21 11:13:24

> 此文档基于《[使用antlr实现简单计算器](https://github.com/datakv/wiki_language/wiki/%E4%BD%BF%E7%94%A8antlr%E5%AE%9E%E7%8E%B0%E7%AE%80%E5%8D%95%E8%AE%A1%E7%AE%97%E5%99%A8)》


### 下载grammars-v4到工作目录
`git clone https://github.com/antlr/grammars-v4.git`

### 打开Community Edition IDEA, 从上文提到工作目录创建项目`CalcAntlr4`, 选择类型`Gradle` `Java`

### 创建包`org.datakv.antlr4`
> 复制`grammars-v4\java\java\JavaLexer.g4`和`grammars-v4\java\java\JavaParser.g4`到此包中, 并在这两个文件的开头（grammer声明之后）添加:
```
@header{
package org.datakv.antlr4;
}
```

### 回到工作目录, 双击执行`start.bat`, 执行:
```
cd CalcAntlr4\src\main\java\org\datakv\antlr4
antlr4 Expr.g4
```
> 同样, 在此目录下生成了前文提到的类似文件;

### 项目添加类`org.datakv.Main`, 文件内容:

```
package org.datakv;

import org.antlr.v4.runtime.CharStream;
import org.antlr.v4.runtime.CharStreams;
import org.antlr.v4.runtime.CommonTokenStream;
import org.antlr.v4.runtime.tree.ParseTree;
import org.datakv.antlr4.JavaLexer;
import org.datakv.antlr4.JavaParser;
import org.datakv.antlr4.JavaParserBaseListener;

public class Main {
    public static void main(String[] args) {
        try {
            String fileName = "C:\\wpc\\OneDrive - Microsoft\\LightAntlr\\JavaParser\\src\\main\\java\\org\\datakv\\Main.java";
            CharStream codePointCharStream = CharStreams.fromFileName(fileName);
            System.out.println(codePointCharStream.toString());
            JavaLexer lexer = new JavaLexer(codePointCharStream);
            CommonTokenStream tokens = new CommonTokenStream(lexer);
            JavaParser parser = new JavaParser(tokens);
            ParseTree tree = parser.modifier(); // calc is the starting rule

            System.out.println("LISP:");
            System.out.println(tree.toStringTree(parser));
            System.out.println();


        } catch (Exception e) {
            e.printStackTrace();
        }

    }
}

```