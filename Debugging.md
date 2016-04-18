## Tail all container logs directly from Docker

```bash
convox api get /instances | jq -r .[].id | xargs -I{} -L1 -P 20 convox instances ssh {} 'docker ps | egrep -v "CONTAINER|convox/|amazon/" | cut -d" " -f1 | xargs -L1 -P 20 docker logs --since=5m --follow' ; convox api get /instances | jq -r .[].id | xargs -I{} -L1 -P 20 convox instances ssh {} 'pkill -f "docker logs"'
```