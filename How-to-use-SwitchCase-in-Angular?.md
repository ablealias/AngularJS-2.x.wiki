### Description
The **[ngSwitch]** directive on a container specifies an expression to match against. The expressions to match are provided by **ngSwitchCase** directives on views within the container.

Every view that matches is rendered.
If there are no matches, a view with the ngSwitchDefault directive is rendered.
Elements within the [NgSwitch] statement but outside of any NgSwitchCase or ngSwitchDefault directive are preserved at the location.

### Example

````
<tbody>
  <tr *ngFor="let app of appList | slice: (page-1) * pageSize : (page-1) * pageSize + pageSize" [ngSwitch]="app.appRisk">                          
	<td><a routerLink="view/{{app.id}}">{{app.appName}}</a></td>
	<td>{{app.appArea}}</td>
	<td>{{app.appQueue}}</td>
	<td>{{app.appSupport}}</td>
	<td>{{app.appDanaBa}}</td>
	<td *ngSwitchCase="'G'" class="text-success"><b>Green</b></td>
	<td *ngSwitchCase="'A'" class="text-warning"><b>Amber</b></td>
	<td *ngSwitchCase="'R'" class="text-danger"><b>Red</b></td>
	<td *ngIf="app.active===true">Active</td>
	<td *ngIf="app.active===false">Inactive</td>
	<td><a routerLink="edit/{{app.id}}" class="btn btn-success btn-sm" tabindex="-1" role="button">Edit</a></td>
  </tr>       
</tbody>
````