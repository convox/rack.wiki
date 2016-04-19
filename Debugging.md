## Tail all container logs directly from Docker

```bash
convox api get /instances | jq -r .[].id | xargs -I{} -L1 -P 20 convox instances ssh {} \
  'docker ps | egrep -v "CONTAINER|convox/|amazon/" | cut -d" " -f1 | xargs -I% -P20 sh -c "docker logs --follow --since=5m % 2>&1 | sed -e \"s/^/{} % | /\""' ; \
convox api get /instances | jq -r .[].id | xargs -I{} -L1 -P 20 convox instances ssh {} \
  'pkill -f "docker logs"'
```