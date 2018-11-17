# How to add a new component
To add a new Component to the project, just click on the _**new file**_ icon and give a component name, for example,
`quiz.component.ts`

## Component template

````
import {Component} from '@angular/core'

@Component({
    selector:'component-quiz',
    templateUrl:'quiz.component.html'
})
export class QuizComponent{
    clickMessage = '';
    onClickMe() {
        console.log('Click me')
        this.clickMessage = 'You are my hero!';
      }
}
````

We have given an HTML file name in `templateUrl` component property if so need to add a new HTML file into the project folder with the same file name.