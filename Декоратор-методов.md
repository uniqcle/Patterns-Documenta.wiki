Декоратор методов

```js
interface IUser {
  users: number;
  getUserDb(): number;
}

function LogDecorator(
  target: Object,
  propertyKey: string | symbol,
  descriptor: TypedPropertyDescriptor<(...args: []) => any>
): TypedPropertyDescriptor<(...args: []) => any> | void {
  console.log("Таргет: ", target);
  console.log("Property Key: ", propertyKey);
  console.log("Дескриптор: ", descriptor);

  const oldValue = descriptor.value;
  descriptor.value = () => {
    console.log("no error...");
  };
}

function LogDecoratorFactory() {
  return (
    target: Object,
    propertyKey: string | symbol,
    descriptor: TypedPropertyDescriptor<(...args: []) => any>
  ): TypedPropertyDescriptor<(...args: []) => any> | void => {

    const oldValue = descriptor.value;
    descriptor.value = () => {
      console.log("Декоратор фабрика...");
    };
  };
}

class UserService implements IUser {
  users: number = 10;

  //@LogDecorator
  @LogDecoratorFactory()
  getUserDb(): number {
    throw new Error("Ошибка...");
  }
}

console.log(new UserService().getUserDb());
```