```javascript

function userCreator(name,score){
const newUser=Object.create(userFunctions)
newUser.name=name;
newUser.score=score;
return newUser;
}

const userFunctions={
sayName:function(){
console.log("Hi I am " + this.name)
}
increment:function

}

```