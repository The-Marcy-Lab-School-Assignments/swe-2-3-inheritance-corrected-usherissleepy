# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):

- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

In your own words, define what **inheritance** is in object-oriented programming. Then, explain what benefits it provides to developers who use it. Consider what problem it solves — what would be harder or messier without inheritance?

## Response 1

In object-oriented programming, inheritance occurs when one class inherits methods and attributes from another class, which is called the parent class, and the one inheriting the methods is the child class. This implies that the child class can maintain its own distinct behavior while reusing the parent class's code. It's useful since it eliminates the need to write the same code over and over again, keeping it cleaner and simpler to maintain. It would be more difficult and could cause errors to introduce new kinds of objects without inheritance, because new classes may build upon existing ones. It also makes it easy to expand programs as they expand.

## Prompt 2

Consider these classes:

```js
class Animal {
  eat() {
    return "eating";
  }
}

class Dog extends Animal {
  bark() {
    return "woof";
  }
}

class Puppy extends Dog {
  play() {
    return "playing";
  }
}

const rex = new Puppy();
```

Explain what happens when `rex.eat()` is invoked. In your answer, describe the role of **inheritance** and the **prototype chain**.

## Response 2

When you run rex.eat(), JavaScript first looks to see if rex itself has an eat method. Puppy doesn’t, so it checks its parent, Dog. Dog doesn’t have it either, so JavaScript keeps going up the chain until it reaches Animal, which does have the method. This is inheritance in action: Puppy can borrow methods from its “ancestors” without having to define them itself. That’s why rex.eat() ends up giving you "eating", even though Puppy never actually defines eat.

## Prompt 3

Look at these classes:

```js
class Employee {
  constructor(name, salary) {
    this.name = name;
    this.salary = salary;
  }
  getDetails() {
    return `${this.name} earns $${this.salary}`;
  }
}

class Manager extends Employee {
  constructor(name, salary, department) {
    super(name, salary);
    this.department = department;
  }

  getDetails() {
    return `${super.getDetails()} - Department: ${this.department}`;
  }
}
```

Complete the `Manager` class by filling in the `constructor` and `getDetails` methods. Explain why you need to use `super` in each method and what would happen if you didn't use it.

## Response 3

In the constructor, `super(name, salary)` makes sure the parent `Employee` sets up name and salary correctly. If you skip that, `this.name` and `this.salary` end up undefined, and JavaScript will throw an error if you try to use `this` before calling `super()`. Then for `getDetails()`, calling `super.getDetails()` is basically a shortcut; you get the Employee version without having to rewrite it yourself. Otherwise, you’d be typing name and salary over and over, which is annoying and easy to mess up. Using super like this keeps things cleaner and makes inheritance useful, instead of just extra typing.
