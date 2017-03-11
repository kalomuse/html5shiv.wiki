1.修改/e/data/dbcache/class1.php
- 将.html替换为.php
2.登录后台->系统设置->系统参数设置->首页文件扩展名
- 将.html替换为.php
3.编辑公共模板变量->页面头部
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
