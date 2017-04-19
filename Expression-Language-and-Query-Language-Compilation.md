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
    
# Thymeleaf
Standard Expression Syntax, page17 of usingthymeleaf.pdf<br/>
For more information, Thymeleaf 3.0 doc can be found at http://www.thymeleaf.org/documentation.html
* Simple expressions
    * Variable Expressions: ${ },
      OGNI(Object-Graph Navigation Language) syntax
    * Selection Variable Expressions: *{ },
      evaluates expressons on selected objects rather than on the whole context
      if there is no selected object, *{ } expression degenerates to ${ } expression
      Note: **selected** means the result of an expression using the **th:object** attributes
            it should be used in a subelement of a **th:object** element.
            "*"represents the parent's variable expression

    * Message Expressions: #{ }

    * Link URL Expressions: @{ }, used as value of <a href="HTML_NAME" th:href="@{ }">URL_TEXT</a>
      Different types of URLs:
        * Absolute URLs: http://www.thymeleaf.org
        * Relative URLS:
        * page-relative: i.e. user/login.html
        * context-relative: /itemdetails?id=3 (context name in server will be added automatically), the directory structure is /webapp/WEB-INF/templates/itemdetails.html
        * server-relative: ~/billing.processInvoice (allows calling URLs in another context(application) in the same server)
        * protocol-relative: //code.jquery.com/jquery-2.0.3.min.js
        Note: we can add parameters by using () operator at the end of URL, URL encoding will be automatically performed
    * Fragment Expressions: ~{ },
      Fragment expressions are an easy way to represent fragments of markup(HTML, etc.)
      and move them around templates.
      This allow page writers to replicate them, pass them to other templates as arguments
      The most common use is for fragment insertion using **th:insert** or **th:replace**
      i.e.  <div th:insert="~{commons :: main}">...</div>
            commons: Template name
            main: fragment name
      Note: there are 3 different fragment formats:
        * ~{templateName :: selector}, where selector conforms Markup Selector syntax by the AttoParser library,
                                       practically, it can be the fragment name, like the above example. ~{templateName :: fragmentName}
        * ~{templateName}, include the whole template file
        * ~{::selector} or ~{this :: selector}, include the fragment inside the current template
* Literals
    * Text literals: 'one text', 'Another one!', ...,
          Only ' need to be escaped by \'
    * Number literals: 0, 34, 3.0, 12.3, ...
    * Boolean literals: true, false
    * Null literal: null
    * Literal tokens: one, sometext, main, ...
* Text operations
    * String concatenation: +
    * Literal substitutions: |The name is ${name}|,
          allows for an easy formatting of strings containing values from variables
          without the need to append literals with '...' + '...'
          Note: only *variable expression ${} is allowed inside Literal substitution |...|
* Arithmetic operations
    * Binary operations: +, -, *, /, %,
          these operators can be appliced inside OGNL variables
    * Minus sign (unary operator): -
* Boolean operations:
    * Binary operators: and, or
    * Boolean negation (unary operator): !, not
* Comparisons and equality:
    * Comparators: >, <, >=, <= (gt, lt, ge, le)
    * Equality operators: ==, != (eq, ne)
* Conditional operators:
    * If-then: (if)?(then)
    * If-then-else: (if)?(then):(else)
    * Default: (value)?:(defaultValue)
* Special tokens:
    * No-Operation: _,
          the idea behind this token is to specify that the desired result for an expression is to do nothing
