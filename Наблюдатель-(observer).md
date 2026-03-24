```js
interface Observer {
  update(subject: Subject): void;
}

interface Subject {
  getState(): number; 
  attach(observer: Observer): void;
  detach(observer: Observer): void;
  notify(): void;
}

class ConcreteObserverA implements Observer {
  update(subject: Subject) {
    console.log("ConcreteObserverA: Получено обновление");
  }
}

class ConcreteObserverB implements Observer {
  update(subject: Subject) {
     console.log(`ConcreteObserverB: Новое состояние — ${subject.getState()}`);
  }
}

class ConcreteSubject implements Subject {
  private observers: Observer[] = [];
  private state: number = 0;

  getState(): number {
    return this.state;
  }

  setState(newState: number): void {
    this.state = newState;
    this.notify();
  }

  attach(observer: Observer) {
    this.observers.push(observer);
  }

  detach(observer: Observer) {
    return (this.observers = this.observers.filter((ob) => ob !== observer));
  }

  notify() {
    for (const observer of this.observers) {
      observer.update(this);
    }
  }
}

const subject = new ConcreteSubject();
const observerA = new ConcreteObserverA();

subject.attach(observerA);
subject.setState(10);
console.log(subject.getState());

subject.setState(20);
console.log(subject.getState());
```


<details>
<summary> Chat </summary> 

```js
interface IUser {
  update(chat: IChat): void;
}

interface IChat {
  attach(user: IUser): void;
  detach(user: IUser): void;
  notify(): void;
  getLastMessage(): string;
}

class User implements IUser {
  constructor(private name: string) {}

  update(chat: IChat): void {
    console.log(`${this.name}: Новое сообщение ${chat.getLastMessage()}`);
  }
}

class Chat implements IChat {
  private users: IUser[] = [];
  private messages: string[] = [];

  addMessage(message: string) {
    this.messages.push(message);
    this.notify();
  }

  getLastMessage(): string {
    return this.messages[this.messages.length - 1];
  }

  attach(user: IUser): void {
    this.users.push(user);
  }

  detach(user: IUser): void {
    this.users = this.users.filter((u) => u !== user);
  }

  notify(): void {
    this.users.forEach((u) => u.update(this));
  }
}

const chat = new Chat();
const alice = new User("Alice");
const bob = new User("Bob");

chat.attach(alice);
chat.attach(bob);

chat.addMessage("Привет, все!");

chat.detach(bob);
chat.addMessage("Как дела?");
```

</details> 


<details>
<summary> EventEmitter в Node.js </summary> 

В Node.js часто используют ```EventEmitter``` — он работает по принципу Observer.

```js
import { EventEmitter } from 'events';

class OrderService extends EventEmitter {
  placeOrder(orderId: string) {
    console.log(`Заказ ${orderId} оформлен`);
    this.emit('orderPlaced', orderId);
  }
}

const service = new OrderService();

// Подписываемся
service.on('orderPlaced', (id: string) => {
  console.log(`[EmailService] Отправляем подтверждение по email для заказа ${id}`);
});

service.on('orderPlaced', (id: string) => {
  console.log(`[SMSService] Отправляем SMS для заказа ${id}`);
});

service.placeOrder("123");
// Заказ 123 оформлен
// [EmailService] Отправляем подтверждение по email для заказа 123
// [SMSService] Отправляем SMS для заказа 123
```

```EventEmitter``` — это реализация Observer в Node.js.

Метод ```emit()``` — уведомляет всех подписчиков.

Подписка происходит через ```on()```.

</details> 


<details>
<summary> Система мониторинга акций </summary> 

```js
// Типы для примера
interface StockPrice {
    symbol: string;
    price: number;
    change: number;
}

// Субъект - биржа акций
class StockExchange implements Subject {
    private observers: Observer[] = [];
    private stocks: Record<string, StockPrice> = {};

    attach(observer: Observer): void {
        if (!this.observers.includes(observer)) {
            this.observers.push(observer);
        }
    }

    detach(observer: Observer): void {
        const index = this.observers.indexOf(observer);
        if (index !== -1) {
            this.observers.splice(index, 1);
        }
    }

    notify(symbol?: string): void {
        if (symbol) {
            // Уведомляем только об изменении конкретной акции
            const stock = this.stocks[symbol];
            if (stock) {
                for (const observer of this.observers) {
                    if (observer instanceof StockTrader) {
                        const trader = observer as StockTrader;
                        if (trader.interestedSymbols.includes(symbol)) {
                            observer.update(stock);
                        }
                    } else {
                        observer.update(stock);
                    }
                }
            }
        } else {
            // Уведомляем обо всех изменениях
            for (const observer of this.observers) {
                observer.update(this.stocks);
            }
        }
    }

    updateStockPrice(symbol: string, price: number): void {
        const previousPrice = this.stocks[symbol]?.price || price;
        const change = ((price - previousPrice) / previousPrice) * 100;

        this.stocks[symbol] = {
            symbol,
            price,
            change: parseFloat(change.toFixed(2))
        };

        console.log(`Акция ${symbol} изменилась: $${price} (${change > 0 ? '+' : ''}${change}%)`);
        this.notify(symbol);
    }
}

// Наблюдатель - трейдер
class StockTrader implements Observer {
    constructor(
        public name: string,
        public interestedSymbols: string[]
    ) {}

    update(data: StockPrice | Record<string, StockPrice>): void {
        if ('symbol' in data) {
            // Обновление одной акции
            if (this.interestedSymbols.includes(data.symbol)) {
                console.log(`[${this.name}] Получено обновление по ${data.symbol}: $${data.price} (${data.change}%)`);
                this.makeDecision(data);
            }
        } else {
            // Обновление всех акций (можно фильтровать по интересующим)
            for (const symbol of this.interestedSymbols) {
                if (data[symbol]) {
                    console.log(`[${this.name}] Обновление по ${symbol}: $${data[symbol].price}`);
                }
            }
        }
    }

    private makeDecision(stock: StockPrice): void {
        if (stock.change > 5) {
            console.log(`[${this.name}] Решаю продать ${stock.symbol} (сильный рост)`);
        } else if (stock.change < -3) {
            console.log(`[${this.name}] Решаю купить ${stock.symbol} (проседание цены)`);
        }
    }
}

// Использование
const exchange = new StockExchange();

// Создаем трейдеров с разными интересами
const dayTrader = new StockTrader("Дневной трейдер", ["AAPL", "GOOGL"]);
const swingTrader = new StockTrader("Свинг трейдер", ["TSLA", "AMZN"]);
const longTermInvestor = new StockTrader("Инвестор", ["AAPL", "TSLA", "MSFT"]);

// Подписываем трейдеров
exchange.attach(dayTrader);
exchange.attach(swingTrader);
exchange.attach(longTermInvestor);

// Имитируем изменения цен
exchange.updateStockPrice("AAPL", 150.25); // Уведомятся dayTrader и longTermInvestor
exchange.updateStockPrice("TSLA", 650.80); // Уведомятся swingTrader и longTermInvestor
exchange.updateStockPrice("GOOGL", 2800.50); // Уведомится только dayTrader
exchange.updateStockPrice("MSFT", 250.75); // Уведомится только longTermInvestor
exchange.updateStockPrice("AMZN", 3200.00); // Уведомится только swingTrader
```

</details>


