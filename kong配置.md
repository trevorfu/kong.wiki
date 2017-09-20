一、API
设置api：
curl -i -X POST \
  --url http://localhost:8001/apis/ \
  --data 'name=example-api' \
  --data 'hosts=localhost' \
  --data 'upstream_url=http://httpbin.org'
或者
curl -i -X POST \
  --url http://localhost:8001/apis/ \
  --data 'name=example-api' \
  --data 'uris=/ip' \
  --data 'hosts=example.com' \
  --data 'upstream_url=http://httpbin.org/ip'

浏览器访问：http://localhost:8000/ip，实际请求转发到：http://httpbin.org/ip

检查api：
http://localhost:8001/apis/

删除api：
curl -i -X DELETE localhost:8001/apis/00f90ca9-cf2d-4830-c842-3b90f6cd08af

二、插件
设置plugin：
curl -i -X POST \
  --url http://localhost:8001/apis/example-api/plugins/ \
  --data 'name=key-auth'

检查plugin：
http://localhost:8001/plugins

删除plugin：
curl -i -X DELETE localhost:8001/plugins/00f90ca9-cf2d-4830-c842-3b90f6cd08af

三、用户
设置consumer：
curl -X POST http://locahost:8001/consumers/ \
  --data "username=user001" \
  --data "custom_id=person001"

检查consumer：
http://localhost:8001/consumers

删除consumer：
curl -i -X DELETE localhost:8001/consumers/00f90ca9-cf2d-4830-c842-3b90f6cd08af
