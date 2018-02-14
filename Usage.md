## Constructing Clients
Construct a new client for the various services to access different parts of the AMV Trafficsoft API.

### xfcd
```java
String baseUrl = "https://www.example.com";
BasicAuth basicAuth = BasicAuthImpl.builder()
    .username("john_doe")
    .password("mysupersecretpassword")
    .build();
    
XfcdClient xfcdClient = TrafficsoftClients.xfcd(baseUrl, basicAuth);
// ...
```

### car-sharing
```java
String baseUrl = "https://www.example.com";
BasicAuth basicAuth = BasicAuthImpl.builder()
    .username("john_doe")
    .password("mysupersecretpassword")
    .build();

CarSharingReservationClient reservationClient = TrafficsoftClients.carSharingReservation(baseUrl, basicAuth);
CarSharingWhitelistClient whitelistClient = TrafficsoftClients.carSharingWhitelist(baseUrl, basicAuth);
// ...
```

### asg-register
```java
String baseUrl = "https://www.example.com";
BasicAuth basicAuth = BasicAuthImpl.builder()
    .username("john_doe")
    .password("mysupersecretpassword")
    .build();
    
AsgRegisterClient asgRegisterClient = TrafficsoftClients.asgRegister(baseUrl, basicAuth);
// ...
```

## Execution
Every method returns a [HystrixCommand](https://netflix.github.io/Hystrix/javadoc/index.html?com/netflix/hystrix/HystrixCommand.html) 
which is essentially a blocking command but provides non-blocking execution if used with `toObservable()`. 
See [Hystrix wiki](https://github.com/Netflix/Hystrix/wiki/How-it-Works#flow2) for more information.

### Non-blocking
Used for asynchronous execution of a request with a callback by subscribing to the Observable.
```java
long contractId = 42;

Action1<OemsResponseRestDto> onNext = oemsResponseRestDto -> {
    log.info("Received: {}", oemsResponseRestDto);
};
Action1<Throwable> onError = error -> {
    log.error("{}", error);
};
Action0 onComplete = () -> {
    log.info("Completed.");
};

myAsgRegisterClient.getOems(contractId)
    .toObservable()
    .subscribe(onNext, onError, onCompleted);
// ...
```

### Blocking
Used for synchronous execution of requests.
```java
long contractId = 42;

OemsResponseRestDto oemsResponseDto = myAsgRegisterClient
    .getOems(contractId)
    .execute();
// ...
```