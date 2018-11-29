# How to create a simple service
````
import { Injectable } from '@angular/core'
import { HttpClient } from '@angular/common/http'

@Injectable()
export class ApiService{

   constructor(private http: HttpClient) {}

    // this function will return an HttpResponse Observable
    postQuestion(question):Observable<HttpResponse<IQuestion>>{        
       return this.http.post<IQuestion>('http://localhost:5000/api/questions',question,{observe: 'response'})       
    } 

    // This function return a Question array observable
    getQuestions():Observable<IQuestion[]> {
        let apiUrl = 'http://localhost:5000/api/questions';
        return this.http.get<IQuestion[]>(apiUrl)
        .pipe(map(res => res));            
    } 
}
````
finally add this service in to _app.module.ts_ _**providers**_ section
````
providers: [ApiService],
````
## How to consume the Service functions?
First, import the service into the component where need to consume.
`import { ApiService } from 'src/services/api.service';`

Then,inject the service into component constructor 
` constructor(private api:ApiService){}`

finally, call the service functions like,
`this.api.postQuestion(question).subscribe();`
