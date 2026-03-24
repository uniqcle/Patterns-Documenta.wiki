Паттерн Bridge (Мост) — это структурный паттерн проектирования, который разделяет абстракцию и реализацию так, чтобы они могли изменяться независимо друг от друга. Он полезен, когда нужно избежать постоянного роста иерархии классов из-за комбинаций различных факторов.

```js
// Реализация (Implementation)
interface Renderer {
    renderCircle(radius: number): void;
}

// Конкретные реализации
class VectorRenderer implements Renderer {
    renderCircle(radius: number): void {
        console.log(`Drawing a circle of radius ${radius} using vector graphics`);
    }
}

class RasterRenderer implements Renderer {
    renderCircle(radius: number): void {
        console.log(`Drawing a circle of radius ${radius} using pixels`);
    }
}

// Абстракция
abstract class Shape {
    constructor(protected renderer: Renderer) {}
    abstract draw(): void;
    abstract resize(factor: number): void;
}

// Конкретные абстракции
class Circle extends Shape {
    constructor(renderer: Renderer, private radius: number) {
        super(renderer);
    }

    draw(): void {
        this.renderer.renderCircle(this.radius);
    }

    resize(factor: number): void {
        this.radius *= factor;
    }
}

// Использование
const vectorRenderer = new VectorRenderer();
const rasterRenderer = new RasterRenderer();

const circle1 = new Circle(vectorRenderer, 5);
circle1.draw();
circle1.resize(2);
circle1.draw();

const circle2 = new Circle(rasterRenderer, 3);
circle2.draw();
```

<details>
<summary> Работа с базами данных </summary> 

```js
interface Connection {
  connect(): void;
  disconnect(): void;
}

class MySqlConnection implements Connection {
  connect(): void {
    console.log("Подключение к MySQL...");
  }

  disconnect(): void {
    console.log("Отключение от MySQL...");
  }
}

class MongoConnection implements Connection {
  connect(): void {
    console.log("Подключение к MongoDB...");
  }

  disconnect(): void {
    console.log("Отключение от MongoDB...");
  }
}


abstract class Database {
  protected connection: Connection;

  constructor(connection: Connection) {
    this.connection = connection;
  }

  abstract query(sql: string): void;
}

class MySqlDatabase extends Database {
  constructor(connection: Connection) {
    super(connection);
  }

  query(sql: string): void {
    this.connection.connect();
    console.log(`Выполнение SQL запроса: ${sql}`);
    this.connection.disconnect();
  }
}

class MongoDatabase extends Database {
  constructor(connection: Connection) {
    super(connection);
  }

  query(query: string): void {
    this.connection.connect();
    console.log(`Выполнение MongoDB запроса: ${query}`);
    this.connection.disconnect();
  }
}

const mysqlConnection = new MySqlConnection();
const mongoConnection = new MongoConnection();

const mysqlDb = new MySqlDatabase(mysqlConnection);
mysqlDb.query("SELECT * FROM users;");
// Вывод:
// Подключение к MySQL...
// Выполнение SQL запроса: SELECT * FROM users;
// Отключение от MySQL...

const mongoDb = new MongoDatabase(mongoConnection);
mongoDb.query("{ name: 'Алиса' }");
// Вывод:
// Подключение к MongoDB...
// Выполнение MongoDB запроса: { name: 'Алиса' }
// Отключение от MongoDB...

```

</details>


<details>
<summary> Работа с провайдерами </summary> 

```js
interface IProvider {
  sendMessage(message: string): void; 
  connect<T>(config: T): void; 
  disconnect(): void; 
}
 
class TelegramProvider implements IProvider{
  sendMessage(message: string): void {
    console.log(message)
  }

  connect<T>(config: T): void {
    console.log(config)
  }

  disconnect(): void {
    console.log('Disconnected TG')
  }
}

class WhatsupProvider implements IProvider {
  sendMessage(message: string): void {
    console.log(message);
  }

  connect<T>(config: T): void {
    console.log(config);
  }

  disconnect(): void {
    console.log("Disconnected Whatsup");
  }
}


class NotificationSender {
  constructor(private provider: IProvider) { }
  
  send() {
    this.provider.connect('connect')
    this.provider.sendMessage(`сообщение...`)
    this.provider.disconnect(); 
  }
}

class DelayedNotificationSender extends NotificationSender {

  constructor(provider: IProvider) { 
    super(provider)
  }
  
  send(){}
}

const senderTg = new NotificationSender(new TelegramProvider())
senderTg.send(); 

const senderWtsUp = new NotificationSender(new WhatsupProvider())
senderWtsUp.send(); 
```

</details>