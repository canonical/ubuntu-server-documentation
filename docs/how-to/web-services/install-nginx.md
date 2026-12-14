---
myst:
  html_meta:
    description: Install nginx HTTP server on Ubuntu as a powerful alternative to Apache for high-performance web services and applications.
---

<!--
This page was synced with its new version in the new OS docs on Dec 11 2026.
Please do not make any further edits to this page.
Propose any changes to the contents of this page against the OS docs directly:
https://ubuntu.com/os/docs/latest/
-->

(install-nginx)=
# How to install nginx

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/servers/web-services/install-nginx).
:::

The nginx HTTP server is a powerful alternative to {ref}`Apache <install-apache2>`. In this guide, we will demonstrate how to install and use nginx for web services.

## Install nginx

To install nginx, enter the following command at the terminal prompt:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo apt update && sudo apt install nginx
```

This will also install any required dependency packages, and some common mods for your server, and then start the nginx web server.

### Verify nginx is running

You can verify that nginx is running via this command:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo systemctl status nginx

  ● nginx.service - A high performance web server and a reverse proxy server
       Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
       Active: active (running) since Sun 2023-08-20 01:04:22 UTC; 53s ago
         Docs: man:nginx(8)
      Process: 28210 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_process on; (code=exited, status=0/SU\
    CCESS)                                                                                                               
      Process: 28211 ExecStart=/usr/sbin/nginx -g daemon on; master_process on; (code=exited, status=0/SUCCESS)
     Main PID: 28312 (nginx)
        Tasks: 13 (limit: 76969)
       Memory: 13.1M
          CPU: 105ms
       CGroup: /system.slice/nginx.service
               ├─28312 "nginx: master process /usr/sbin/nginx -g daemon on; master_process on;"
               ├─28314 "nginx: worker process" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" ""
               ...
```

### Restarting nginx

To restart nginx, run:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo systemctl restart nginx
```

### Enable/disable nginx manually

By default, Nginx will automatically start at boot time.  To disable this behavior so that you can start it up manually, you can disable it:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo systemctl disable nginx
```

Then, to re-enable it, run:

```{terminal}
:copy:
:user:
:host:
:dir:
sudo systemctl enable nginx
```

### The default nginx homepage

A default nginx home page is also set up during the installation process. You can load this page in your web browser using your web server's IP address; http://<i>your_server_ip</i>.

The default home page should look similar to:

```text
                                                                                        Welcome to nginx!        
                                              Welcome to nginx!

If you see this page, the nginx web server is successfully installed and working. Further configuration is
required.

For online documentation and support please refer to nginx.org.
Commercial support is available at nginx.com.

Thank you for using nginx.
```

### Setting up nginx

For more information on customizing nginx for your needs, see these follow-up guides:

  * Part 2: {ref}`How to configure nginx <configure-nginx>`
  * Part 3: {ref}`How to use nginx modules <use-nginx-modules>`


### Further reading

  * The [nginx documentation](https://nginx.org/en/docs/) provides detailed explanations of configuration directives.

  * O'Reilly's nginx cookbook provides guidance on solving specific needs
