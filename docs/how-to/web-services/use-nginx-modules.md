---
myst:
  html_meta:
    description: Manage nginx dynamically loaded modules for programming languages, security, and extended web server functionality on Ubuntu.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(use-nginx-modules)=
# How to use nginx modules

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/servers/web-services/use-nginx-modules).
:::

Like other web servers, nginx supports dynamically loaded modules to provide in-server support for programming languages, security mechanisms, and so on. Ubuntu provides a number of these modules as separate packages that are either installed simultaneously with nginx, or can be installed separately. 

## Available modules

nginx will report the modules it has been built with via its `-V` option.  A quick and dirty way to list the available modules is thus:

```{terminal}
:copy:
:user:
:host:
:dir:
nginx -V 2>&1 | tr -- - '\n' | grep _module

http_ssl_module                                                                                                  
http_stub_status_module                                                                                          
http_realip_module                                                                                               
...                                                                                                              
http_image_filter_module=dynamic                                                                                 
http_perl_module=dynamic                                                                                         
http_xslt_module=dynamic                                                                                         
stream_geoip_module=dynamic
```

Many of these modules are built-in and thus are always available with nginx, but some exist as separate packages whose installation status can be checked via `apt`. For example:

```{terminal}
:copy:
:user:
:host:
:dir:
apt policy libnginx-mod-http-image-filter

libnginx-mod-http-image-filter:                                                                                  
  Installed: (none)                                                                                              
  Candidate: 1.24.0-1ubuntu1                                                                                     
  Version table:                                                                                                 
     1.24.0-1ubuntu1 500                                                                                         
        500 http://archive.ubuntu.com/ubuntu mantic/main amd64 Packages
```

`apt` can also be used to install the desired dynamic module:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt install libnginx-mod-http-image-filter

...                                                                                                              
The following NEW packages will be installed:                                                                    
  libnginx-mod-http-image-filter                                                                                 
0 upgraded, 1 newly installed, 0 to remove and 34 not upgraded.                                                  
...                                                                                                              
Triggering nginx reload                                                                                          
...
```

## Enabling and disabling dynamic modules

Dynamic modules are automatically enabled and get reloaded by nginx on installation. If you need to manually disable an installed module, remove its file from the `/etc/nginx/modules-enabled` directory, for example:

```{terminal}
:copy:
:user:
:host:
:dir:
ls /etc/nginx/modules-*

/etc/nginx/modules-available:                                                                                    
                                                                                                                     
/etc/nginx/modules-enabled:                                                                                      
50-mod-http-image-filter.conf
```
```{terminal}
:copy:
:user:
:host:
:dir:
sudo mv /etc/nginx/modules-enabled/50-mod-http-image-filter.conf /etc/nginx/modules-available/
```
```{terminal}
:copy:
:user:
:host:
:dir:
service nginx restart
```

Note that built-in modules cannot be disabled/enabled.

## Configuring modules

The installed configuration file for an nginx module mainly consists of the dynamically-loaded binary library:

```text
## /etc/nginx/modules-enabled/50-mod-http-image-filter.conf
load_module modules/ngx_http_image_filter_module.so;
```

Note that you can also use the `load_module` parameter in your `/etc/nginx/nginx.conf` at the top level, if preferred for some reason.

To use a module for your website, its settings are specified in your server block. For example:

```text
location /img/ {
    image_filter resize 240 360;
    image_filter rotate 180;
    image_filter_buffer 16M;
    error_page   415 = /415.html;
}
```

### Further reading

You've completed the nginx guide! See the following resources for more in-depth information on further extending nginx's capabilities:

* The [nginx documentation](https://nginx.org/en/docs/) provides detailed explanations of configuration directives.

* O'Reilly's nginx cookbook provides guidance on solving specific needs.
