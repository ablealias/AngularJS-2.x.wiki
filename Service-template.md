# How to create a simple service
````
import { Injectable } from '@angular/core'
import { HttpClient } from '@angular/common/http'

@Injectable()
export class ApiService{
   constructor(private http: HttpClient) {}
   postQuestion(question){
      this.http.post('apiurl',question).subscribe(res => {
           console.log(res)
        });
   }
}
````
