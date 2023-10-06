## prerequirment
⚠️ 需要已经安装好docker docker-compose，再进行以下步骤
## 1. 保存以下内容到 docker-compsoe.yml
```
version: '3'
services:
  frontend:
    image: sherlockouo/xtify-music-web:latest
    ports:
      - 2222:80
    networks:
      - mynetwork
  backend:
    image: sherlockouo/xtify-music-server:latest
    ports:
      - 35530:35530
    networks:
      - mynetwork
networks:
  mynetwork:
```
## 2. 在保存上面文件的目录下，执行以下命令
`docker-compose up -d `