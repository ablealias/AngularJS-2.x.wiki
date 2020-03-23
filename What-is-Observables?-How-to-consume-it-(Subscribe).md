# Observables 

_**Observables are lazy collections of multiple values over time.**_

**What mean by lazy observables**

You could think of lazy observables as newsletters. For each subscriber a new newsletter is created. They are then only sent to those people, and not to anyone else.

**Observables can have multiple values over time**

Now if you keep that subscription to the newsletter open, you will get a new one every once and while. The senders decide when you get it but all you have to do just wait until it comes straight to your inbox.

**How Observables differences from Promises**

If you come from the world of promises this is a key difference as promises always return only one value. Another thing is that observables are cancelable. If you don’t want your newsletter anymore, you unsubscribe. With promises this is different, you can’t cancel a promise. If the promise is handed to you, the process that will produce that promise’s resolution is already underway, and you generally don’t have access to prevent that promise’s resolution from executing.

### Push vs pull
A key thing to understand when using observables is that observables push. Push and pull are two different ways that describe how a _data producer_ communicates with the _data consumer_.

**Pull**

When pulling, the data consumer decides when it get’s data from the data producer. The producer is unaware of when data will be delivered to the consumer.

Every javascript function uses the pull. The function is a Producer of data, and the code that calls the function is consuming it by “pulling” out a single return value from its call.

**Push**

When pushing, it works the other way around. The data producer (the creator of the newsletter) decides when the consumer (the subscriber to the newsletter) gets the data.

Promises are the most common way of push in JavaScript today. A promise (the producer) delivers a resolved value to registered callbacks (the consumers), but unlike functions, it is the promise which is in charge of determining precisely when that value is “pushed” to the callbacks.

Observables are a new way of pushing data in JavaScript. An observable is a Producer of multiple values, “pushing” them to subscribers.

### Observables in Angular

If you start using Angular you will probably encounter observables when setting up your HTTP requests. So let’s start there.
````
import { Observable } from "rxjs/Rx"
import { Injectable } from "@angular/core"
import { Http, Response } from "@angular/http"

@Injectable()
export class HttpClient {

    constructor(
        public http: Http
    ) {}

    public fetchUsers() {
        return this.http.get("/api/users").map((res: Response) => res.json())
    }
}
````
We have now created a simple `HttpClient service` with a `fetchUsers method` that returns an observable. We probably like to display the users in some sort of list, so let’s do something with this method. Since this method returns an observable we have to subscribe to it. In Angular we can subscribe to an observable in two ways:

**Manner 1:**

We subscribe to an observable in our template using the async pipe($). _**The benefit of this is that Angular deals with your subscription during the lifecycle of a component**_. Angular will automatically subscribe and unsubscribe for you. Don’t forget to import the “_**CommonModule**_” into your module, as the async pipe will be exposed from that.

````
import { Component } from "@angular/core"
import { Observable } from "rxjs/Rx"

// client
import { HttpClient } from "../services/client"

// interface
import { IUser } from "../services/interfaces"

@Component({
    selector: "user-list",
    templateUrl:  "./template.html",
})
export class UserList {

    public users$: Observable<IUser[]>

    constructor(
        public client: HttpClient,
    ) {}

    // do a call to fetch the users on init of component
    // the fetchUsers method returns an observable
    // which we assign to the users$ property of our class
    public ngOnInit() {
        this.users$ = this.client.fetchUsers()
    }
}
````
_**Please note the dollar sign. Using the dollar sign in the name of a variable that is observable, is considered best practice. This way it’s easy to identify if your variable is an observable or not.**_

**Manner 2:**

We subscribe to the observable ourselves using the actual _**subscribe()**_ method. This can be handy if you would first like to do something with the data before displaying it. The downside is that you have to manage the subscription yourself.

````
import { Component } from "@angular/core"

// client
import { HttpClient } from "../services/client"

// interface
import { IUser } from "../services/interfaces"

@Component({
    selector: "user-list",
    templateUrl:  "./template.html",
})
export class UserList {

    public users: IUser[]

    constructor(
        public client: HttpClient,
    ) {}

    // do a call to fetch the users on init of component
    // we manually subscribe to this method and take the users
    // in our callback
    public ngOnInit() {
        this.client.fetchUsers().subscribe((users: IUser[]) => {

            // do stuff with our data here.
            // ....

            // asign data to our class property in the end
            // so it will be available to our template
            this.users = users
        })
    }
}
````
### Creating an observable

First import _**rxjs**_ library to component
`import { Observable, Subscription } from 'rxjs';`

then create a _**Subscription**_ variable.

`subs: Subscription;`

then create the Observable 

````
    observable = new Observable((observer) =>{
        let result: messages[] = [
            { Id: 0, Message: 'CId' },
            { Id: 1, Message: 'Modified By' },
            { Id: 2, Message: 'Modified Date' }
        ];
        observer.next(result); 
        observer.complete();
    })
````
then Subscribe the observable

````
       this.subs = this.observable.subscribe((data)=>{
            console.log(data); // users array display
          });   
          this.subs.unsubscribe();
````
**Executing observables**

The code inside an observables represents the execution of the observables. On the parameter that was given when creating the observable there are three functions available to send data to the subscribers of the observable:

* “_**next**_”: sends any value such as Numbers, Arrays or objects to it’s subscribers.
* “_**error**_”: sends a Javascript error or exception
* “_**complete**_”: does not send any value.
Calls of the next are the most common as they actually deliver the data to it’s subscribers. During observable execution there can be an infinite calls to the observer.next(), however when _**observer.error()**_ or _**observer.complete()**_ is called, the execution stops and no more data will be delivered to the subscribers.

[for more info...](https://rxjs.dev/guide/observable)