代码说明:
```html
<?= '<?= $_GET["area"]?"area-".$_GET["area"].".html":"" ?>' ?>    \\产品列表href地区代码
<?= '<?= $_GET["area"] ?>' ?>                                     \\产品名称地区代码
//产品列表产品内容tilte代码
<?= '<?php $title="'.$bqr["titleurl"].'";if ($_GET ["area"]) {$str = "";$cc = explode("/", "$title");$last = $cc[count($cc) - 1];$cc[count($cc) - 1] = "area-" . $_GET ["area"] . "-" . $last ;echo implode("/", $cc);} else echo "$title"?>' ?>
//首页header替换代码
<?= '<?php $title="'?>[!--pagetitle--]<?= '";$str="";$cc = explode(",", "$title");if(isset($cc[1])){foreach($cc as $value) {$str.=$_GET ["area"].$value.",";}echo substr($str, 0, -1);} else echo $_GET ["area"].$cc[0] ?>' ?>
```
1.修改/e/data/dbcache/class1.php

- 将.html替换为.php

2.编辑/e/class/t_function.php

- function sys_ShowListPage 第一行加入$dotype = '.html';

- function sys_ShowListMorePage 第一行加入 $type = '.html';

3.将bower_components文件夹放入网站根目录

- 编辑/bower_components/GetSetMap.php

- 修改66 $product_dir = ''产品目录名字

- 修改67 $website = ''网站地址

4.登录后台->系统设置->系统参数设置->首页文件扩展名

- 将.html替换为.php

5.编辑公共模板变量->页面头部
```html
<a href="http://www.nbboye.net">简体中文</a>
<a href="http://en.nbboye.net" style="font-family: 'arial';">English</a>
```
在下面加入
```html
<a href="/bower_components/area.html">企业分站</a>
```
6.修改首页
- 修改title标签，改为:
`<title><?= '<?php $title="'?>[!--pagetitle--]<?= '";$str="";$cc = explode(",", "$title");if(isset($cc[1])){foreach($cc as $value) {$str.=$_GET ["area"].$value.",";}echo substr($str, 0, -1);} else echo $_GET ["area"].$cc[0] ?>' ?></title>`
- 修改keywords meta,改为:
`<meta name="keywords" content="<?= '<?php $str="";$cc = explode(",", "[!--pagekey--]");if(isset($cc[1])){foreach($cc as $value) {$str.=$_GET ["area"].$value.",";}echo substr($str, 0, -1);} else echo $cc[0] ?>' ?>
" />`

- 找到首页下拉显示产品的那个地方
Mark1
```html
<a class="a" href="<?=$public_r[newsurl]?><?=$bqr[classpath]?>/"><?=$bqr[classname]?></a>
在结尾/后面加入
<?= '<?= $_GET["area"]?"area-".$_GET["area"].".html":"" ?>' ?>"><?= '<?= $_GET["area"] ?>' ?>
在<?=$bqr[classname]?>前面加入<?= '<?= $_GET["area"] ?>' ?>
```

- 找到首页展示产品的地方，这个地方存在差异性，分为跳转产品列表页或者直接跳具体详情页面

- - 跳转产品列表页,和Mark1的代码一个样

- - 跳转详情页，这个a标签要大改,将href=""引号里的内容变成
```html
<?= '<?php $title="'.$bqr["titleurl"].'";if ($_GET ["area"]) {$str = "";$cc = explode("/", "$title");$last = $cc[count($cc) - 1];$cc[count($cc) - 1] = "area-" . $_GET ["area"] . "-" . $last ;echo implode("/", $cc);} else echo "$title"?>' ?>
```
然后找到产品的名字
在<?=$bqr[classname]?>前面加入<?= '<?= $_GET["area"] ?>' ?>

7.修改产品列表页
- 
修改a标签`<a class="a" href="<?=$public_r[newsurl]?><?=$bqr[classpath]?>/<?= '<?= $_GET["area"]?"area-".$_GET["area"].".html":"" ?>' ?>"><?= '<?= $_GET["area"] ?>' ?><?=$bqr[classname]?></a>`
- 下面的框里修改a, p标签，分别改为
```html
<a href="<?php if ($_GET ["area"]) {$str = "";$cc = explode("/", "[!--titleurl--]");$last = $cc[count($cc) - 1];$cc[count($cc) - 1] = "area-" . $_GET ["area"] . "-" . $last ;echo implode("/", $cc);} else echo "[!--titleurl--]"?>">
```


