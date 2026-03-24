**Паттерн Стратегия** (Strategy) — это поведенческий паттерн проектирования, который позволяет выбирать алгоритм выполнения задачи во время выполнения программы , а не жёстко прописывать его в коде. Это даёт возможность легко менять поведение объекта , не изменяя его реализацию.

```js
interface CalculationStrategy {
  calculate(a: number, b: number): number; 
}


class AddStrategy implements CalculationStrategy {
  calculate(a: number, b: number): number {
    return a + b; 
  }
}

class MultiplyStrategy implements CalculationStrategy {
  calculate(a: number, b: number): number {
    return a * b; 
  }
}

class Calculator {
  private strategy!: CalculationStrategy; 

  setStrategy(strategy: CalculationStrategy) {
    this.strategy = strategy; 
  }

  execute(a: number, b: number): number {
    return this.strategy.calculate(a, b);
  }
}

const calculator = new Calculator();
calculator.setStrategy(new AddStrategy()); 
console.log(calculator.execute(1, 2));


calculator.setStrategy(new MultiplyStrategy());
console.log(calculator.execute(1, 2));
```

<details>
<summary> Работа с разными API </summary> 

```js
interface ApiService {
  getData(url: string): Promise<any>;
}

// Конкретные стратегии

class FetchApiService implements ApiService {
  async getData(url: string): Promise<any> {
    const response = await fetch(url);
    return await response.json();
  }
}

class AxiosApiService implements ApiService {
  async getData(url: string): Promise<any> {
    const response = await axios.get(url);
    return response.data;
  }
}

// Контекст

class DataService {
  private api!: ApiService;

  setApi(api: ApiService) {
    this.api = api;
  }

  async fetchData(url: string): Promise<any> {
    return await this.api.getData(url);
  }
}

// Использование

const service = new DataService();

// Используем Fetch API
service.setApi(new FetchApiService());
await service.fetchData("https://api.example.com/data");

// Меняем на Axios
service.setApi(new AxiosApiService());
await service.fetchData("https://api.example.com/data");
```

</details> 

<details>
<summary> Авторизация </summary> 

```js
class User {
  githubToken: string;
  jwtToken: string;
}

interface AuthStrategy {
  auth(user: User): boolean;
}

class Auth {
  constructor(private strategy: AuthStrategy) {}

  setStrategy(strategy: AuthStrategy) {
    this.strategy = strategy;
  }

  public authUser(user: User): boolean {
    return this.strategy.auth(user);
  }
}

class JWTStrategy implements AuthStrategy {
  auth(user: User): boolean {
    if (user.jwtToken) {
      return true;
    }
    return false;
  }
}

class GithubStrategy implements AuthStrategy {
  auth(user: User): boolean {
    if (user.githubToken) {
      /// идет в API
      return true;
    }
    return false;
  }
}

const user = new User();
user.jwtToken = "token";

const auth = new Auth(new JWTStrategy());
console.log(auth.authUser(user));

auth.setStrategy(new GithubStrategy());
console.log(auth.authUser(user));
```

</details>
