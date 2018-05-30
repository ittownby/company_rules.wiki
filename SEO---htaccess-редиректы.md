# Собраны основные частоиспользуемые правила редиректов

Для понимания работы необходимо ознакомится с док-ей по работе веб сервера apache по ссылке:
[Link 1](https://code.tutsplus.com/tutorials/an-in-depth-guide-to-mod_rewrite-for-apache--net-6708)
[Link 2](https://www.addedbytes.com/blog/url-rewriting-for-beginners)

Правила описываем или до блока битриксовых редиректов(с www и https) или после(межстраничные редиректы). Желательно перед блоками наших редиректов писать комментарий вида: 

> #===== Ittown redirects start ===== 

после окончания 

> #===== Ittown redirects end =====

Ниже приведу примеры частоиспользуемых правил:

Переадресация всех страниц сайта на определенную(в данном случае на index.html)
```
RewriteCond %{REQUEST_URI} !^/robots.txt
RewriteCond %{REQUEST_URI} !^/index.html
RewriteRule ^(.*)$ /index.html [L,R=302]
```
Переадресация на https версию сайта
```
RewriteCond %{SERVER_PORT} ^80$ [OR]
RewriteCond %{HTTP} = on
RewriteRule ^(.*)$ https://hostname.by/$1 [R=301,L]
```

Переадресация на версию сайта без www
```
RewriteCond %{HTTP_HOST} ^www\.(.*)$ [NC]
RewriteRule ^(.*)$ https://hostname.by/$1 [R=301,L]
```

Редирект на страницы сайта с / на конце если это не физический файл
```
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_URI} !(.*)/$
RewriteRule ^(.*[^/])$ $1/ [L,R=301]
```

Правила исключающие определенные страницы и урлы
```
RewriteCond %{REQUEST_URI}          !^/catalog/compare\.php$
RewriteCond %{REQUEST_URI}          !^/company/news/*\.php$
```

Правила попадающие под маску по урл
```
RewriteCond %{REQUEST_URI}          ^/catalog/compare\.php$
RewriteCond %{REQUEST_URI}          ^/company/news/(.*)\.php$
```

Редирект 301 на страницу при урл
```
Redirect 301 /catalog/dlya_karkasnogo_stroitelstva/289/ https://hostname.by/catalog/dlya_karkasnogo_stroitelstva/ocb_3_kronospan_2500_1250_9mm/
```
альтернатива
```
RewriteRule ^old-url\.html$ /new-url.html [R=301,L]
```

Установка обработчика страницы ответа при статусе 404
```
ErrorDocument 404 /404.php
```