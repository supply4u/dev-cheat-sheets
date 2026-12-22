# HTTP status codes cheat sheet

**2xx** it worked · **3xx** look elsewhere · **4xx** the request is the problem · **5xx** the server is the problem

## Success

| Code | Name | Use it when |
| --- | --- | --- |
| 200 | OK | The request worked and there's something to return |
| 201 | Created | You made a new resource. Send its address in `Location` |
| 202 | Accepted | The work is queued and will finish later |
| 204 | No Content | It worked and there's no body, such as after a `DELETE` |
| 206 | Partial Content | You're sending the byte range the client asked for |

## Redirects

| Code | Name | Permanent? | Keeps the method? |
| --- | --- | --- | --- |
| 301 | Moved Permanently | Yes | Not always: a `POST` may become a `GET` |
| 302 | Found | No | Not always: a `POST` may become a `GET` |
| 303 | See Other | No | No, always fetched with `GET` |
| 307 | Temporary Redirect | No | Yes |
| 308 | Permanent Redirect | Yes | Yes |

`304 Not Modified` isn't a redirect. It tells the browser its cached copy is still good.

## Client errors

| Code | Name | Use it when |
| --- | --- | --- |
| 400 | Bad Request | The request can't be understood, such as broken JSON |
| 401 | Unauthorized | There's no valid login. Send `WWW-Authenticate` |
| 403 | Forbidden | You know who they are, and they aren't allowed |
| 404 | Not Found | It isn't there, or you don't want to say it is |
| 405 | Method Not Allowed | Wrong method for this address. List the right ones in `Allow` |
| 409 | Conflict | It clashes with the current state, such as a duplicate |
| 410 | Gone | It was removed on purpose and won't be back |
| 413 | Content Too Large | The body is over your limit |
| 415 | Unsupported Media Type | Wrong `Content-Type` |
| 422 | Unprocessable Content | The JSON is valid but the values aren't |
| 429 | Too Many Requests | They hit a rate limit. `Retry-After` can say how long to wait |

## Server errors

| Code | Name | Usually means |
| --- | --- | --- |
| 500 | Internal Server Error | The app crashed or hit an unhandled error. Check its logs |
| 502 | Bad Gateway | The proxy got a bad answer from the app. Is the app running? |
| 503 | Service Unavailable | Overloaded or down for maintenance |
| 504 | Gateway Timeout | The proxy gave up waiting for the app |

## Ones people mix up

- **401 or 403?** If logging in could help, 401. If it wouldn't, 403.
- **400 or 422?** If you can't parse it, 400. If you can parse it but a field is wrong, 422. Plenty of APIs use 400 for both, so just be consistent.
- **404 or 410?** Use 410 only when you know it's gone for good.
- **301 or 308?** For pages, 301 is fine. For APIs that receive `POST`, use 308.

## Check a response yourself

```sh
curl -sI https://example.com                                   # headers only
curl -s -o /dev/null -w '%{http_code}\n' https://example.com   # just the code
curl -sIL https://example.com                                  # follow redirects
```

`-I` sends a `HEAD` request. If a server handles `HEAD` differently, use the second command.

## Read more

- [401 vs 403](https://devarmory.org/guides/http-401-vs-403/)
- [502 vs 503 vs 504](https://devarmory.org/guides/http-502-vs-503-vs-504/)
- [All status codes](https://devarmory.org/http-status-codes/)
