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
6.修改首页，每个首页有差异
- 修改title标签，改为:
`<title><?= '<?php $title="'?>[!--pagetitle--]<?= '";$str="";$cc = explode(",", "$title");if(isset($cc[1])){foreach($cc as $value) {$str.=$_GET ["area"].$value.",";}echo substr($str, 0, -1);} else echo $_GET ["area"].$cc[0] ?>' ?></title>`
- 修改keywords meta,改为:
`<meta name="keywords" content="<?= '<?php $str="";$cc = explode(",", "[!--pagekey--]");if(isset($cc[1])){foreach($cc as $value) {$str.=$_GET ["area"].$value.",";}echo substr($str, 0, -1);} else echo $cc[0] ?>' ?>
" />`
- 找到产品中心,找到形如[e:loop={'select classid,classname,classpath from [!db.pre!]enewsclass where bclassid=2 and showclass=0 order by myorder',0,24,0}]:
```html
<a class="a" href="<?=$public_r[newsurl]?><?=$bqr[classpath]?>/"><?=$bqr[classname]?></a>
在结尾/后面加入
<?= '<?= $_GET["area"]?"area-".$_GET["area"].".html":"" ?>' ?>"><?= '<?= $_GET["area"] ?>' ?>
在<?=$bqr[classname]?>前面加入<?= '<?= $_GET["area"] ?>' ?>
```
- 找到首页展示产品的地方， [e:loop={2,6,0,0,'isgood=1'}]
```html
在<a target="_blank" href="">
```
7.修改产品列表页
- 找到===================== SIDE MENU =====================内页侧边栏
修改a标签`<a class="a" href="<?=$public_r[newsurl]?><?=$bqr[classpath]?>/<?= '<?= $_GET["area"]?"area-".$_GET["area"].".html":"" ?>' ?>"><?= '<?= $_GET["area"] ?>' ?><?=$bqr[classname]?></a>`
- 下面的框里修改a, p标签，分别改为
```html
<a href="<?php if ($_GET ["area"]) {$str = "";$cc = explode("/", "[!--titleurl--]");$last = $cc[count($cc) - 1];$cc[count($cc) - 1] = "area-" . $_GET ["area"] . "-" . $last ;echo implode("/", $cc);} else echo "[!--titleurl--]"?>">
```


