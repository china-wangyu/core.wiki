## 控制器 

```
<?php
namespace app\index\ctrl;
use core\lib\ctrl;
class index extends ctrl
{
      public function index()
      {
           $data = '134';
           $this->assign('data',$data);  # 视图传值
           $this->display();    # 显示模板
      }
}
```

### CORE默认使用 `[twig](http://www.twigcn.com/)` 视图模板控件