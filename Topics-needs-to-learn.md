### Routes
The Angular **router** enables you to show different components and data to the user based on where the user is in the application. The router enables _navigation from one view to the next_ as users perform application tasks:
* Enter a URL in the address bar, and the browser navigates to a corresponding page.
* Click links on the page, and the browser navigates to a new page.
* Click the browser's back and forward buttons, and the browser navigates backward and forward through the history of pages you've seen.

**RouterModule.forRoot** defines the navigation path to a component.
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
      { path: 'products/:productId', component: ProductDetailsComponent },
    ]) 
````
Define a link using the **RouterLink** directive. The _routerLink_ defines how the user navigates to the route (or URL) declaratively in the component template.
````
    <a [title]="product.name + ' details'" [routerLink]="['/products', productId]">
      {{ product.name }}
    </a>
````
The _RouterLink_ directive gives the router control over the anchor element. In this case, the route (URL) contains one fixed segment (_/products_) and the final segment is variable, inserting the _id_ property of the current product.

We can use the **subscribe** to route params and fetch the parameter value in the **ngOnInit()** method.
````
  ngOnInit() {
    this.route.paramMap.subscribe(params => {
      let id = params.get('id');
      this.product = products.find(p => p.id == id);
    });
  }
````
**paramMap:** An `Observable` that contains a _**map**_ of the required and optional parameters specific to the route. The map supports retrieving single and multiple values from the same parameter. 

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
### EventEmitter and @Output
Angular component can emit an event using **@Output** and **EventEmitter**. Both are parts of the _@angular/core_.

**Child Component Class**
````
export class ProductAlertsComponent implements OnInit {
  @Input() product;
  @Output() notify = new EventEmitter();
  constructor() { }

  ngOnInit() {
  }
````
**Child Component Html** emit a custom event (_notify_) on click
````
<p *ngIf="product.price > 700">
  <button (click)="notify.emit()">Notify Me</button>
</p>
````
**Use the Child Component in Parent Component**
````
    <app-product-alerts
      [product]="product"
      (notify)="onNotify(product.name)"> // bind the custom event on child component
    </app-product-alerts>
````
**Subscribe the child component event in Parent Component Class**
````
   // Subscribe the custom event in Parent component
   onNotify(name) {
    window.alert('You will be notified when the product ' + name +' goes on sale');
  } 
````
