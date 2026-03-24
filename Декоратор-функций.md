функция-декоратор

```js
function sendRequest(url: string, data: any): void {
  console.log(`Отправляю даные ${url}: `, data)
}

// функция декоратор
function withJsonSerialization<F extends (url: string, data: any) => void>(fn: F): (url: string, data: any) => void {
  
  return function (url, data) {
    const serializeData = JSON.stringify(data); 
    return fn(url, serializeData)
  }
}

const sendJsonRequest = withJsonSerialization(sendRequest)
sendJsonRequest("api/", { key: "value" })
```

Еще одна функция-декоратор

```js
interface IUserService {
  users: number;
  getUsersDb(): number;
}

class UserService implements IUserService {
  users: number = 1000;

  getUsersDb(): number {
    return this.users;
  }
}


function nullUsers(obj: IUserService) {
  obj.users = 0; 
  return obj; 
}

console.log(new UserService().getUsersDb())
console.log(nullUsers(new UserService()).getUsersDb() )
```