```yaml
version: '2'

services:
  mysql:
    image: bitnami/mysql:8.0
    volumes:
      - .\mysql:/bitnami/mysql/data
    environment:
      - ALLOW_EMPTY_PASSWORD=yes
  craftcms:
    build: ..\Documents\Workspace\a-design-website\cms
    depends_on: 
      - mysql
    ports:
      - 9000:9000
  nginx:
    image: bitnami/nginx:latest
    depends_on:
      - craftcms
    ports:
      - 80:8080
      - 443:8443
    volumes:
      - .\nginx.conf:/opt/bitnami/nginx/conf/server_blocks/myapp.conf
```