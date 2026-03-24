Паттерн Adapter (Адаптер) — это структурный паттерн проектирования, который позволяет сделать интерфейсы совместимыми , даже если они изначально не предназначены для работы друг с другом. Адаптер "переводит" один интерфейс в другой, предоставляя единый API для взаимодействия.

В TypeScript адаптер часто используется для интеграции старых или сторонних библиотек с новым кодом, а также для преобразования данных между разными форматами.

### Преобразование JSON в объект

```js
const jsonData = {
  id: "1",
  full_name: "Алиса Петрова",
  email_address: "alice@example.com",
};


interface User {
  id: number; 
  name: string; 
  email: string; 
}

class UserAdapter {
  static adapt(data: any): User {
    return {
      id: parseInt(data.id, 10), 
      name: data.full_name.split(" ")[0],
      email: data.email_address
    }
  }
}

const user = UserAdapter.adapt(jsonData)

console.log(user)
```

<details>
<summary> Работа с базой данных </summary> 

Представим, что у вас есть два разных способа работы с базой данных (MySQL и MongoDB), и вы хотите создать единую обёртку для их использования.

```js
//MySQL реализация
class MysqlDatabase {
  connect(): void {
    console.log("Подключение к MySQL...");
  }

  query(sql: string): void {
    console.log(`Выполнение SQL запроса: ${sql}`);
  }

  disconnect(): void {
    console.log("Отключение от MySQL...");
  }
}

// MongoDB реализация:
class MongoDatabase {
  connect(): void {
    console.log("Подключение к MongoDB...");
  }

  find(query: any): void {
    console.log(`Поиск в MongoDB:`, query);
  }

  close(): void {
    console.log("Закрытие соединения с MongoDB...");
  }
}

// Адаптер для MongoDB:
class MongoToMysqlAdapter implements MysqlDatabase {
  private mongoDb = new MongoDatabase();

  connect(): void {
    this.mongoDb.connect();
  }

  query(sql: string): void {
    const queryObject = parseSqlToMongoQuery(sql); // Предполагаем функцию перевода SQL в MongoDB запрос
    this.mongoDb.find(queryObject);
  }

  disconnect(): void {
    this.mongoDb.close();
  }
}

function parseSqlToMongoQuery(sql: string): any {
  return { sql }; // Упрощённая имитация перевода SQL в MongoDB запрос
}

// Использование:
const mysqlDb = new MysqlDatabase();
mysqlDb.connect();
mysqlDb.query("SELECT * FROM users;");
mysqlDb.disconnect();

// Вывод:
// Подключение к MySQL...
// Выполнение SQL запроса: SELECT * FROM users;
// Отключение от MySQL...

const mongoAdapter = new MongoToMysqlAdapter();
mongoAdapter.connect();
mongoAdapter.query("SELECT * FROM users;");
mongoAdapter.disconnect();

// Вывод:
// Подключение к MongoDB...
// Поиск в MongoDB: { sql: "SELECT * FROM users;" }
// Закрытие соединения с MongoDB...
```

</details>


<details>
<summary> Конвертация API ответа </summary> 

```js
// Сторонний API
interface ExternalApiResponse {
  userId: string;
  fullName: string;
  contactEmail: string;
}

const externalApiData: ExternalApiResponse = {
  userId: "123",
  fullName: "Алиса Петрова",
  contactEmail: "alice@example.com",
};

// Новый интерфейс
interface User {
  id: number;
  name: string;
  email: string;
}

// Адаптер
class ApiResponseAdapter {
  static adapt(data: ExternalApiResponse): User {
    return {
      id: parseInt(data.userId, 10),
      name: data.fullName.split(" ")[0], // Берём только имя
      email: data.contactEmail,
    };
  }
}

// Использование
const user = ApiResponseAdapter.adapt(externalApiData);
console.log(user);

// Вывод:
// { id: 123, name: "Алиса", email: "alice@example.com" }
```

</details>

<details>
<summary> Работа с Node.js модулями </summary> 

Представим, что вы хотите использовать модуль fs из Node.js для работы с файлами, но хотите скрыть сложность его API.

```js
import * as fs from "fs";

//Старый модуль
fs.writeFileSync("file.txt", "Hello, world!");
fs.readFile("file.txt", "utf8", (err, data) => {
  if (err) throw err;
  console.log(data);
});

// Новый интерфейс
interface FileHandler {
  writeFileSync(path: string, content: string): void;
  readFileSync(path: string): string;
}

// Адаптер
class FsAdapter implements FileHandler {
  writeFileSync(path: string, content: string): void {
    fs.writeFileSync(path, content);
  }

  readFileSync(path: string): string {
    return fs.readFileSync(path, "utf8");
  }
}

// Использование
const fileHandler = new FsAdapter();
fileHandler.writeFileSync("file.txt", "Hello, TypeScript!");
const content = fileHandler.readFileSync("file.txt");

console.log(content);

// Вывод:
// "Hello, TypeScript!"
```

</details>

<details>
<summary> Работа с API запросами </summary> 

```js
import axios from "axios";
//Старый код
async function fetchData(url: string) {
  const response = await axios.get(url);
  return response.data;
}

//Новый интерфейс
interface ApiClient {
  get<T>(url: string): Promise<T>;
}

//Адаптер
class AxiosAdapter implements ApiClient {
  async get<T>(url: string): Promise<T> {
    const response = await axios.get(url);
    return response.data as T;
  }
}

// использование
const apiClient = new AxiosAdapter();
apiClient.get<User>("/api/user").then((user) => console.log(user.name));

// Вывод:
// "Алиса"
```

</details> 

<details>
<summary> Адаптация работы с БД </summary> 

```js

class KVDataBase {
  private db: Map<string, string> = new Map(); 

  save(key: string, value: string) {
    this.db.set(key, value)
  }
}


class PersistentDB {
  savePersistent(data: Object) {
    console.log(data)
  }
}


class PersistentDbAdapter extends KVDataBase {
  constructor(public database: PersistentDB) {
    super(); 
  }

  override save(key: string, value: string): void {
    this.database.savePersistent({ key, value });
  }
}

function run(base: KVDataBase) {
  base.save('key', 'value')
}

run( new PersistentDbAdapter(new PersistentDB))
```

</details>
