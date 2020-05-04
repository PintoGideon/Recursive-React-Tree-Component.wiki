```javascript

class UserCreator{
constructor(name,score){
this.name=name;
this.score=score;
}

sayName () {
console.log(`I am ` + this.name);
}
increment(){
this.score++
}
}

const user1= new UserCreator('Phil',4);
user1.sayName();
```

```javascript

class  paidUserCreator extends userCreator{
constructor(paidName,paidScore,accountBalance){
super(paidName,paidScore);
this.accountBalance=accountBalance;
}

increaseBalance(){
this.accountBalance++
}
}

const paidUser1= new paidUserCreator('Alyssa',8,75);
```

We call `super('Alyysa',8)`. Now previously, the `this` keyword was passed by as a `reference` to the `userCreator` function which performed some side-effects on this.

In this case, here is what's happening behind the `super` keyword.
```javascript
Reflect.construct(userCreator,[Alyssa,8],paidUserCreator)
// This call returns an object which is assigned to `this` in the paidUserCreator.
```

Conceptually the `super` call is similar to calling the userCreator function with a new keyword.

So what are we expecting to happen.
1. An implicit object assigned to this.
2. Assigning the arguments to the newly created object.
3. Setting `__proto__` to userCreator.prototype.
4. Returning the object.

However, as per the class design, the `__proto__` is already set to `paidUserCreator.prototype`/
We did it manually before.

```javascript
super(paidName,score);
```

The keyword `extends` sets the `paidUserCreator.prototype's` __proto__ to `usercreator.prototype`

