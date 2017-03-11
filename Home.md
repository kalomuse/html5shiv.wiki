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
替换为
```html
<a href="http://www.nbboye.net">简体中文</a>
<a href="http://en.nbboye.net" style="font-family: 'arial';">English</a>
<a href="/bower_components/area.html">企业分站</a>
```
6.修改首页，产品列表，产品详情
- 修改title标签，改为:
`<title><?= '<?php $title="'?>[!--pagetitle--]<?= '";$str="";$cc = explode(",", "$title");if(isset($cc[1])){foreach($cc as $value) {$str.=$_GET ["area"].$value.",";}echo substr($str, 0, -1);} else echo $_GET ["area"].$cc[0] ?>' ?></title>`
- 修改keywords meta,改为:
`<meta name="keywords" content="<?= '<?php $str="";$cc = explode(",", "[!--pagekey--]");if(isset($cc[1])){foreach($cc as $value) {$str.=$_GET ["area"].$value.",";}echo substr($str, 0, -1);} else echo $cc[0] ?>' ?>
" />`

