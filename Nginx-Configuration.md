Example NGINX configuration:

```
    location /tesseract-ui {
        alias   /home/deploy/tesseract-ui/dist;
        index  index.html index.htm;
    }
```