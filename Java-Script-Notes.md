## Brackets 
- very important! 
- All function calls have brackets
- if statements need brackets

## Functions
- everything is a function, there are no classes
- attributes have to reference `this.` when defined
function Bowling() {
    this._currentFrame = new Frame();
    this._frames = [];
    this._totalScore = 0
}
- after the first 'class' . definition function all others are prototypes
Frame.prototype.enterScore = function(score){

## Testing
- run `open SpecRunner.html`

## Debugging
- with Jasmine you can inspect the browser 
- console.log() will enable you to print variables

## Variables
- static typing is not necessary but its good practice to make all attributes private and show this by starting with `_`

## Linting
- install eslint (you may need to install nodejs as well)
- change the config file to ... 
- run using `eslint src/*`
