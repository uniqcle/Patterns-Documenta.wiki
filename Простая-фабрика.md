```js
// Интерфейс продукта
interface Product {
  use(): void;
}

// Конкретные реализации продуктов
class ConcreteProductA implements Product {
  use() {
    console.log("Using Product A");
  }
}

class ConcreteProductB implements Product {
  use() {
    console.log("Using Product B");
  }
}

class SimpleFactory {
  static createProduct(type: string): Product {
    switch (type) {
      case "A":
        return new ConcreteProductA();
      case "B":
        return new ConcreteProductB();
      default:
        throw new Error("Unknow product type");
    }
  }
}

const productA = SimpleFactory.createProduct("A");
const productB = SimpleFactory.createProduct("B");

productB.use();
```