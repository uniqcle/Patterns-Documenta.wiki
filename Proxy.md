Паттерн Proxy — это структурный паттерн проектирования, который предоставляет объект-заместитель, контролирующий доступ к другому объекту. Прокси может выполнять дополнительные действия до или после обращения к основному объекту.

Основная идея
Proxy служит обёрткой вокруг реального объекта и может:

* Контролировать доступ к оригинальному объекту (ленивая загрузка, проверка прав).

* Добавлять логирование, кеширование, валидацию.

* Избегать дорогих операций (например, загрузки больших данных).
```js
interface Database {
    query(sql: string): void;
}

class RealDatabase implements Database {
    query(sql: string): void {
        console.log(`Выполнение запроса: ${sql}`);
    }
}

// Proxy для проверки прав доступа
class ProtectedDatabaseProxy implements Database {
    constructor(private database: RealDatabase, private hasAccess: boolean) {}

    query(sql: string): void {
        if (!this.hasAccess) {
            console.log("Ошибка: Нет доступа к базе данных!");
            return;
        }
        this.database.query(sql);
    }
}

// Использование
const db = new RealDatabase();
const userProxy = new ProtectedDatabaseProxy(db, false);
const adminProxy = new ProtectedDatabaseProxy(db, true);

userProxy.query("SELECT * FROM users"); 
// Ошибка: Нет доступа к базе данных!

adminProxy.query("DROP TABLE users"); 
// Выполнение запроса: DROP TABLE users
```

Обработка платежа

```js

interface IPaymentAPI {
  getPaymentDetails(id: number): IpaymentDetail | undefined; 
}

interface IpaymentDetail {
  id: number; 
  sum: number
}

class PaymentAPI implements IPaymentAPI {
  private data = [{id: 1, sum: 1000}]

  getPaymentDetails(id: number): IpaymentDetail | undefined{
    return this.data.find(d => d.id === id)
  }
}

class PaymentAccessProxy implements IPaymentAPI {
  constructor(private api: PaymentAPI, private userId: number) { }
  
  getPaymentDetails(id: number): IpaymentDetail | undefined {
    if (this.userId === 1) {
      return this.api.getPaymentDetails(id)
    }
    console.log('Попытка получить данные платежа')
    return undefined; 
  }
}

const proxy = new PaymentAccessProxy(new PaymentAPI(), 1)
console.log(proxy.getPaymentDetails(1));

const proxy2 = new PaymentAccessProxy(new PaymentAPI(), 1);
console.log(proxy2.getPaymentDetails(2));
```
