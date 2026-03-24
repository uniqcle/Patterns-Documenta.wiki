Паттерн Singleton (Одиночка) — это порождающий паттерн проектирования, который гарантирует, что у класса есть только один экземпляр, и предоставляет глобальную точку доступа к этому экземпляру. Этот паттерн часто используется, когда необходимо контролировать доступ к какому-либо ресурсу, например, базе данных, конфигурации приложения или логгеру.

```js
class Singleton {
  private static instance: Singleton; 

  private constructor() {
    console.log('Singleton instance created')
  }

  public static getInstance(): Singleton {
    if (!Singleton.instance) {
      Singleton.instance = new Singleton(); 
    }
    return Singleton.instance
  }

  public someMethod() {
    console.log('some method of singleton')
  }
}

const instance1 = Singleton.getInstance(); 
instance1.someMethod(); 

const instance2 = Singleton.getInstance(); 

console.log(instance1 === instance2); 
```

<details>
<summary> Singleton с использованием Immediately Invoked Function Expression (IIFE) </summary>

Можно использовать IIFE для создания единственного экземпляра без явного класса.

```js
const Singleton = (() => {

  let instance: any; 

  function createInstance() {
    const object = { name: "Singleton object" }
    console.log("Singleton instance created")
    return object; 
  }

  return {
    getInstance: () => {
      if (!instance) {
        instance = createInstance(); 
      }
      return instance; 
    }
  }

})()

const instance1 = Singleton.getInstance(); 
const instance2 = Singleton.getInstance(); 

console.log(instance1)
```

</details>


<details>
<summary> Singleton с использованием namespace (Logger) </summary> 

```js
namespace LoggerSingleton {
  let instance: Logger; 

  class Logger {
    private logs: string[] = []; 

    public log(message: string): void {
      this.logs.push(message)
      console.log(message)
    }

    public printLogCount(): void {
      console.log(`Количество логов: ${this.logs.length}`)
    }
  }

  export function getInstance(): Logger {
    if (!instance) {
      instance = new Logger(); 
    }
    return instance
  }

}


const logger1 = LoggerSingleton.getInstance(); 
logger1.log('Певрео сообщение')

const logger2 = LoggerSingleton.getInstance(); 
logger1.log('Второе сообщение')

logger1.printLogCount(); //// Количество логов: 2
```

</details>


