Паттерн Фасад (Facade) — это структурный паттерн проектирования, который предоставляет упрощённый интерфейс для работы со сложной системой. Он скрывает внутреннюю сложность и позволяет клиентам взаимодействовать с системой через простой API.

```js
class Notify {
  send(template: string, to: string) {
    console.log(`Отправляю ${template} кому-то ${to}`)
  }
}

class Log {
  log(message: string) {
    console.log(message)
  }
}

class Template {
  private template = [
    { name: 'A', template: 'template A' }
  ]; 

  getByName(name: string) {
    this.template.find(t => t.name === name)
  }
}

class NotificationFacade {
  private notify: Notify; 
  private log: Log; 
  private template: Template; 

  constructor() {
    this.notify = new Notify(); 
    this.template = new Template(); 
    this.log = new Log(); 
  }

  send(to: string, template: string) {
    const data: any = this.template.getByName(template)
    if (!data) {
      this.log.log('Не найден шаблон')
      return; 
    }
    this.notify.send(data.template, to)
    this.log.log('Шаблон отправлен')
  }
}

const notificationService = new NotificationFacade()
notificationService.send('a@a.ru', 'A'); 
```

<details>
<summary> Фасад для работы с домашним кинотеатром </summary> 

```js
// Сложные подсистемы
class Amplifier {
    on(): void {
        console.log('Усилитель включен');
    }
    
    setVolume(level: number): void {
        console.log(`Установлена громкость: ${level}`);
    }
    
    off(): void {
        console.log('Усилитель выключен');
    }
}

class Tuner {
    on(): void {
        console.log('Тюнер включен');
    }
    
    off(): void {
        console.log('Тюнер выключен');
    }
}

class DvdPlayer {
    on(): void {
        console.log('DVD-плеер включен');
    }
    
    play(movie: string): void {
        console.log(`Началось воспроизведение фильма: "${movie}"`);
    }
    
    off(): void {
        console.log('DVD-плеер выключен');
    }
}

class Projector {
    on(): void {
        console.log('Проектор включен');
    }
    
    wideScreenMode(): void {
        console.log('Режим широкого экрана активирован');
    }
    
    off(): void {
        console.log('Проектор выключен');
    }
}

// Фасад
class HomeTheaterFacade {
    constructor(
        private amplifier: Amplifier,
        private tuner: Tuner,
        private dvd: DvdPlayer,
        private projector: Projector
    ) {}
    
    watchMovie(movie: string): void {
        console.log('Готовимся к просмотру фильма...');
        this.amplifier.on();
        this.amplifier.setVolume(10);
        this.tuner.on();
        this.dvd.on();
        this.projector.on();
        this.projector.wideScreenMode();
        this.dvd.play(movie);
    }
    
    endMovie(): void {
        console.log('Выключаем кинотеатр...');
        this.amplifier.off();
        this.tuner.off();
        this.dvd.off();
        this.projector.off();
    }
}

// Использование
const amplifier = new Amplifier();
const tuner = new Tuner();
const dvd = new DvdPlayer();
const projector = new Projector();

const homeTheater = new HomeTheaterFacade(amplifier, tuner, dvd, projector);

homeTheater.watchMovie('Крестный отец');
// Готовимся к просмотру фильма...
// Усилитель включен
// Установлена громкость: 10
// Тюнер включен
// DVD-плеер включен
// Проектор включен
// Режим широкого экрана активирован
// Началось воспроизведение фильма: "Крестный отец"

homeTheater.endMovie();
// Выключаем кинотеатр...
// Усилитель выключен
// Тюнер выключен
// DVD-плеер выключен
// Проектор выключен
```

</details>


<details>
<summary> Фасад для работы с API </summary> 

```js
// Сложная подсистема работы с API
class AuthService {
    login(username: string, password: string): Promise<string> {
        console.log(`Аутентификация пользователя ${username}`);
        return Promise.resolve('auth-token');
    }
    
    logout(): void {
        console.log('Выход из системы');
    }
}

class UserService {
    constructor(private authToken: string) {}
    
    getUser(id: number): Promise<object> {
        console.log(`Получение пользователя с ID ${id}, токен: ${this.authToken}`);
        return Promise.resolve({ id, name: 'John Doe' });
    }
}

class ProductService {
    constructor(private authToken: string) {}
    
    getProducts(): Promise<object[]> {
        console.log(`Получение списка продуктов, токен: ${this.authToken}`);
        return Promise.resolve([{ id: 1, name: 'Product 1' }, { id: 2, name: 'Product 2' }]);
    }
}

// Фасад для работы с API
class ApiFacade {
    private authToken: string | null = null;
    private authService = new AuthService();
    private userService: UserService | null = null;
    private productService: ProductService | null = null;
    
    async login(username: string, password: string): Promise<void> {
        this.authToken = await this.authService.login(username, password);
        this.userService = new UserService(this.authToken);
        this.productService = new ProductService(this.authToken);
    }
    
    logout(): void {
        this.authService.logout();
        this.authToken = null;
        this.userService = null;
        this.productService = null;
    }
    
    async getUserData(userId: number): Promise<object> {
        if (!this.userService) throw new Error('Необходима аутентификация');
        return this.userService.getUser(userId);
    }
    
    async getProductList(): Promise<object[]> {
        if (!this.productService) throw new Error('Необходима аутентификация');
        return this.productService.getProducts();
    }
}

// Использование
async function main() {
    const api = new ApiFacade();
    
    await api.login('user1', 'password123');
    const user = await api.getUserData(1);
    console.log('Пользователь:', user);
    
    const products = await api.getProductList();
    console.log('Продукты:', products);
    
    api.logout();
}

main();
```

</details>

<details>
<summary> Работа с БД </summary>

```js
 
 class DatabaseConnector {
   connect(): void {
     console.log("Подключение к базе данных...");
   }

   disconnect(): void {
     console.log("Отключение от базы данных...");
   }
 }

 class QueryExecutor {
   execute(query: string): void {
     console.log(`Выполнение запроса: ${query}`);
   }
}
 

class DatabaseFacade {
  private connector = new DatabaseConnector();
  private executor = new QueryExecutor();

  runQuery(query: string): void {
    this.connector.connect();
    this.executor.execute(query);
    this.connector.disconnect();
  }
}


const facade = new DatabaseFacade();
facade.runQuery("SELECT * FROM users;");

// Вывод:
// Подключение к базе данных...
// Выполнение запроса: SELECT * FROM users;
// Отключение от базы данных...
```

</details>


<details>
<summary>  Работа с HTTP запросами </summary> 

```js
class HttpClient {
  get(url: string): void {
    console.log(`GET запрос к ${url}`);
  }

  post(url: string, data: any): void {
    console.log(`POST запрос к ${url} с данными`, data);
  }

  delete(url: string): void {
    console.log(`DELETE запрос к ${url}`);
  }
}


class HttpFacade {
  private client = new HttpClient();

  fetchData(url: string): void {
    this.client.get(url);
  }

  sendData(url: string, data: any): void {
    this.client.post(url, data);
  }

  removeData(url: string): void {
    this.client.delete(url);
  }
}


const facade = new HttpFacade();
facade.fetchData("/api/users");
facade.sendData("/api/users", { name: "Алиса" });
facade.removeData("/api/users/1");

// Вывод:
// GET запрос к /api/users
// POST запрос к /api/users с данными { name: "Али
```

</details>

