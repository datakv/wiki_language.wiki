# 使用antlr实现简单计算器

> 2020-6-21 10:51:54

> 此文档基于《[antlr4环境配置及入门](https://github.com/datakv/wiki_language/wiki/antlr4%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE%E5%8F%8A%E5%85%A5%E9%97%A8)》

### 打开Community Edition IDEA, 从上文提到工作目录创建项目`CalcAntlr4`, 选择类型`Gradle` `Java`

### 创建包`org.datakv.antlr4`, 在包里创建文件:

- [ ] BasicTypes.g4:
```
lexer grammar BasicTypes;

fragment DIGIT: [0-9]; 
//Fragment修饰的方法，到时候在程序里不会生成 DIGIT()。
//而下面的NUMBER没有fragment, 则可以通过 NUMBER() 来访问。

fragment S_QUOTE: '\'';
fragment QUOTE: '"';
fragment ALPHABET: [A-Za-z_];

NUMBER: DIGIT+('.'DIGIT+)? ; //数字类型，包括浮点和整型

// 两种模式，一种是单引号，一种是双引号
STRING: S_QUOTE (~'\'')* S_QUOTE //单引号字符串
    | QUOTE ('\\"'|~'"')* QUOTE //双引号字符串
    ;

ID: ALPHABET+(DIGIT(ALPHABET)*)*;

WS: [ \r\t\n]+ -> skip; // Skip all the white spaces.

```
- [ ] Operators.g4:
```
lexer grammar Operators;

MUL: '*';
DIV: '/';
ADD: '+';
SUB: '-';
POW: '^';
MOD: '%';

```
- [ ] Expr.g4:
```
grammar Expr;

@header{
package org.datakv.antlr4;
}

import Operators, BasicTypes; //导入之前定义的符号 和 数据类型

// 加入`#`，叫Annotation, 生成的Listener和visitor会有相应的方法来触发这个事件。
// 我认为这个应该叫 触发器注解。
// 注意，这个注解要么一个都不写，要么整条规则每一个模式都要写。
expr: SUB NUMBER                #NegativeNumber
    | expr POW expr             #Pow
    | expr (MUL|DIV|MOD) expr   #Mul_Div_Mod
    | expr (ADD|SUB) expr       #Add_Sub
    | ID                        #Identifier
    | NUMBER                    #Number
    | '(' expr ')'              #Parentheses
    ;

```
> 此文件比前文中`Expr.g4`多了`@header`的部分;

### 回到工作目录, 双击执行`start.bat`, 执行:
```
cd CalcAntlr4\src\main\java\org\datakv\antlr4
antlr4 Expr.g4
```
> 同样, 在此目录下生成了前文提到文件;



### 同在此包下添加下列文件:

- [ ] ExprConcreteListener.java:
```
package org.datakv.antlr4;

import org.antlr.v4.runtime.ParserRuleContext;
import org.antlr.v4.runtime.tree.ErrorNode;
import org.antlr.v4.runtime.tree.ParseTreeProperty;
import org.antlr.v4.runtime.tree.TerminalNode;

import java.math.BigDecimal;
import java.math.RoundingMode;

public class ExprConcreteListener extends ExprBaseListener {
    public ParseTreeProperty<BigDecimal> numbers = new ParseTreeProperty<>();
    String[] nodes = new String[100];
    static boolean isViz = false;

    public static void Print(Object info) {
        if (isViz) {
            return;
        }
        System.out.println(Thread.currentThread().getStackTrace()[2].getMethodName() + "\t" + info);
    }

    public static void Print(Object info, int depth) {
        if (isViz) {
            return;
        }
        for (int i = 0; i < depth; i++) {
            System.out.print('-');
        }
        System.out.println(Thread.currentThread().getStackTrace()[2].getMethodName() + "\t" + info);
    }

    @Override
    public void enterMul_Div_Mod(ExprParser.Mul_Div_ModContext ctx) {
        Object info = String.format("expr():%s\texpr(0):%s\texpr(1):%s\tMUL():%s\tDIV():%s\tMOD():%s\tgetText():%s",
                ctx.expr(), ctx.expr(0), ctx.expr(1), ctx.MUL(), ctx.DIV(), ctx.MOD(), ctx.getText());
        Print(info, ctx.depth());
        super.enterMul_Div_Mod(ctx);
    }

    @Override
    public void exitMul_Div_Mod(ExprParser.Mul_Div_ModContext ctx) {
        Object info = String.format("expr():%s\texpr(0):%s\texpr(1):%s\tMUL():%s\tDIV():%s\tMOD():%s\tgetText():%s",
                ctx.expr(), ctx.expr(0), ctx.expr(1), ctx.MUL(), ctx.DIV(), ctx.MOD(), ctx.getText());
        Print(info, ctx.depth());
        BigDecimal left = numbers.get(ctx.expr(0));
        BigDecimal right = numbers.get(ctx.expr(1));
        if (ctx.MUL() != null) {
            numbers.put(ctx, left.multiply(right));
        } else if (ctx.DIV() != null) {
            // Only keep up to 21 digits after the decimal point
            numbers.put(ctx, left.divide(right, 21, RoundingMode.HALF_UP).stripTrailingZeros());
        } else if (ctx.MOD() != null) {
            numbers.put(ctx, left.remainder(right));
        }

        super.exitMul_Div_Mod(ctx);
    }

    @Override
    public void enterNegativeNumber(ExprParser.NegativeNumberContext ctx) {
        Object info = String.format("NUMBER():%s\tSUB():%s\tgetText():%s",
                ctx.NUMBER(), ctx.SUB(), ctx.getText());
        Print(info, ctx.depth());
        super.enterNegativeNumber(ctx);
    }

    @Override
    public void exitNegativeNumber(ExprParser.NegativeNumberContext ctx) {
        Object info = String.format("NUMBER():%s\tSUB():%s\tgetText():%s",
                ctx.NUMBER(), ctx.SUB(), ctx.getText());
        Print(info, ctx.depth());
        BigDecimal left = numbers.get(ctx.NUMBER());
        numbers.put(ctx, left.negate());
        super.exitNegativeNumber(ctx);
    }

    @Override
    public void enterIdentifier(ExprParser.IdentifierContext ctx) {
        Object info = String.format("ID():%s\tgetText():%s",
                ctx.ID(), ctx.getText());
        Print(info, ctx.depth());
        super.enterIdentifier(ctx);
    }

    @Override
    public void exitIdentifier(ExprParser.IdentifierContext ctx) {
        Object info = String.format("ID():%s\tgetText():%s",
                ctx.ID(), ctx.getText());
        Print(info, ctx.depth());
        super.exitIdentifier(ctx);
    }

    @Override
    public void enterNumber(ExprParser.NumberContext ctx) {
        Object info = String.format("NUMBER():%s\tgetText():%s",
                ctx.NUMBER(), ctx.getText());
        Print(info, ctx.depth());
        super.enterNumber(ctx);
    }

    @Override
    public void exitNumber(ExprParser.NumberContext ctx) {
        Object info = String.format("NUMBER():%s\tgetText():%s",
                ctx.NUMBER(), ctx.getText());
        Print(info, ctx.depth());
        numbers.put(ctx, new BigDecimal(ctx.NUMBER().toString()));
        super.exitNumber(ctx);
    }

    @Override
    public void enterAdd_Sub(ExprParser.Add_SubContext ctx) {
        Object info = String.format("expr():%s\texpr(0):%s\texpr(1):%s\tADD():%s\tSUB():%s\tgetText():%s",
                ctx.expr(), ctx.expr(0), ctx.expr(1), ctx.ADD(), ctx.SUB(), ctx.getText());
        Print(info, ctx.depth());

        super.enterAdd_Sub(ctx);
    }

    @Override
    public void exitAdd_Sub(ExprParser.Add_SubContext ctx) {
        Object info = String.format("expr():%s\texpr(0):%s\texpr(1):%s\tADD():%s\tSUB():%s\tgetText():%s",
                ctx.expr(), ctx.expr(0), ctx.expr(1), ctx.ADD(), ctx.SUB(), ctx.getText());
        Print(info, ctx.depth());

        BigDecimal left = numbers.get(ctx.expr(0));
        BigDecimal right = numbers.get(ctx.expr(1));
        if (ctx.ADD() != null) {
            numbers.put(ctx, left.add(right));
        } else if (ctx.SUB() != null) {
            // Only keep up to 21 digits after the decimal point
            numbers.put(ctx, left.subtract(right));
        }

        super.exitAdd_Sub(ctx);
    }

    @Override
    public void enterPow(ExprParser.PowContext ctx) {
        Object info = String.format("expr():%s\texpr(0):%s\texpr(1):%s\tPOW():%s\tgetText():%s",
                ctx.expr(), ctx.expr(0), ctx.expr(1), ctx.POW(), ctx.getText());
        Print(info, ctx.depth());
        super.enterPow(ctx);
    }

    @Override
    public void exitPow(ExprParser.PowContext ctx) {
        Object info = String.format("expr():%s\texpr(0):%s\texpr(1):%s\tPOW():%s\tgetText():%s",
                ctx.expr(), ctx.expr(0), ctx.expr(1), ctx.POW(), ctx.getText());
        Print(info, ctx.depth());
        BigDecimal left = numbers.get(ctx.expr(0));
        BigDecimal right = numbers.get(ctx.expr(1));
        if (ctx.POW() != null) {
            numbers.put(ctx, left.pow(right.intValue()));
        }

        super.exitPow(ctx);
    }

    @Override
    public void enterParentheses(ExprParser.ParenthesesContext ctx) {
        Object info = String.format("expr():%s\tgetText():%s",
                ctx.expr(), ctx.getText());
        Print(info, ctx.depth());
        super.enterParentheses(ctx);
    }

    @Override
    public void exitParentheses(ExprParser.ParenthesesContext ctx) {
        Object info = String.format("expr():%s\tgetText():%s",
                ctx.expr(), ctx.getText());
        Print(info, ctx.depth());
        numbers.put(ctx, numbers.get(ctx.expr()));
        super.exitParentheses(ctx);
    }

    @Override
    public void enterEveryRule(ParserRuleContext ctx) {
        if (isViz) {
            nodes[0] = "root";
            nodes[ctx.depth()] = ctx.getText();
            System.out.printf("\"%s\"->\"%s\"\n", nodes[ctx.depth() - 1], nodes[ctx.depth()]);
        }

        Object info = String.format("depth():%d\tgetText():%s", ctx.depth(), ctx.getText());
        Print(info, ctx.depth());
        super.enterEveryRule(ctx);
    }

    @Override
    public void exitEveryRule(ParserRuleContext ctx) {
        Object info = String.format("depth():%d\tgetText():%s", ctx.depth(), ctx.getText());
        Print(info, ctx.depth());
        super.exitEveryRule(ctx);
    }

    @Override
    public void visitTerminal(TerminalNode node) {
        Object info = String.format("getText():%s", node.getText());
        Print(info);
        super.visitTerminal(node);
    }

    @Override
    public void visitErrorNode(ErrorNode node) {
        Object info = String.format("getText():%s", node.getText());
        Print(info);
        super.visitErrorNode(node);
    }
}

```

- [ ] ExprConcreteVisitor.java:
```
package org.datakv.antlr4;

import org.antlr.v4.runtime.tree.ParseTreeProperty;

import java.math.BigDecimal;
import java.math.RoundingMode;

public class ExprConcreteVisitor extends ExprBaseVisitor<BigDecimal> {
	public ParseTreeProperty<BigDecimal> numbers = new ParseTreeProperty<>();

	@Override
	public BigDecimal visitMul_Div_Mod(ExprParser.Mul_Div_ModContext ctx) {
		BigDecimal left = visit(ctx.expr(0));
		BigDecimal right = visit(ctx.expr(1));
		if (ctx.MUL() != null) {
			return left.multiply(right);
		} else if (ctx.DIV() != null) {
			// Only keep up to 21 digits after the decimal point
			return left.divide(right, 21, RoundingMode.HALF_UP).stripTrailingZeros();
		} else if (ctx.MOD() != null) {
			return left.remainder(right);
		}
		return new BigDecimal(0);
	}

	@Override
	public BigDecimal visitNegativeNumber(ExprParser.NegativeNumberContext ctx) {
		BigDecimal left = visit(ctx.NUMBER());
		return left.negate();
	}

	@Override
	public BigDecimal visitIdentifier(ExprParser.IdentifierContext ctx) {
		return super.visitIdentifier(ctx);
	}

	@Override
	public BigDecimal visitNumber(ExprParser.NumberContext ctx) {
		return new BigDecimal(ctx.NUMBER().toString());
	}

	@Override
	public BigDecimal visitAdd_Sub(ExprParser.Add_SubContext ctx) {
		BigDecimal left = visit(ctx.expr(0));
		BigDecimal right = visit(ctx.expr(1));
		if (ctx.ADD() != null) {
			return left.add(right);
		} else if (ctx.SUB() != null) {
			// Only keep up to 21 digits after the decimal point
			return left.subtract(right);
		}
		return new BigDecimal(0);
	}

	@Override
	public BigDecimal visitPow(ExprParser.PowContext ctx) {
		BigDecimal left = visit(ctx.expr(0));
		BigDecimal right = visit(ctx.expr(1));
		if(ctx.POW() !=  null) {
			return left.pow(right.intValue());
		}
		return new BigDecimal(0);
	}

	@Override
	public BigDecimal visitParentheses(ExprParser.ParenthesesContext ctx) {
		return visit(ctx.expr());
	}
}

```

### 项目添加类`org.datakv.Main`, 文件内容:
```
package org.datakv;

import org.antlr.v4.runtime.CharStream;
import org.antlr.v4.runtime.CharStreams;
import org.antlr.v4.runtime.CommonTokenStream;
import org.antlr.v4.runtime.tree.ParseTree;
import org.antlr.v4.runtime.tree.ParseTreeListener;
import org.antlr.v4.runtime.tree.ParseTreeWalker;
import org.datakv.antlr4.*;

import java.io.BufferedWriter;
import java.io.File;
import java.io.FileWriter;

public class Main {
	public static void main(String[] args) {
		try {
			String fileName = "abcdef.txt";

			File writeName = new File(fileName);
			writeName.createNewFile(); // 创建新文件
			BufferedWriter out = new BufferedWriter(new FileWriter(writeName));
			out.write("21 + 12*(9 + 7) / 4 - 6 + 5 ^ 3\n");
			out.flush();
			out.close();

			CharStream codePointCharStream = CharStreams.fromFileName(fileName);
			System.out.println(codePointCharStream.toString());
			ExprLexer lexer = new ExprLexer(codePointCharStream);
			CommonTokenStream tokens = new CommonTokenStream(lexer);
			ExprParser parser = new ExprParser(tokens);
			ParseTree tree = parser.expr(); // calc is the starting rule

			System.out.println("LISP:");
			System.out.println(tree.toStringTree(parser));
			System.out.println();

			System.out.println("Visitor:");
			ExprConcreteVisitor evalByVisitor = new ExprConcreteVisitor();
			Object result =  evalByVisitor.visit(tree);
			System.out.println(result);
			System.out.println();

			System.out.println("Listener:");
			ParseTreeWalker walker = new ParseTreeWalker();
			ExprConcreteListener evalByListener = new ExprConcreteListener();
			walker.walk(evalByListener, tree);

			System.out.println(evalByListener.numbers.get(tree));

		} catch (Exception e) {
			e.printStackTrace();
		}
	}
}

```

### 修改`build.gradle`:
```
plugins {
    id 'java'
    id 'application'
}

mainClassName = 'org.datakv.Main'

group 'org.example'
version '1.0-SNAPSHOT'

sourceCompatibility = 1.8

repositories {
    mavenCentral()
}

dependencies {
    implementation group: 'org.antlr', name: 'antlr4-runtime', version: '4.8'

    testImplementation group: 'junit', name: 'junit', version: '4.12'
}

```


### 通过`ctrl+shift+F10`或者`gralde run`可以看到运行效果