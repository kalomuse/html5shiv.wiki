1.将bower_components文件夹放入网站根目录

- 编辑/bower_components/GetSetMap.php

- 修改66 $product_dir = ''产品目录名字

- 修改67 $website = ''网站地址

2.编辑/e/class/t_function.php

- function sys_ShowListPage 第一行加入$dotype = '.html';

- function sys_ShowListMorePage 第一行加入 $type = '.html';

3.编辑web.configuer, 在<rules>标签内底部加入
```html
<rule name="5" stopProcessing="true">
    <match url="^(e|en|mobile)/(.*)$" ignoreCase="false" />
    <action type="Rewrite" url="{R:1}/{R:2}" />
</rule>
<rule name="1" stopProcessing="true">
    <match url="^(.*)area-(.*)-([0-9]*).html$" ignoreCase="false" />
    <action type="Rewrite" url="{R:1}{R:3}.php?area={R:2}" />
</rule>
<rule name="2" stopProcessing="true">
    <match url="^(.*)area-(.*).html$" ignoreCase="false" />
    <action type="Rewrite" url="{R:1}?area={R:2}" />
</rule>

<rule name="3" stopProcessing="true">
    <match url="^(.*).html$" ignoreCase="false" />
    <action type="Rewrite" url="{R:1}.php" />
</rule>
```

1.后台栏目管理->批量设置栏目属性

- 将栏目后缀改为.php

5.登录后台->系统设置->系统参数设置->首页文件扩展名

- 将.html替换为.php

6.编辑公共模板变量->页面头部
```html
<a href="http://www.nbboye.net">简体中文</a>
<a href="http://en.nbboye.net" style="font-family: 'arial';">English</a>
```
在下面加入
```html
<a href="/bower_components/area.html">企业分站</a>
```
7.修改首页
- 修改title标签，代码参考10.附录Mark3
- 修改keywords meta,改为:
`<meta name="keywords" content="<?= '<?php $str="";$cc = explode(",", "[!--pagekey--]");if(isset($cc[1])){foreach($cc as $value) {$str.=$_GET ["area"].$value.",";}echo substr($str, 0, -1);} else echo $cc[0] ?>' ?>
" />`

- 找到首页下拉显示产品的那个地方，代码参考10.附录Mark1
- 找到首页展示产品的地方，这个地方存在差异性，分为跳转产品列表页或者直接跳具体详情页面

- 跳转产品列表页,代码参考10.附录Mark1

- 跳转详情页，将href=""引号里的内容变成 代码参考10.附录Mark2

8.修改产品列表页

- 修改`<title>`标签，代码参考10.附录Mark3

- 找到产品列表导航的那个地方，代码参考10.附录Mark1

- 找到产品详情的那个地方，这个略微有差异，这个a标签要大改,将href=""引号里的内容变成

```html
<?php if ($_GET ["area"]) {$str = "";$cc = explode("/", "[!--titleurl--]");$last = $cc[count($cc) - 1];$cc[count($cc) - 1] = "area-" . $_GET ["area"] . "-" . $last ;echo implode("/", $cc);} else echo "[!--titleurl--]"?>
```
然后找到产品的名字
在<?=$bqr[classname]?>前面加入<?= '<?= $_GET["area"] ?>' ?>

9.产品内容页

- 修改`<title>`标签，代码参考10.附录Mark3

- 找到产品列表导航和产品详情页，代码分别参考10.附录Mark1, 参考10.附录Mark2

10.附录
Mark1:
```html
<a class="a" href="<?=$public_r[newsurl]?><?=$bqr[classpath]?>/"><?=$bqr[classname]?></a>
在结尾/后面加入
<?= '<?= $_GET["area"]?"area-".$_GET["area"].".html":"" ?>' ?>
在<?=$bqr[classname]?>前面加入<?= '<?= $_GET["area"] ?>' ?>
```

Mark2:
```html
<?= '<?php $title="'.$bqr["titleurl"].'";if ($_GET ["area"]) {$str = "";$cc = explode("/", "$title");$last = $cc[count($cc) - 1];$cc[count($cc) - 1] = "area-" . $_GET ["area"] . "-" . str_replace(".php",".html",$last);echo implode("/", $cc);} else echo str_replace(".php",".html",$title)?>' ?>
```

Mark3:
```html
<title><?php if ($_GET ["area"]) {$str = "";$cc = explode("/", "[!--titleurl--]");$last = $cc[count($cc) - 1];$cc[count($cc) - 1] = "area-" . $_GET ["area"] . "-" . str_replace(".html",".php",$last);echo implode("/", $cc);} else echo str_replace(".html",".php", "[!--titleurl--]")?></title>
```

11.后台发布内容，转换成html后缀
- 进入/e/class/connect.php

- 查询$r[filename].$filetype;

- 将$r[filename].$filetype 改为 $r[filename].'.html';

