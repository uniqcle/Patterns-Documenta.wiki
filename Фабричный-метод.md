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


abstract class Creator {
  abstract factoryMethod(): Product; 

  someOpeation() {
    const product = this.factoryMethod(); 
    product.use(); 
  }
}


class ConcreteCreatorA extends Creator {
  factoryMethod(): Product {
    return new ConcreteProductA(); 
  }
}

class ConcreteCreatorB extends Creator {
  factoryMethod(): Product {
    return new ConcreteProductB()
  }
}



const creatorA = new ConcreteCreatorA(); 
creatorA.someOpeation(); 

const creatorB = new ConcreteCreatorB(); 
creatorB.someOpeation(); 
```

<details>
<summary> Реализация фабричного метода </summary> 

```js
// Интерфейс продукта
interface IInsurance {
  id: number; 
  status: string; 
  setVehicle: (vehicle: any) => void; 
  submit: () => Promise<boolean>
}


class TFInsurance implements IInsurance {
  id: number; 
  status: string; 
  private _vehicle: any; 

  setVehicle(vehicle: any): void {
    this._vehicle = vehicle
  }

  async submit(): Promise<boolean> {
    const res = await fetch('TF',
      {
        method: 'POST',
        body: JSON.stringify({ vehicle: this._vehicle })
      }
    ); 

    const data = await res.json(); 
    return data.tf.isSuccess; 
  }

}


class ABInsurance implements IInsurance {
  id: number;
  status: string;
  private _vehicle: any;

  setVehicle(vehicle: any): void {
    this._vehicle = vehicle;
  }

  async submit(): Promise<boolean> {
    const res = await fetch("AB", {
      method: "POST",
      body: JSON.stringify({ vehicle: this._vehicle }),
    });

    const data = await res.json();
    return data.ab.isSuccess;
  }
}


abstract class InsuranceFactory {
  db: any; 

  abstract createInsurance(): IInsurance; 

  saveHistory(insurance: IInsurance) {
    this.db.save(insurance.id, insurance.status);
  }
}

class TFInsuranceFactory extends InsuranceFactory {
  
  createInsurance(): TFInsurance {
    return new TFInsurance(); 
  }
}


class ABInsuranceFactory extends InsuranceFactory{
  createInsurance(): ABInsurance {
    return new ABInsurance(); 
  }
}

// получаем фабрику конкретной реализации
const tfInsuranceFactory = new TFInsuranceFactory(); 
const ins = tfInsuranceFactory.createInsurance(); //const ins: TFInsurance
tfInsuranceFactory.saveHistory(ins); 

////////////////////////////////////////

const INSURANCE_TYPE = {
  tf: TFInsurance, 
  ab: ABInsurance
}

type IT = typeof INSURANCE_TYPE; 

class InsuranceFactorySimple {
  db: any;

  createInsurance<T extends keyof IT>(type: T): IT[T] {
    return INSURANCE_TYPE[type]
  }

  saveHistory(insurance: IInsurance) {
    this.db.save(insurance.id, insurance.status);
  }
}

const insFact = new InsuranceFactorySimple();
const instance = new (insFact.createInsurance('tf'))
insFact.saveHistory(instance)
```

</details>
