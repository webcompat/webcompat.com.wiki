## Short Introduction

* GitHub is used for [recording issues](https://github.com/webcompat/web-bugs)
* Flask for the main backend operation
* A layer of JavaScript to handle the JSON data

The simplified graphical version looks  [a bit like this][1]:

![http-diagram](https://user-images.githubusercontent.com/505230/27957684-7bda8f00-635a-11e7-9c4f-c3ee83fef788.png)


[1]: http://www.plantuml.com/plantuml/uml/VP2n3e9044Hxlc939OMXjp1e8reHf30n580RWN1tUBj8-7k14BWOiPytRtOzuaHp8ohhg5LBg66xXnRJJ8awuHtuKHH0YAy6YU6UTd2vWfAGLGLAZgqvEM1JmmnHhIGXR78MbPiHkIMvXKYUI8vfivUIGt2s9_pcXt-yNynOSohORrApm-I3ZdCbUzA8hTkNyIKfwVpohLqx0ePocDtdtgXZoqFvw7_z0G00

```
@startuml
Browser -> webcompat: HTTP Request [by JS on client]
webcompat -> Browser: HTTP Response (html/css/js/images)
Browser -> "webcompat API": HTTP XHR Request [by JS on client]
"webcompat API" -> "GitHub API": HTTP Request [by Python]
"GitHub API" -> "webcompat API": HTTP Response (json)
"webcompat API" -> Browser: HTTP Response (json) [by Python on server]
@enduml
```

See also https://github.com/webcompat/webcompat.com/issues/2525#issuecomment-403676858

## Webhook
@@explain how we use webhooks@@

## Webcompat-bot
@@explain the webcompat-bot role@@


## Flask + JS
@@explain the way the page is rendered@@