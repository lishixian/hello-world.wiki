引用Wiki语法大全：http://www.18dao.org/Wiki%E8%AF%AD%E6%B3%95%E5%A4%A7%E5%85%A8

{{编辑手册/内容顶部}}

编辑一个[[维客]]页面十分容易。只要点击页面上方的“编辑本页”或右侧的[编辑]链接即可修改该页，或点击“讨论本页”然后再点击“编辑页面”来讨论该页面。点击后您就会看到一个包含那个Wiki页面的可编辑的文字区域。

先将文字复制到您最喜欢的文字编辑器，编辑并检查后再贴回浏览器预览往往更方便。这样做方便你断线后用您的备份档做修改。

== 编辑要点 ==

;开始编辑
:在一个[[MediaWiki]]页面开始编辑，您只需点击“编辑本页”或者边上的“编辑”链接就可以编辑该页面。这将带您进入“编辑页面”：一个文字框。您需要在其中填写维基文字，从而使服务器生成您所期望的网页。

;做个编辑小结
:您应当在编辑完成后写一个简短的[[编辑摘要|编辑摘要]]。您可以使用一些缩略语使其尽量简短，不过应让他人知道您的意图。

;先预览，再保存
:当您大功告成之时，请按预览键以察看您的作品看起来如何——在您作永久修改之前。在您对预览结果满意之前不要保存。在预览过程中您可能会发现许多错误和笔误，这时您就有机会修改而不是留下永久的错误。

==维基标记==

下面表格的左边显示浏览效果。也就是说，要使文字实现像左边列一样的效果，输入右边列的文字就行了。

您或许想在另一个窗口打开本页以做参考。如果您希望实验一下，您可以在[[沙盒|沙盒]]中实验。

参见: [[格式指南]]、[[使用表格]]

===字符格式===

;参见：[[Help:HTML]]
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
! 您所看到的
! 您所输入的
|-
|
''斜体''，'''粗体'''，'''''粗斜体'''''。
*这些是两个或三个单引号，不是双引号。
|
<pre><nowiki>''斜体''，'''粗体'''，'''''粗斜体'''''。
*这些是两个或三个单引号，不是双引号。</nowiki></pre>
|-
|
如果您愿意，您也可使用<b>HTML标记</b>。大多数HTML标记在维基标记中可用。

文本可以有<tt>打字机风格字体（Courier New）</tt>，
同样的字体通常也用作
<code>计算机code</code>.

<strike>删除</strike>，<s>简易删除</s>，或
<u>下划线</u>文字，或者写作
<span style="font-variant:small-caps">
small caps（小号大写）</span>。

X<sup>上标</sup>，X<sub>下标</sub>

<div style="text-align: center;">中间</div>

不可见的注释在下面：
<!-- 注释：一二三四五，上山打老虎 -->
|<pre><nowiki>
如果您愿意，您也可使用<b>HTML标记</b>。大多数HTML标记在维基标记中可用。

文本可以有<tt>打字机风格字体（Courier New）</tt>，
同样的字体通常也用作
<code>计算机code</code>.

<strike>删除</strike>，<s>简易删除</s>，或
<u>下划线</u>文字，或者写作
<span style="font-variant:small-caps">
small caps（小号大写）</span>。

X<sup>上标</sup>，X<sub>下标</sub>

<div style="text-align: center;">中间</div>

不可见的注释在下面：
<!-- 注释：一二三四五，上山打老虎 -->
</nowiki></pre>
|}

===版式===
;参见：[[编辑章节]]
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
! 您所看到的
! 您所输入的
|-
|<!-- 
//注意：
//以下本应输入：
-==一级标题==-

===二级标题===

====三级标题====

//但为了防止被自动编入目录，在本示例中改输入能达到极相似显示效果的：
-->'''<font style="font-size:150%">一级标题</font>'''

'''<font style="font-size:110%">二级标题</font>'''

'''<font style="font-size:100%">三级标题</font>'''
| <pre><nowiki>

==一级标题==

===二级标题===

====三级标题====
*请使用（==）表示一级标题，而不要使用这个（=）
*请勿跳级使用标题（例如一级标题下直接使用三级标题，而没有使用二级标题）
</nowiki></pre>
|-
|
另起一行
会变成一个空格。

但一个空行开始一个新段落。
*在使用列表时，换行会影响版面效果。
| <pre><nowiki>另起一行
会变成一个空格。

但一个空行开始一个新段落。
*在使用列表时，换行会影响版面效果。
</nowiki></pre>
|--
| 您可以在不开始新一段的情况下<br />
另起一行。
*请尽量勿使用这种方式。
| <pre><nowiki>您可以在不开始新一段的情况下<br />
另起一行。
*请尽量不要使用这种方式。</nowiki></pre>
|-
|
*符号列表很不错：
**每一行用一个星号（*）开始
***星号越多，表示列表的层级更深入
****新起一行
表示列表结束
*注意符号必须是新一行的第一个字符。
| <pre><nowiki>
*符号列表很不错：
**每一行用一个星号（*）开始
***星号越多，表示列表的层级更深入
****新起一行
表示列表结束
*注意符号必须是新一行的第一个字符。
</nowiki></pre>
|-
|
#数字列表也不错
##很整齐
##容易理解
| <pre><nowiki>#数字列表也不错
##很整齐
##容易理解</nowiki></pre>
|-
|
*您甚至可以使用混合列表
*#还有层次哦
*#*像这样
| <pre><nowiki>*您甚至可以使用混合列表
*#还有层次哦
*#*像这样</nowiki></pre>
|-
|
;定义列表 : 包含许多定义的列表
;条目 : 条目的定义
;另外一条
:其它的定义
| <pre><nowiki>
;定义列表 : 包含许多定义的列表
;条目 : 条目的定义
;另外一条
:其它的定义
</nowiki></pre>
|-
|
:每一行都可以
::缩进
:::好几层呢
| <pre><nowiki>:每一行都可以
::缩进
:::好几层呢</nowiki></pre>
|-
|
 如果一行的开始是空格那么
 它将会以其原始形式
 出现；
 在一个这样的字体中；
 文字不会自动换行；
 如果结束
这在以下情况下会十分有用：
*粘贴格式化文字；
*数学公式；
*文字艺术；

注意: 这可能会拉长页面，影响阅读。
| <pre><nowiki>
 如果一行的开始是空格那么
 它将会以其原始形式
 出现；
 在一个这样的字体中；
 文字不会自动换行；
 如果结束
这在以下情况下会十分有用：
*粘贴格式化文字；
*数学公式；
*文字艺术；

注意: 这可能会拉长页面，影响阅读。</nowiki></pre>
|-
| 一条水平线将页面分隔成了上面
----
和下面。
| <pre><nowiki>一条水平线将页面分隔成了上面
----
和下面。</nowiki></pre>
|}

===链接===
;参见：[[链接]]
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
!您所看到的
!您所输入的
|-
|
这是一个到名叫[[关于]]的链接，你也可以写作[[关于]]照对不误。因为系统会自动将首字母转换为大写。

但是不能链接自己：[[如何编辑页面]]。
|<pre><nowiki>
这是一个到名叫[[关于]]的链接，
你也可以写作[[关于]]一样正确。
因为系统会自动将首字母转换为大写。
但是不能链接自己：[[如何编辑页面]]。
</nowiki></pre>
|-
|
你可以对链接文字进行样式处理，比如：''[[关于]]''。
|<pre><nowiki>
你可以对链接文字进行样式处理，比如：
''[[关于]]''。
</nowiki></pre>
|-
|
[[Wikipedia:野猪]]页面不存在。你可以点击该链接而创建该页面。
|<pre><nowiki>
[[Wikipedia:野猪]]页面不存在。
你可以点击该链接而创建该页面。
</nowiki></pre>
|-
|
您可以用章节标题来链接到某一章节：
*[[Wikipedia:关于#其它]]；
*[[#编辑要点]]链接到本页这一章节。
如果有几个章节标题相同，你可以加上一个数字。[[#样例3]]就链接到第三个叫“样例”的章节。
|<pre><nowiki>
您可以用章节标题来链接到某一章节：
*[[Wikipedia:关于#其它]]；
*[[#编辑要点]]链接到本页这一章节。
如果有几个章节标题相同，
你可以加上一个数字。
[[#样例3]]就链接到第三个叫“样例”的章节。
</nowiki></pre>
|-
|
链接目标相同，但显示不同：[[Wikipedia:关于|Wikipedia:关关关关于]]。若“|”后没有字符直接以“]]”结束，则保存时链接页面名会被自动添加。
*[[Wikipedia:野猪|野猪]]
*[[Wikipedia:野猪 (消歧义)|野猪]]：注意“()”不是“（）”
*[[Wikipedia:关于#其它|]]：这里没有
|<pre><nowiki>
链接目标相同，但显示不同：
[[Wikipedia:关于|Wikipedia:关关关关于]]。
若“|”后没有字符直接以“]]”结束，
则保存时链接页面名会被自动添加。
*[[Wikipedia:野猪|]]
*[[Wikipedia:野猪 (消歧义)|]]：注意“()”不是“（）”
*[[Wikipedia:关于#其它|]]：这里没有
</nowiki></pre>
|-
|
直接键入URL，即可得到外部链接：
*http://uncyclopedia.org ；
*ftp://uncyclopedia.org ；
*telnet://uncyclopedia.org

或者有一个名称：
*[http://uncyclopedia.org 伪基百科]

或者干脆不要名称：
*[http://uncyclopedia.org]，
*[http://uncyclopedia.org]，
*[http://uncyclopedia.org]（自动编号）
|
<pre><nowiki>
直接键入URL，即可得到外部链接：
*http://uncyclopedia.org ；
*ftp://uncyclopedia.org ；
*telnet://uncyclopedia.org
或者有一个名称：
*[http://uncyclopedia.org 伪基百科]
或者干脆不要名称：
*[http://uncyclopedia.org]，
*[http://uncyclopedia.org]，
*[http://uncyclopedia.org]（自动编号）
</nowiki></pre>
|-
|
使用[[Help:复位向|复位向]]，将用户复位向到其它页面。
|<pre><nowiki>
#REDIRECT [[Wikipedia:野猪]]
</nowiki></pre>
|-
|
[[Help:分类|分类链接]]并不会在字里行间出现，但一旦使用，这个页面就会出现相应的分类：[[Category:帮助文档|{{PAGENAME}}]]

在链接前部加上一个冒号，就能链接到指定分类，而不是将页面加入分类：[[:Category:帮助文档|{{PAGENAME}}]]

图像也是如此：[[Image:Wiki.png]]，[[:Image:Wiki.png]]
|<pre><nowiki>
[[Help:分类|分类链接]]并不会在字里行间出现，
但一旦使用，这个页面就会出现相应的分类：
[[Category:帮助文档|{{PAGENAME}}]]
在链接前部加上一个冒号，
就能链接到制定分类，
而不是将页面加入分类。
[[:Category:帮助文档|{{PAGENAME}}]]
图像也是如此：
[[Image:Wiki.png]]，
[[:Image:Wiki.png]]
</nowiki></pre>
|-
|
要得到一本书的站外书源，你可以使用[[Wikipedia:ISBN|ISBN]]链接，例如：ISBN 0123456789X 。
|
<pre>
<nowiki>
要得到一本书的站外书源，
你可以使用[[Wikipedia:ISBN|ISBN]]链接，
例如：ISBN 0123456789X 。
</nowiki></pre>
|}

===控制语法===
有几种格式控制符能让维基代码不经解释地原样显示出来。
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
! style="width:8em" |
!您所看到的
!您所输入的
|-
|'''&lt;nowiki&gt;'''
|
<nowiki>
nowiki标记将[[维客]]代码忽略。它进行文本格式化：除去换行符和多的空       格。不过它仍然要解释特殊字符：&rarr;
</nowiki>
|<pre><nowiki>
nowiki标记将[[维客]]代码忽略。
它进行文本格式化：除去换行符和多的空       格。
不过它仍然要解释特殊字符：&amp;rarr;
&lt;/nowiki&gt;
</nowiki></pre>
|-
|'''&lt;pre&gt;'''
|
<pre>
pre标记忽略[[维客]]代码。
不过它不格式化文      本。
还要解释特殊字符：&rarr;
</pre>
|<pre><nowiki>
<pre>
pre标记忽略[[维客]]代码。
不过它不格式化文      本。
还要解释特殊字符：&amp;rarr;
</pre>
</nowiki></pre>
|-
|'''前导空格'''
|
前导空格是pre的另一种形式。

 每一行开头来个空格，
 文本就不能         被格式化了。
 但它能解释[[维基]]代码和特殊字符&rarr;
|<pre><nowiki>
前导空格是pre的另一种形式。

 每一行开头来个空格，
 文本就不能         被格式化了。
 但它能解释[[维基]]代码和特殊字符：&amp;rarr;
</nowiki></pre>
|-
|'''列表之内'''
|
#<nowiki>新的一行
被nowiki标记包围在
列表里，不作为列表的结束。
</nowiki><pre><nowiki>
你还可以结合pre和nowiki标记，
但也不影响列表
</nowiki></pre>
#列表仍在继续。
|
<pre><nowiki>
#&lt;nowiki&gt;新的一行
被nowiki标记包围在
列表里，不作为列表的结束。
&lt;/nowiki&gt;<pre>&lt;nowiki&gt;
你还可以结合pre和nowiki标记，
但也不影响列表
&lt;/nowiki&gt;</pre>
#列表仍在继续。
</nowiki></pre>
|}

===多媒体===

这是一个简省的介绍，参见以下以获得更多信息：
* [[图像使用守则]]：怎样上传文件
* [[扩展图像语法]]：了解如何使用图像
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
!您所看到的
!您所输入的
|-
|
图片，包含：

[[Image:Wiki.png|中文维基]]

图片可以加框加标题：

[[Image:Wiki.png|frame|中文维基]]
|<pre><nowiki>
图片，包含：
[[Image:Wiki.png|中文维基]]
图片可以加框加标题：
[[Image:Wiki.png|frame|中文维基]]
</nowiki></pre>
|-
|
使用'''media:'''标记可直接链接到媒体文件的地址。
例如：[[media:Sg_mrob.ogg|一个声音文件]]
|<pre><nowiki>
使用'''media:'''标记可直接链接到媒体文件的地址。
例如：[[media:Sg_mrob.ogg|一个声音文件]]
</nowiki></pre>
|}

===表格===
;参见：[[表格]]
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
!您所看到的
!您所输入的
|-
|
{| border="1" cellspacing="0" cellpadding="5" align="center"
! 这
! 是
|- 
| 个
| 表格
|-
| colspan=2 |
{| border=3
| 表格嵌套
|-
| style="background:#ff3322" | 见否？
|}
|}
|<pre><nowiki>
{| border="1" cellspacing="0" cellpadding="5" align="center"
! 这
! 是
|- 
| 个
| 表格
|-
| colspan=2 |
{| border=3
| 表格嵌套
|-
| style="background:#ff3322" | 见否？
|}
|}
</nowiki></pre>
|}

===数学公式===
;参见：[[数学公式]]
你可使用[[TeX]]标记来生成数学公式。
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
!您所看到的
!您所输入
|-
|
<math>\sum_{n=0}^\infty \frac{x^n}{n!}</math>
|<pre><nowiki>
<math>\sum_{n=0}^\infty \frac{x^n}{n!}</math>
</nowiki></pre>
|}

===特殊字符===
;参见：[[特殊字符]]

注意到[[Mediawiki]]本身就支持[[UTF-8]]，许多特殊字符可直接写入文章，而不是以HTML的形式。
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
!您所看到的
!您所输入的
|-
|
'''变音及重音符号：'''<br>
&Agrave; &Aacute; &Acirc; &Atilde; &Auml; &Aring; <br>
&AElig; &Ccedil; &Egrave; &Eacute; &Ecirc; &Euml; <br>
&Igrave; &Iacute;
&Icirc; &Iuml; &Ntilde; &Ograve; <br>
&Oacute; &Ocirc; &Otilde;
&Ouml; &Oslash; &Ugrave; <br>
&Uacute; &Ucirc; &Uuml; &szlig;
&agrave; &aacute; <br>
&acirc; &atilde; &auml; &aring; &aelig;

&ccedil; <br>
&egrave; &eacute; &ecirc; &euml; &igrave; &iacute;<br>
&icirc; &iuml; &ntilde; &ograve; &oacute; &ocirc; <br>
&otilde;
&ouml; &oslash; &ugrave; &uacute; &ucirc; <br>
&uuml; &yuml;
| <pre><nowiki>
&amp;Agrave; &amp;Aacute; &amp;Acirc; &amp;Atilde; &amp;Auml; &amp;Aring;
&amp;AElig; &amp;Ccedil; &amp;Egrave; &amp;Eacute; &amp;Ecirc; &amp;Euml;
&amp;Igrave; &amp;Iacute; &amp;Icirc; &amp;Iuml; &amp;Ntilde; &amp;Ograve;
&amp;Oacute; &amp;Ocirc; &amp;Otilde; &amp;Ouml; &amp;Oslash; &amp;Ugrave;
&amp;Uacute; &amp;Ucirc; &amp;Uuml; &amp;szlig; &amp;agrave; &amp;aacute;
&amp;acirc; &amp;atilde; &amp;auml; &amp;aring; &amp;aelig; &amp;ccedil;
&amp;egrave; &amp;eacute; &amp;ecirc; &amp;euml; &amp;igrave; &amp;iacute;
&amp;icirc; &amp;iuml; &amp;ntilde; &amp;ograve; &amp;oacute; &amp;ocirc;
&amp;oelig; &amp;otilde; &amp;ouml; &amp;oslash; &amp;ugrave; &amp;uacute;
&amp;ucirc; &amp;uuml; &amp;yuml;</nowiki></pre>
|-
|
'''标点符号：'''<br>
&iquest; &iexcl; &laquo; &raquo; &sect; &para;<br>
&dagger; &Dagger; &bull; &mdash;
| <pre><nowiki>
&amp;iquest; &amp;iexcl; &amp;laquo; &amp;raquo; &amp;sect; &amp;para;
&amp;dagger; &amp;Dagger; &amp;bull; &amp;mdash;</nowiki></pre>
|-
|
'''商业符号：'''<br>
&trade; &copy; &reg; &cent; &euro; &yen; <br>
&pound; &curren;
| <pre><nowiki>
&amp;trade; &amp;copy; &amp;reg; &amp;cent; &amp;euro; &amp;yen;
&amp;pound; &amp;curren;
</nowiki></pre>
|-
| '''希腊字母：''' <br>
&alpha; &beta; &gamma; &delta; &epsilon; &zeta; <br>
&eta; &theta; &iota; &kappa; &lambda; &mu; &nu; <br>
&xi; &omicron; &pi; &rho;  &sigma; &sigmaf; <br>
&tau; &upsilon; &phi; &chi; &psi; &omega;<br>
&Gamma; &Delta; &Theta; &Lambda; &Xi; &Pi; <br>
&Sigma; &Phi; &Psi; &Omega;
| <pre><nowiki>

&amp;alpha; &amp;beta; &amp;gamma; &amp;delta; &amp;epsilon; &amp;zeta;
&amp;eta; &amp;theta; &amp;iota; &amp;kappa; &amp;lambda; &amp;mu; &amp;nu;
&amp;xi; &amp;omicron; &amp;pi; &amp;rho;  &amp;sigma; &amp;sigmaf;
&amp;tau; &amp;upsilon; &amp;phi; &amp;chi; &amp;psi; &amp;omega;
&amp;Gamma; &amp;Delta; &amp;Theta; &amp;Lambda; &amp;Xi; &amp;Pi;
&amp;Sigma; &amp;Phi; &amp;Psi; &amp;Omega;
</nowiki></pre>
|-
|
'''数学符号：'''<br>
&int; &sum; &prod; &radic; &minus; &plusmn; &infin;<br>
&asymp; &prop; &equiv; &ne; &le; &ge; &rarr;<br>
&times; &middot; &divide; &part; &prime; &Prime;<br>
&nabla; &permil; &deg; &there4; &alefsym; &oslash;<br>
&isin; &notin; &cap; &cup; &sub; &sup; &sube; &supe;<br>
&not; &and; &or; &exist; &forall; &rArr; &hArr;
| valign="middle" | <pre><nowiki>

&amp;int; &amp;sum; &amp;prod; &amp;radic; &amp;minus; &amp;plusmn; &amp;infin;
&amp;asymp; &amp;prop; &amp;equiv; &amp;ne; &amp;le; &amp;ge; &amp;rarr;
&amp;times; &amp;middot; &amp;divide; &amp;part; &amp;prime; &amp;Prime;
&amp;nabla; &amp;permil; &amp;deg; &amp;there4; &amp;alefsym; &amp;oslash;
&amp;isin; &amp;notin; &amp;cap; &amp;cup; &amp;sub; &amp;sup; &amp;sube; &amp;supe;
&amp;not; &amp;and; &amp;or; &amp;exist; &amp;forall; &amp;rArr; &amp;hArr;
&amp;rarr; &amp;harr;</nowiki></pre>
|}

===模板===

;参见：[[使用模板|模板]]

'''[[使用模板|模板]]'''是维基标记的重要部分，可以自动将一些内容添加到另一些页面上。模板以<nowiki>{{模板名}}</nowiki>的方式使用。

有些模板有“参数”，以“|”字符分隔。
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
!您所看到的
!您所输入的
|-
|
{{demo}}
|<pre><nowiki>
{{demo}}
</nowiki></pre>
|-
|
此模板有两个参数，生成下划线文字，且鼠标停留其上时，出现的有特定内容的悬浮框。

{{H:title|老虎不吃人，因为没眼神。|一二三四五，上山打老虎。}}
|<pre><nowiki>
此模板有两个参数，生成下划线文字，且鼠标停留其上时，出现的有特定内容的悬浮框。

{{H:title|老虎不吃人，因为没眼神。|一二三四五，上山打老虎。}}
</nowiki></pre>
|}

== 提示与技巧 ==
===页面保护===
;参见[[页面保护方针]]
在某些情况下，页面被保护后，“{{MediaWiki:Editthispage}}”链接被替换为“{{MediaWiki:Viewsource}}”。这样页面就不能被编辑。而对图像的保护则包括对图像及其描述页面的保护。

===编辑冲突===
;参见：[[编辑冲突]]
如果某人与你同时编辑页面并保存时，就会出现编辑冲突。其中许多可被系统自动解决，但有且不能自动的就只能手动解决。你会看到两个文本框，上面是别人的下面是你的，只有上面文本框的内容才会被保存。

===回退===
;参见：[[小修改|回退]]
你可以看到页面以前版本的源文件，这对回退来说很有用，即把页面恢复到早期版本。

===错误信息===
如果你再保存时收到出错信息，你不能保证这是否是真有问题还是再试一遍就好了。你可以重试一遍，如果又出错，打开“我的贡献”页面察看编辑是否生效。

===用你最喜欢的编辑器===
你会发现用你喜欢的文本编辑器来书写会比在干巴巴的文本框里写字舒服得多。这同时也让你可以在编辑时离线。且Google工具栏提供了一个拼写检查工具。比如：

你这样编辑，最好打开编辑页面，复制下源文件在外部编辑器中编辑，完成后再提交。这通常能避免绝大多数编辑冲突。如果你很久以后在编写完成，注意检查其间又没有人做了另外的修改。

===编辑页面的组成===
编辑页面有这些部分：
* 编辑工具栏
* 文本框
* 编辑摘要栏
* 保存、预览等等
* 用于盖页面的模板列表
* 如果设置了的话，预览

===位置不相关代码===
这些对象的作用效果与位置无关：
*[[跨语言链接|跨语言链接]]
*[[页面分类|分类]]
*[[魔术字|魔术字]]<nowiki>__NOTOC__和__FORCETOC__</nowiki>。参见：[[章节]]。

===多种沙盒===
自己的用户子页面也可以作为理所当然的沙盒，又不会出现在沙盒编辑冲突的情况。

== 定制消息 ==

维客人也可以自定义一些页面模板，一般储存的是最常用的重复使用的文字，参见[[快速帮助|页面模板]]。

==参见==
*[[颜色列表]]
*[[保护页面]]
*[[条目编写应注意的主要事项|中文维基百科“条目编辑”应该注意的主要事项]]
{{编辑手册/内容底部}}

