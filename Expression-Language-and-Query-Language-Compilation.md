# This page is used to document expression syntaxes that do not have IDE lint/hint support

# JSP 
* Scriptlet: **<% %>**, normal java code

* Directives: **<%@ %>**, container translation instructions
    * page directive: defines page-specific properties, <br/>
      e.g. **<%@  page import="foo.*" session="false" %>**
    * taglib directive: defines tag libraries available to the JSP, <br/>
      e.g. **<%@ taglib tagdir="/WEB-INF/tags/XXX" prefix="XXX" %>**
    * include directive: defines text and code that gets added into the current page, <br/>
      e.g. **<%@ include file="XXX.html" %>**<br/>
      This lets you build reusable chunks(like a standard page heading or navigation bar<br/>
      that can be added to each page without having to duplicate all that code in each JSP

* Declarations: **<%! %>**<br/>
Declarations are for declaring members(variables & methods) of generated servlet class<br/>
this is added outside the generated service() method,<br/>
which means you can declare both static variables and methods<br/>
note in the tag, ";" should be pended in the end

* Java expression: **<%= %>**, prints out result between tags(which is used as println()'s argument)<br/>
note in the tag, there should be no tailing ";"

* EL: Syntax: **${ }**<br/>
It is bad to write Java code in JSP,<br/>
to avoid this, we should write EL in the JSP pages and use it to call Java method somewhere else.

* Actions: 
    * Standard Action: <br/>
      e.g. **<jsp:include page="xxx.jsp">**
    * Other Action: <br/>
      e.g. **<c:set var="rate" value=32>**

# SpEL(Spring Expression Language)
Syntax: **${@myBean.doSomething()}**<br/>
Usage Location: 

# HQL(Hibernate Query Language)
Syntax: <br/>
Usage Location: 

# Gradle 
* Syntax **$VARIALBE_NAME**, Location: build.gradle's " " style string
* 在build.gradle， 以'NAME'格式声明的变量， 会被gradle的parsing缓存， 在整个顺序parsing结束后才会被查询，所以这样使用的变量或方法不用按顺序定义

# Bash Shell 
* **Arithmetic expansion** syntax: **$((expression))** <br/>
  performs arithmetic operations<br/>
* **Brace expansion** syntax: **{PATTERN{NESTED_PATTERN}}**<br/> 
  used as a section of a command line. and expands to a sequence of outputs conforming the above pattern
* **Parameter expansion** syntax: **$PARAMETER_NAME**<br/>
  shell expands this symbol with the value of this variable
* **Command substitution** syntax: **$(COMMAND_WITH_ARGUMENTS)** or older version 'COMMAND_WITH_ARGUMENTS'<br/>
  allows user to use output of the command as an substitution
* **Quoting**
  * **Double Quote  " "**: parameter expansion, arithmetic expansion and command substitution are still available, use backslash(\) to escape special meanings, i.e. "$", "!", "&", "\"
  * **Single Quote ' '**: all expansions are escaped. 
    

