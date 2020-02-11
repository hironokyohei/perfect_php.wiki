# 備忘録

##  **Apacheの設定について**
本来であればDocker側で設定するべきだが、面倒くさいので設定方法をここに記載する。

/etc/apache2/sites-available/000-default.confに以下設定をする。
```
DocumentRoot /var/www/html/applications/web

// ...

<Directory "/var/www/html/applications/web">
    AllowOverride All
</Directory>
```

mod_rewriteを有効にする
```
$ cd /etc/apache2/mods-available/
$ sudo a2enmod rewrite
$ sudo service apache2 restart
```

アパッチの再起動は以下の方法を推奨。普通にやるとコンテナがterminateする。
```
/etc/init.d/apache2 reload
```