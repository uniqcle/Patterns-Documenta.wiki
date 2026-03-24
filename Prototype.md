```js
interface Prototype<T> {
  clone(): T
}


class UserHistory implements Prototype<UserHistory>{

  createdAt: Date; 

  constructor(public email: string, public name: string) {
    this.createdAt = new Date(); 
  }

  clone(): UserHistory {
    let target = new UserHistory(this.email, this.name)
    target.createdAt = this.createdAt
    return target; 
  }
}

let user = new UserHistory('a@a.ru', 'Andrey')
let user2 = user.clone(); 
```

### Prototype с ```Object.create()```

```js
const carPrototype = {
  brand: "Tesla",
  model: "Model S",
  year: 2023,
  drive() {
    console.log(`Driving ${this.brand} ${this.model}`);
  },
  clone() {
    return Object.create(this); // Создает новый объект с тем же прототипом
  }
};

const car1 = carPrototype.clone();
car1.model = "Model X";

const car2 = carPrototype.clone();
car2.year = 2024;

console.log(car1.drive()); // "Driving Tesla Model X"
console.log(car2.drive()); // "Driving Tesla Model S"
```
