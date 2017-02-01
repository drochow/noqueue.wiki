# Backend

## Model

### Updating, Deleting

Always return a Boolean

## Controllers

### Json

All Json Reads and Writes belong in the file JsonCombinators.scala

### DataModels

DataModels are Split into stupid entities (e.g. AnwenderEntity) and DatabaseComponents that take care of persisting these entities

## Miscellaneous

### If-Conditionals

if(bool) {interestingOperation} else {errorHandling}

# Frontend

## Providers

All providers methods are explained in their documentation. We tried to keep the parameter names consistent throughout the providers and defined the types of all parameters and return values.

## Pages

### .ts Files

The Pages are not documented, but there are still some guidelines for the consistent formatting of the Components:

```js
import ionic/angular modules;
import custom providers;
import other pages;
...
class {
	// declare variables used by the HTML template (ViewModel):
	shop: any;
	employees = [];
	...
	
	// constructor and lifecycle-events (chronological order):
	constructor(){}
	ionViewWillEnter(){}
	ionViewDidEnter(){}
	ionViewWillLeave(){}
	
	// ViewModel logic (working with the data)
	reloadData(){}
	registerError(){}
	checkInput(){}
	...
	
	// ViewController logic (reacting to events)
	editShop()
	showService()
	jumpToOtherPage()
}
```

### Styling

Every page component has it's own `.scss` file, but for minimizing redundancy there are two important files that are being shared between the components:

```js
// defines variables like colors, font-sizes, ionic-specific styles
"theme/variables.scss"

// defines shared styles for all pages
"app/app.scss"
```