```typescript
function Pizza(name:string){
this.name=name;
this.toppings=[]
}

Pizza.prototype.addTopping=function addToppings(topping:string){
this.toppings.push(topping);
}

const pizza=new Pizza('Pepperoni');
pizza.addToppping('pepperoni');

```

```javascript

class Pizza{
name:string;
toppings:string[]=[]
constructor(name:string){
this.name=name; // Property name does not exist on type Pizza
}
addTopping(topping:string){
this.toppings.push(topping);
}
}


const pizza=new Pizza("Pepperoni");
```

### Inheritance 

```javascript
class Sizes {
constructor(size:string[]){}

set availableSizes(sizes:string[]){
this.sizes=sizes
}

get availableSizes(){
return this.sizes;
}
}


class Pizza extends Sizes{
name:string;

constructor(name:string,sizes:string[]){
super(sizes);
this.name=name; // Property name does not exist on type Pizza
}
addTopping(topping:string){
this.toppings.push(topping);
}
}

const pizza=new Pizza('Pepperoni',['small','medium']);
console.log(pizza.availableSizes)
```



