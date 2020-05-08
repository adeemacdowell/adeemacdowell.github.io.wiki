(1) Factory vs Service

Can use one or the other but a factory gives the ability to run code before the service data arrives

(2) Directives

Add behaviour to existing html (user mouse events can trigger the new behaviour)

eg change the colour of an input when user starts typing in it

name of the directive is added to the html element inside the tags

<input class="myclass" my-directive>

(3) Template Directives and Controllers 

Example would be reusing a plus/minus counter in a shopping cart

Each counter has same behaviour and look but has its own scope object

(4) Property binding

You can bind the counter component to its parent

Pass in a var to the counter

Modify it

Pass it back to parent

This is 2way binding

(5) $attrs.$observe

Use this inside the 'directive' to update css and html classes of dom elements

Eg if val == 0 set class x, else set class y

(6) bindToController

Uses the parent scope and no need to declare $scope in the child controller

Need to declare an isolate scope: scope: {}

Now we can use the parent scope properties

(7) Single-slot automated transclusion 

Use it when repeating html elements too much

For example, labels of boxes, the label being 'contact' and the boxes being dynamic

Can add custom formating here too

(8)  Multi-slot automated transclusion 

Same as above but for multiple elements

## Angular Templates
If statements (ternary statements):

`[[line.active ? 'Active' : 'Inactive']]`

If statements using classes, where strike is a class:

`<tr ng-repeat="line in lines" ng-class="{'strike': line.amount==0}">`
    `<td>`
        `<span>[[line.xxx]]</span>`
    `</td>`
`</tr>`