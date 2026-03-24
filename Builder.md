Builder — это порождающий паттерн проектирования, который позволяет создавать сложные объекты пошагово, отделяя процесс конструирования от его представления. Особенно полезен, когда объект имеет много полей или требует сложной инициализации.

```js
class User {
  constructor(
    public name: string, 
    public age: number, 
    public email?: string, 
    public phone?: string, 
    public address?: string

   ){}
}
 

class UserBuilder {
  private name: string; 
  private age: number; 
  private email?: string; 
  private phone?: string; 
  private address?: string;

  constructor(name: string, age: number) {
    this.name = name; 
    this.age = age; 
  }

  setEmail(email: string) {
    this.email = email; 
    return this;
  }

  setPhone(phone: string) {
    this.phone = phone; 
    return this; 
  }

  setAddress(address: string) {
    this.address = address; 
    return this; 
  }

  build(): User {
    return new User(
      this.name,
      this.age, 
      this.email, 
      this.phone,
      this.address
    )
  }
}

const user = new UserBuilder('Andrey', 40)
  .setEmail('uniqcle@ya.ru')
  .setPhone('234234234')
  .build(); 

  console.log(user)
```

<details>
<summary> Fluent Interface (чейнинг методов) </summary> 

```js
class Pizza {
  constructor(
    public size: string,
    public cheese: boolean,
    public pepperoni: boolean,
    public mushrooms: boolean,
    public bacon: boolean
  ) {}
}

class PizzaBuilder {
  private size: string = "medium";
  private cheese: boolean = false;
  private pepperoni: boolean = false;
  private mushrooms: boolean = false;
  private bacon: boolean = false;

  setSize(size: string): PizzaBuilder {
    this.size = size;
    return this;
  }

  addCheese(): PizzaBuilder {
    this.cheese = true;
    return this;
  }

  addPepperoni(): PizzaBuilder {
    this.pepperoni = true;
    return this;
  }

  addMushrooms(): PizzaBuilder {
    this.mushrooms = true;
    return this;
  }

  addBacon(): PizzaBuilder {
    this.bacon = true;
    return this;
  }

  build(): Pizza {
    return new Pizza(
      this.size,
      this.cheese,
      this.pepperoni,
      this.mushrooms,
      this.bacon
    );
  }
}

// Использование
const pizza = new PizzaBuilder()
  .setSize("large")
  .addCheese()
  .addPepperoni()
  .addBacon()
  .build();

console.log(pizza);
// Pizza { size: "large", cheese: true, pepperoni: true, bacon: true, ... }
```

</details>

<details>
<summary> IImageConversion </summary>

```js
enum ImageFormat {
  Png = 'png', 
  Jpeg = 'jpeg'
}

interface IResolution {
  width: number, 
  height: number
}

interface IImageConversion extends IResolution{
  format: ImageFormat, 
}

class ImageBuilder {
  private format: ImageFormat[] = [];
  private resolution: IResolution[] = [];

  addPng() {
    if (this.format.includes(ImageFormat.Png)) {
      return this;
    }
    this.format.push(ImageFormat.Png);
    return this;
  }

  addJpeg() {
    if (this.format.includes(ImageFormat.Jpeg)) {
      return this;
    }
    this.format.push(ImageFormat.Jpeg);
    return this;
  }

  addResolution(width: number, height: number) {
    this.resolution.push({ width, height });
    return this;
  }

  build(): IImageConversion[] {
    const res: IImageConversion[] = []; 

    for (const r of this.resolution) {
      for (const f of this.format) {
        res.push({
          format: f, 
          width: r.width, 
          height: r.height
        })
      }
    }

    return res; 
  }
}


console.log(new ImageBuilder()
  .addPng()
  .addJpeg()
  .addResolution(100, 50)
  .addResolution(200, 100)
  .build()
)
```

</details>