### **Scenario**

I have a common Component for showing Alert messages(AlertComponent), I want to call and pass some data from parent components to the AlertComponent. 

### **Solution** (One solution, many other solutions available)

**First Create the Alert Component and it html template.**

````
import { Component, OnInit, Output } from '@angular/core';

@Component({
  selector: 'app-alert',
  templateUrl: './alert.component.html',
  styleUrls: ['./alert.component.css']
  
})
export class AlertComponent {  
  AlertMessage:string;
  Type:string;
  closed = true;

  constructor() {  }

  showSuccessAlert(userMsg:string){       
      this.AlertMessage =  "<strong>Success!</strong> Data saved successfully."+" "+userMsg;
      this.Type = "success";
      this.closed = false;    
  }

  showErrorAlert(userMsg:string, errorMsg:string){
    this.AlertMessage =  "<strong>Error!</strong>"+" "+errorMsg+" "+userMsg;
    this.Type = "danger";
    this.closed = false;  
  }

}
````

**then create the html template (I'm using ng-bootstrap Alert component)**

````
<p class="mx-auto" style="padding:10px">
  <ngb-alert [dismissible]="true" [type]="Type" *ngIf="!closed" (close)="closed=true">
   <span [innerHTML]="AlertMessage"></span> 
  </ngb-alert>
</p>
````
Now the AlertComponent part is completed. 

Now moves to Parent component (here it is QueueEditComponent)

First, import the AlertComponent into QueueEditComponent
`import { AlertComponent } from '../alert/alert.component';`

then create a child object of AlertComponent
````
@ViewChild(AlertComponent) alert:AlertComponent;
````
then place the app-alert selector like `<app-alert></app-alert>` in QueueEditComponent's html template.

then call the AlertComponent function from QueueEditComponent
````
this.alert.showSuccessAlert("<a href=queues>Back to list</a>");  
````

**QueueEditComponent full code**
````
import { Component, OnInit, ViewChild } from '@angular/core';
import { QueueService } from 'src/services/queue.service';
import { ActivatedRoute } from "@angular/router";
import { Queue } from 'src/models/queue';
import { AlertComponent } from '../alert/alert.component';

@Component({
  selector: 'queue-edit',
  templateUrl: './queue.edit.component.html'  
})
export class QueueEditComponent implements OnInit{
    @ViewChild(AlertComponent) alert:AlertComponent;
    
    private params;
    queue = new Queue();   
    title = "Edit Support Queue";
 
    constructor(private api: QueueService, private route: ActivatedRoute){
        this.route.params.subscribe(params => this.params = params);        
    } 
    
    ngOnInit() {              
        if(this.params.id)
        {
            this.title = "Edit Support Queue";
            this.api.getQueue(this.params.id).subscribe((queue:IQueue)=>{  
                console.log(queue);                
                this.queue = queue;                   
            });  
        }else{
            //this.question.Id = 0;
        } 
    }

    saveQueue(queue){        
        this.api.editQueue(this.params.id,queue).subscribe(
            res => {
                if(res.status.toString() == '200'){
                    this.alert.showSuccessAlert("<a href=queues>Back to list</a>");                
                }else{   
                    this.alert.showErrorAlert("<a href=queues>Back to list</a>",res.statusText);               
                }
            },
            error => {                
                this.alert.showErrorAlert("<a href=queues>Back to list</a>",error.message);      
            }
        )
    }
}
````
**HTML template for QueueEditComponent**
````
<div class="container-fluid">
    <nav aria-label="breadcrumb" style="margin-top: 10px">
        <ol class="breadcrumb">
            <li class="breadcrumb-item"><a href="#">Home</a></li>
            <li class="breadcrumb-item"><a href="queues">Queues</a></li>
            <li class="breadcrumb-item active" aria-current="page">Edit</li>
        </ol>
    </nav>   
    <div class="mx-auto" style="width: 600px;">
        <div class="card" style="width: 500px;">
            <div class="card-body">
                <h5 class="card-title">{{title}}</h5>
                <form>
                    <div class="form-group">                            
                        <input type="text" class="form-control" 
                        [(ngModel)]="queue.queueName" name="queueName"                           
                        placeholder="Queue Name" >
                    </div> 
    
                    <div class="custom-control custom-switch">
                        <input type="checkbox" class="custom-control-input" id="idQueueStatus" 
                        name="queueStatus" [(ngModel)]="queue.active">
                        <label class="custom-control-label" for="idQueueStatus">Active</label>
                    </div>      
                    <button type="button" class="btn btn-info float-right" (click)="saveQueue(queue)">Save Queue</button>                                                 
                </form>
            </div>
            <app-alert></app-alert>
        </div>                  
    </div> 
</div>
````
_Note: You won't have access to the AlertComponent in the QueueEditComponent until **ngAfterViewInit** is called. So make sure that your saveQueue get called sometime after **ngAfterViewInit**._

[Stackoverflow question](https://stackoverflow.com/questions/54618423/call-component-function-from-another-component-getting-cannot-read-property/54618451#54618451)

