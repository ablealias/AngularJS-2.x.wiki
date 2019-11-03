### Routes
````
const appRoutes: Routes = [
  { path: 'queues', component:QueueComponent},
  { path: 'queues/edit/:id', component:QueueEditComponent },
  { path: 'queues/add', component:QueueAddComponent },
  { path: 'areas', component:AreaComponent},
  { path: 'areas/add', component:AreaAddComponent},
  { path: 'areas/edit/:id', component:AreaEditComponent},
  { path: 'applications', component:ApplicationComponent},
  { path: 'applications/add', component:ApplicationAddComponent},
  { path: 'applications/edit/:id', component:ApplicationAddComponent}
]
````

### RouterModule
````
RouterModule.forRoot(appRoutes) 
````
**OR**
````
    RouterModule.forRoot([
      { path: 'Home', component: ProductListComponent },
    ]) 
````
### router-outlet
````
<div class="container">
  <router-outlet></router-outlet>
</div>
````
### ngOnInit()
````
  ngOnInit() {
  }
````
### Component
Components define areas of responsibility in the user interface, or UI, that let you reuse sets of UI functionality. 
A component consists of three things:
* **A Component class** that handles data and functionality. 
* **An HTML template** that determines the UI.
* **Component-specific styles** that define the look and feel for the HTML template.
An Angular application comprises a tree of components, in which each Angular component has a specific purpose and responsibility. 

**app-root** is the application shell. This is the first component to load and the parent of all other components. You can think of it as the base page.
````
@Component({
  selector: 'app-product-list',
  templateUrl: './product-list.component.html',
  styleUrls: ['./product-list.component.css']
})

export class ProductListComponent {
  products = products;

  share() {
    window.alert('The product has been shared!');
  }
}
````
### Router
````
export class AppModule {
  constructor(router: Router){}
 }
````
### Angular Common Features
````
<h2>Products</h2>
<div *ngFor="let product of products">
  <h3>
    <a [title] = "product.name + ' details'">
    {{product.name}}
    </a>
    </h3>
    <p *ngIf="product.description">
      Description: {{ product.description }}
    </p>  
    <button (click)="share()" [disabled] = "product.active">Share </button>
</div>
````
* ***ngFor**
* ***ngIf**
* **Interpolation {{ }}**
* **Property binding [ ]**
* **Event binding ( )**

### Input
The **@Input()** decorator indicates that the property value passes in from the component's parent.

_Child Component_
````
export class ProductAlertsComponent implements OnInit {
  @Input() product;
  constructor() { }

  ngOnInit() {
  }

}

<p *ngIf="product.price > 700">
  <button>Notify Me</button>
</p>
````
_Parent Component_ 
````
<app-product-alerts
  [product]="product">
</app-product-alerts>
````