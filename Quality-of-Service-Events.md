Convox Rack aims to deliver very reliable development and deployment software. The best way to know if we are hitting reliability targets is by collecting Quality-of-Service (QoS) metrics.

For any system, we need to understand the total number of events, the success and error rates, and the performance or throughput. Like all things convox we aim for the simplest design for the data we need. The structure is:

```go
type Event struct {
	System  string  // cli, api, web
	Event   string  // install, app, build, uninstall
	Elapsed float64 // 706.56918 ms
	Error   error   // nil or fmt.Errorf("InvalidClientTokenId: The security token included in the request is invalid.")
}
```

This can turn into operator logs for real-time tailing, historical searching, and internal metrics:

```
dim#service=api-build count#success=1 measure#elapsed=92883.18ms
dim#service=api-build count#error=1 msg="multipart: NextPart: EOF"
```

This can be reported to an analytics service like Segment → Redshift:

```sql
select
  date_trunc('day', received_at)::date as day,
  sum(case when error is null then 0 else 1 end) as error,
  sum(case when error is null then 1 else 0 end) as success
from
  cli.cli_install
group by
  1
order by
  1;

date       | error | success
-----------+-------+--------
2016-05-13 | 2     | 7
2016-05-14 | 4	   | 10
2016-05-15 | 1	   | 7
2016-05-16 | 0	   | 3
```

Finally API events with errors can be translated into HTTP responses, and backtraces can be emitted to server logs and an error service like Rollbar:

```
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/web.go method=secure.(*Secure).HandlerFuncWithNext-fm line=37
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/controllers/apps.go method=controllers.PromoteAppReleases line=196
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/controllers/middlewares.go method=controllers.ensureHTTPS.func1 line=58
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/controllers/middlewares.go method=controllers.userRoute.func1 line=30
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/controllers/middlewares.go method=controllers.errorHandler.func1 line=71
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/controllers/routes.go method=controllers.UserRoute.ServeHTTP line=21
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/vendor/github.com/gorilla/mux/mux.go method=mux.(*Router).ServeHTTP line=100
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/vendor/github.com/codegangsta/negroni/negroni.go method=negroni.Wrap.func1 line=41
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/vendor/github.com/codegangsta/negroni/negroni.go method=negroni.HandlerFunc.ServeHTTP line=24
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/vendor/github.com/codegangsta/negroni/negroni.go method=negroni.middleware.ServeHTTP line=33
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/vendor/github.com/codegangsta/negroni/negroni.go method=negroni.(middleware).ServeHTTP-fm line=33
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/vendor/github.com/unrolled/secure/secure.go method=secure.(*Secure).HandlerFuncWithNext line=116
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/vendor/github.com/codegangsta/negroni/negroni.go method=negroni.HandlerFunc.ServeHTTP line=24
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/vendor/github.com/codegangsta/negroni/negroni.go method=negroni.middleware.ServeHTTP line=33
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/vendor/github.com/codegangsta/negroni/negroni.go method=negroni.(middleware).ServeHTTP-fm line=33
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/l2met/l2met.go method=l2met.(*L2Met).ServeHTTP line=39
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/vendor/github.com/codegangsta/negroni/negroni.go method=negroni.middleware.ServeHTTP line=33
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=github.com/convox/grid/vendor/github.com/codegangsta/negroni/negroni.go method=negroni.(*Negroni).ServeHTTP line=73
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=/usr/local/go/src/net/http/server.go method=http.serverHandler.ServeHTTP line=2081
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=/usr/local/go/src/net/http/server.go method=http.(*conn).serve line=1472
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 filename=/usr/local/go/src/runtime/asm_amd64.s method=runtime.goexit line=1998
dim#service=web-promote request_id=436a704340ba24e9bfcd73c368a64f54 status=500 method="POST" path="/apps/myapp/releases/RECLKWEQKTJ/promote" count#status5XX=1 measure#elapsed=1026.000ms
```

With this type service success and error event data we can measure and improve QoS across systems.