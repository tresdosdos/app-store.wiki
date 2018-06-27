# Git commits
## Mark-up commits styles

There are four types for the designation of done work:
1. [+] _name of fully done component/service/pipe/etc._ - add this character if you completed your work with any component/service/etc.
2. [~] _name of component/service/pipe/etc. you in progress with_ - add this character if you in progress with any component/service/etc.
3. [!] _name of fix component/service/pipe/etc._ - add this character if you fix any component/service/etc.
4. [-] _name of change component/service/pipe/etc._ -  add this character if you change or delete any component/service/etc.

Long names should be in dashed-case.
### Example
Bad practice:
`added good component, all work is done`

Good practice: `[+] header [~] auth-module [!] sign-in [-] header-button`

## Frequency of commits
It would be better to commit every component/service/pipe/etc., but it just a wish.

# Pull Requests
## Braches naming

There are two types of branches:
1. feature/_name of feature_
2. fix/_name of fixed component/service/etc._

Names of fixes and features should be in dashed-case.

## Pull Requests naming
Pull Requests should have the same name as branches. The description is optional thing. If you need to describe some bugs or badcodes, write some text there.

## Coding conventions
### Imports
Imports should be with spaces around the name. If imported more than 3 variables, you should organize them with new lines.
Your imports should be separated from imports of standart libraries.

### Example
Bad practice:

`import {HttpClient, HttpClientModule} from '@angular/common/http';`

`import {UserDataService, ThemeDataService, GetDataService, TokenizingService} from './user-data/user-data.service';`


Good practice:

`import { HttpClient, HttpClientModule } from '@angular/common/http';`

### Structure of class
Order of parts in class:
1. Fields
2. Constructor
3. ngOnInit/ngOnDestroy/etc.
4. Methods

All fields and methods should have access modifier, should be named in camelCase. 

### Structure of service
Order of parts in service:
1. Fields
2. Constructor
3. Methods

All fields and methods should have access modifier, should be named in camelCase. 

Selectors of classes and services should be with prefix sa-.

### Interfaces
Interfaces should be named in camelCase without 'I' in the start of name.

### Constants
Constants like magic numbers/strings should be named in UPPER_CASE.

### Example
Bad practice: `const firstConst = 1`

Good practice: `const FIRST_CONST = 1`

### Behaviour Subjects and Observables
Variables of this types should end on $;

### Dependency injections
All services that are injected in constructor should have access modifier and should be in camelCase. It would be nice, if variable of DI will be named as one word. If number of injections more than one, you should organize them with new lines.

### Example
Bad practice: `constructor(UserData: GetDataService) { }`

Good practice: `constructor(private token: TokenizingService) { }`

Other style guides is [standart angular style guides](https://angular.io/guide/styleguide) and [standart typescript style guides](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines)

### App routing
Routes should start and end with space.

### Example
Bad practice: `{path: '', component: DashboardComponent}`

Good practice: `{ path: '', component: DashboardComponent }`


### CSS
Css should be in dashed-case. Nesting, using variables and mixins with preprocessor is good.

## Code alignments
Tab - 2 spaces.

### Example
Bad practice: 

const a =
      {
         b: 2
      };

Good practice: 

const a = {

  b: 2

};