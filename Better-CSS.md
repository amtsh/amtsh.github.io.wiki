### Better naming convention in css

***
BEM naming convention
* Block: The sole root of the component.
* Element: A component part of the Block.
* Modifier: A variant or extension of the Block.
***

Bad

```
.room { }
.door { }
.kitchen { }
```

```
.person { }
.person_head { }
.person_tall { }
```


Good

```
.room { }
.room__door { }
.room--kitchen { }
```


```
.person { }
.person__head { }
.person__head--small { }
.person--tall { }

```

### Single Responsibility Principle

> …the single responsibility principle states that every context (class, function, variable, etc.) should have a single responsibility, and that responsibility should be entirely encapsulated by the context.


Bad


```
.error-message {
  display: block;
  padding: 10px;
  border-top: 1px solid #f00;
  border-bottom: 1px solid #f00;
  background-color: #fee;
  color: #f00;
  font-weight: bold;
}

.success-message {
  display: block;
  padding: 10px;
  border-top: 1px solid #0f0;
  border-bottom: 1px solid #0f0;
  background-color: #efe;
  color: #0f0;
  font-weight: bold;
}

```
These classes are handling quite a lot: layout, structure, and cosmetics. We also have a lot of repetition.

Good

```
.box {
  display: block;
  padding: 10px;
}


.message {
  border-style: solid;
  border-width: 1px 0;
  font-weight: bold;
}

.message--error {
  background-color: #fee;
  color: #f00;
}

.message--success {
  background-color: #efe;
  color: #0f0;
}
```

### Open/Closed Principle

> software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification.

Bad 

```
.box {
  display: block;
  padding: 10px;
}

.content .box {
  padding: 20px;
}
```

Good 

```
.box {
  display: block;
  padding: 10px;
}

.box--large {
  padding: 20px;
}
```