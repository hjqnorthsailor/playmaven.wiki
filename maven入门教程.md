# maven入门教程

***

> 本次教程是对maven的入门介绍，之前看过一些关于maven的入门介绍，多数晦涩难懂，很多刚入门的学员望而却步。本文将根据本人对maven的理解，带领大家理解maven的基本原理，掌握maven的运用。
### 一、从手动构建项目说起
在我看来，每次技术的更新，其实都是为了解决之前的痛点。在没有IDE工具出现之前，前人是怎样构建项目的呢？
新建HelloWorld
```
public class HelloWorld {
	 public static void main(String[] args) {
		System.out.println("HelloWorld");
	}
}
```
通过javac HelloWorld.java 指令，利用JDK对代码进行编译，将会发现多出一个HelloWorld.class的文件。执行java HelloWorld，就可以执行其中的main方法并正确打印出结果。
```
E:\eclipsecode>java HelloWorld
HelloWorld
```
以上代码可以顺利执行的前提条件是我们正确设置了CLASSPATH环境变量(CLASSPATH环境变量是Java程序解释类文件时所使用的加载路径，一般设置为".",表示当前路径)
随着业务复杂度的增加，我们需要用包来分类管理不同的类，同时也需要引用一些系统的jar包及第三方的jar包，使用命令的方式显得越来越繁杂，这时候集成开发工具应运而生了，经过长期的发展，其中有代表性的有Eclipse以及IntelliJ IDEA
### 二、集成开发工具为我们做了什么
这里我们以Eclipse为例，new - Dynamic web project 新建一个动态web工程
* ![](http://ww4.sinaimg.cn/large/0060lm7Tly1fncrm47s0ej309d08fglr.jpg)
* 跟命令方式构建项目不同，集成开发工具定义了自己的项目模板，我们只需要遵守相关规范，就可以快速的构建项目，把精力投入到代码编写当中去。在此项目下，我们需要将第三方jar包拷贝到WEB-INF下的lib文件夹下，就完成了第三方库的引用。但是，随着环境的复杂度增加，一些棘手的问题就显现出来了。  
1、平时我们开发项目时，一般都是一个项目就是一个工程。我们划分模块时，都是使用package来进行划分。但是，当项目很大时，有很多子模块时，即使是package来进行划分，也是让人眼花缭乱。  
2、同样的jar包重复出现在不同的工程中，一方面浪费空间，同时也让工程臃肿。  
3、如果jar包都到各个官网网站下载，会浪费很多时间，而且可能不全。
4、一个jar包依赖的其他jar包可能没导入到项目而导致项目跑不起来。
5、版本冲突引发的一些列问题  
怎样解决以上的问题呢？下面引入我们的主题————Maven


 


 

