Here are the steps to implement routing in to Angular project.
1. Import _**RouterModule**_ into `app.module.ts`
````
import { RouterModule } from '@angular/router';
````
2. Add a _**Routes**_ constant with required routing path,
````
const appRoutes: Routes = [
  { path: 'AddQuestion', component:QuestionComponent},
  { path: 'AddQuestion/:id', component:QuestionComponent},
  { path: 'QuestionList', component:QuestionListComponent}
]
````
3. Add the _**RouterModule**_ in to the imports section and pass the _appRoutes_ constant as parameter of the _**forRoot**_ function
````
imports:[
           BrowserModule,
           HttpClientModule,
           RouterModule.forRoot(appRoutes)
        ],
````
4. Add a `<router-outlet></router-outlet>` selector to the _app.component.html_ for render the routed component.


