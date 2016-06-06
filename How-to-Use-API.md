## Make curl request to the server the given API URLs with the request data, and server will return response.

*POST image

```
curl -i -X POST -d '{"image":"base64ImageString"}'
    http://localhost/my-rest-api/api/images

HTTP/1.1 201 Created
Date: Tue, 21 Jul 2015 07:15:09 GMT
Server: Apache/2.2.22 (Unix) DAV/2
Content-Length: 75
Content-Type: text/html; charset=UTF-8

{"status":"OK","data":{"name":"my-image","createdBy":"owner","createdAT":1977,"id":"234"}}
```


*Crop image

```
curl -i -X PUT -d '{"xCordinate": 0,"yCordinate": 0,"size": 12,"width": 15, "height": 15 }'
    http://localhost/my-rest-api/api/images/234

HTTP/1.1 201 Created
Date: Tue, 21 Jul 2015 07:15:09 GMT
Server: Apache/2.2.22 (Unix) DAV/2
Content-Length: 75
Content-Type: text/html; charset=UTF-8

{"status":"OK","data":{"name":"my-image","createdBy":"owner","createdAT":1977,"id":"234"}}
```

*Delete image
```
curl -i -X DELETE http://localhost/my-rest-api/api/image/234

HTTP/1.1 200 OK
Date: Tue, 21 Jul 2015 08:49:29 GMT
Server: Apache/2.2.22 (Unix) DAV/2
Content-Length: 15
Content-Type: text/html; charset=UTF-8

{"status":"OK"}
```