数据库连接失败，请检查数据库配置:/config/config.php，出现这个问题，正常是数据库的配置文件缺失，或是配置文件里面的数据库相关信息不正确导致的。请安如下步骤检查下。看看问题是否还存在：

1、检查下config目录下的config.php是否存在，如果没有config.php文件，，就把config文件夹下其他文件清空install.link删掉。然后访问install.php重新安装，请确保，config目录是可写入的状态。

2、如果config.php文件存在，那就检查下相关的用户名，密码等信息是否正确。

$BJCMS_CONFIG['db']['host'] = '此处为链接地址，正常是localhost或是127.0.0.1';
$BJCMS_CONFIG['db']['username'] = '数据库用户名;
$BJCMS_CONFIG['db']['password'] = '数据库密码';
$BJCMS_CONFIG['db']['port'] = '端口号，默认3306';
$BJCMS_CONFIG['db']['database'] = '数据库名称';