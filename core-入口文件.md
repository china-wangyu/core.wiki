### 应用入口文件 

        
        define('APP',    'app');    # 应用名称
        define('DEBUG', True);      # 是否开启报错
        
        require_once './core/start.php';  # 加载框架系统运行文件
        
### 如需新建web应用，只需要新建一个文件入口文件，配置上面常量和引入系统运行文件就OK，

### 新建的web应用系统会自动创建相关目录和文件。
