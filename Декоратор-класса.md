Декоратор объекта класса

<details>
<summary> class decorator Car </summary>
 

```js
class Car {
  drive(): void {
     console.log('Машина едет')
   }
}
 

const myCar = new Car(); 

class FlyingCar{
  private car: Car; 

  constructor(car: Car) {
    this.car = car
  }

  drive() {
    this.car.drive(); 
  }

  fly(): void {
    console.log('Машина летит')
  }
}

const flyingCar = new FlyingCar(myCar)

flyingCar.drive(); 
flyingCar.fly(); 
```

</details>


<details>
<summary> class decorator Coffee</summary>


```js
class Coffee {
  cost(): number {
    return 5; 
  }
}


class WithMilk {
  private coffee: Coffee;

  constructor(coffee: Coffee) {
    this.coffee = coffee; 
  }

  cost(): number {
    return this.coffee.cost() + 5
  }
}


class WithSure {
  private coffee: Coffee; 

  constructor(coffee: Coffee) {
    this.coffee = coffee; 
  }

  cost(): number {
    return this.coffee.cost() + 3
  }
}

const coffee = new Coffee(); 

const withMilk = new WithMilk(coffee); 
const withSure = new WithSure(withMilk);

console.log(withSure.cost()); 
```

</details>


<details>
<summary> class decorator User </summary>

```js
class User {
  name: string; 

  constructor(name: string) {
    this.name = name
  }

  sayHello() {
    console.log(`Привет, я ${this.name}`)
  }
}


const user = new User('Андрей'); 
user.sayHello(); 


class AdminDecorator {
  private user: User; 

  constructor(user: User) {
    this.user = user; 
  }

  sayHello(): void {
    console.log('Я админ')
    this.user.sayHello()
  }
}


const admin = new AdminDecorator(user); 
admin.sayHello(); 
```

</details>

<details>
<summary> class decorator LoggingMathUtils </summary>

```js
class MathUtils {
  add(a: number, b: number): number {
    return a + b;
  }
}

class LoggingMathUtils {
  private mathUtils: MathUtils; 

  constructor(mathUtils: MathUtils) {
    this.mathUtils = mathUtils; 
  }

  add(a: number, b: number) {
    console.log('Логгирование'); 
    const result = this.mathUtils.add(a, b); 
    console.log(result)
  }
}

const math = new MathUtils(); 
math.add(2, 5); 

const loggingMath = new LoggingMathUtils(math)
loggingMath.add(3, 7); 
```

</details>

Декоратор класса

<details> 
<summary> Модификация поведения класса </summary>

```js
interface IUser {
  users: number; 
  getUserDb(): number
}

// Декоратор до конструктора
function decorClassBefore(constructorFn: Function) {
  constructorFn.prototype.users = 15; 
}

// модицикация поведения класса
// конструируемый класс
function decorClass<T extends { new (...args: any[]): {} }>(constructorFn: T) {
  return class extends constructorFn {
    users = 15; 
  }
}

//@decorClassBefore
@decorClass
class UserService implements IUser {
  users: number = 10; 

  getUserDb(): number {
    return this.users; 
  }
}

console.log(new UserService().getUserDb())
```

</details>


<details>
<summary> Фабрика декораторов </summary> 

```js

// Фабрика декораторов
// Ф-ия возвращающая новый декоратор, т.е ф-ия производящая новый декоратор с разными параметрами.
interface IUser {
  users: number;
  getUserDb(): number;
}

// Фабрика простого декоратора
function setUserDecor(users: number) {
  return (constructorFn: Function) => {
    constructorFn.prototype.users = users; 
  }
}

// Фабрика, кот. возвращает декоратор модифицирующий "На лету"
function setModUserDecor(users: number) {
  return <T extends { new (...args: any[]): {} }>(constructorFn: T) => {
      return class extends constructorFn {
      users = users; 
  }
}
}

//@setUserDecor(20)
@setModUserDecor(30)
class UserService implements IUser {
  users: number = 10;

  getUserDb(): number {
    return this.users;
  }
}


console.log(new UserService().getUserDb());
```

</details>


<details>
<summary> Добавление нового свойства в декораторе </summary> 

```js
interface IUser {
  users: number;
  getUserDb(): number;
}

// Фабрика простого декоратора
function setUserDecor(users: number) {
  return (constructorFn: Function) => {
    constructorFn.prototype.users = users;
  };
}

// Фабрика, кот. возвращает декоратор модифицирующий "На лету"
function setModUserDecor<T extends { new (...args: any[]): {} }>(
  constructorFn: T
) {
  return class extends constructorFn {
    createdAt = new Date();
  };
}

@setUserDecor(20)
@setModUserDecor
class UserService implements IUser {
  users: number = 10;

  getUserDb(): number {
    return this.users;
  }
}

type CreatedAtType = {
  createdAt: Date;
};

console.log((new UserService() as IUser & CreatedAtType).createdAt);
```

</details>

