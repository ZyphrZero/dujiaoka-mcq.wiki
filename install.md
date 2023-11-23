## 安装

先看完原版的教程再看下面的 - [2.x版本宝塔安装教程](https://github.com/assimon/dujiaoka/wiki/2.x_bt_install)

1. 修改.env中的配置
2. 如果根目录有composer.lock则删除，根目录执行`composer install`安装依赖
3. 根目录下执行命令 `php artisan key:generate`生成APP_KEY
4. 根目录下执行命令 `php artisan storage:link`生成符号链接，目的是通过 URL 访问存储在 `storage/app/public` 目录中的文件，
(如果创建软链接时出现错误，请在 PHP.ini 中查找 disable_functions= 把 symlink 删掉)
5. 进入.env中设定的域名开始安装流程 