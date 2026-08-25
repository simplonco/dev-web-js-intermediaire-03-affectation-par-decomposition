---
title: "JS Intermédiaire 03 - Affectation par décomposition"
description: "Découvre comment déclarer des variables à partir du contenu d'un objet ou tableau"
show_toc: true
---

# À la fin de cette ressource, tu comprendras:

- ✅ Qu'est-ce que la **décomposition** (destructuring) et comment l'utiliser
- ✅ Comment utiliser la syntaxe "rest" (`...`) dans la décomposition

## Préalables

[JS Basics 07 - Les tableaux](https://simplonco.github.io/dev-web-js-basics-07-les-tableaux/)

[JS Basics 09 - Les objets](https://simplonco.github.io/dev-web-js-basics-09-les-objets/)

## Introduction

Dans cette ressource, tu vas découvrir la déstructuration d'objets et de tableaux, une méthode bien pratique et très utilisée pour raccourcir le code.

![image](images/destructuring.jpeg)


## Décomposer pour mieux régner

### Objets

Des fois, il peut être pratique de déclarer des variables pointant une propriété d'un objet, comme ceci :

```js
const product = { name: "socks", price: 5, color: "red" };
const name = product.name;
const price = product.price;
const color = product.color;

console.log(`Those ${color} ${name} cost ${price} euros`);
```

La décomposition permet de raccourcir ce code :

```js
const product = { name: "socks", price: 5, color: "red" };
const { name, price, color } = product;

console.log(`Those ${color} ${name} cost ${price} euros`);
```

Ici, on déclare **des variables avec le même nom que les clés de l'objet** sur lequel on vient extraire les informations.

### Tableaux

Ce code est bien trop verbeux :

```javascript 
const animals = ["Hubert", "Rosemary", "Paul"];
const hamster = animals[0]; 
const kiwi = animals[1]; 
const guineaFowl = animals[2]; 

console.log(hamster); // "Hubert"
console.log(kiwi); // "Rosemary"
console.log(guineaFowl); // "Paul"
```

Heureusement, la décomposition fonctionne également avec les tableaux ! Seule la syntaxe change :

```javascript 
const animals = ["Hubert", "Rosemary", "Paul"];
const [hamster, kiwi, guineaFowl] = animals;

console.log(hamster); // "Hubert"
console.log(kiwi); // "Rosemary"
console.log(guineaFowl); // "Paul"
```

La déstructuration de tableau crée automatiquement des variables qui correspondent à un ou plusieurs éléments d'un tableau.
Dans cet exemple, tu peux voir que nous pouvons attribuer des variables (labels) spécifiques aux valeurs contenues dans les tableaux. le premier label entre les crochets désignera le premier élément du tableau, le deuxième désignera le second élément et ainsi de suite.

Essaie par toi même !

### 🔬 Expérience

Utilise la méthode de déstructuration pour créer des variables à partir d'un tableau.

```codesandbox
https://codesandbox.io/s/destructuring-1-gq9d8
```

{% capture my_html %}
<!DOCTYPE html>
<html>
  <head>
    <title>Parcel Sandbox</title>
    <meta charset="UTF-8" />
  </head>

  <body>
    <h1>Exercise Destructuring 1</h1>
    <p>
      Here you'll find an array containing emojis of fruits, create a variable
      for each element using array destructuring
    </p>
  </body>
</html>

{% endcapture %}


{% capture my_js %}
const fruits = ["🍏", "🍍", "🥝", "🥑", "🍒", "🍓"];

// Write your code here

{% endcapture %}

{% include playground.html
  id="demo"
  initial_html=my_html
  default_tab="js"
  initial_js=my_js
%}

<details markdown="1">
<summary>Show solution</summary>
```javascript
const [apple, ananas, kiwi, avocado, cherry, strawberry] = fruits;
console.log(apple); // 🍏
console.log(ananas); // 🍍
```
</details>


## syntaxe "rest"

### Objets

Un exemple vaut plus que 1000 mots:

{% capture my_js %}
const product = { name: "socks", price: 5, color: "red", size: "M", brand: "HappySocks" };

// On extrait name et price, le reste va dans "others"
const { name, price, ...others } = product;

console.log(name);      // "socks"
console.log(price);     // 5
console.log(others);    // { color: "red", size: "M", brand: "HappySocks" }

// Autre exemple avec un profil utilisateur
const user = { id: 1, username: "johndoe", email: "john@example.com", role: "admin", active: true };

const { id, username, ...profile } = user;

console.log(id);        // 1
console.log(username);  // "johndoe"
console.log(profile);   // { email: "john@example.com", role: "admin", active: true }
{% endcapture %}

{% include playground.html
  id="rest-objects"
  initial_js=my_js
  default_tab="js"
%}

Comme tu peux le voir, l'opérateur `...` utilisé juste avant l'accolade fermante de la décomposition permet de désigner **le reste des propriétés de l'objet**. 
Autrement dit, le nom de variable suivant les `...` référencera **un nouvel objet contenant les propriétés qui n'ont pas été citées dans les accolades de la décomposition**. 

### Tableaux

L'opérateur "rest" (`...`) peut aussi symboliser ce qu'il reste d'un tableau. Par exemple, nous pourrions créer deux variables et ensuite une troisième qui contiendrait le reste du tableau :

```javascript 
const animals = ["Hubert", "Rosemary", "Paul", "Pierre"];
const [hamster, kiwi, ...others ] = animals;

console.log(hamster); // "Hubert"
console.log(kiwi); // "Rosemary"
console.log(others); // ["Paul", "Pierre"];
```

### 🔬 Expérience

Crée deux variables pour les deux premiers fruits et utilise l'opérateur rest pour les dernier.

{% capture my_html %}
<h1>Exercise Destructuring 1</h1>
    <p>
      Here you'll find an array containing emojis of fruits, create a variable
      for each element using array destructuring
    </p>
{% endcapture %}

{% capture my_js %}
const fruits = ["🍏", "🍍", "🥝", "🥑", "🍒", "🍓"];

// Write your code here

{% endcapture %}

{% include playground.html
  id="demo"
  initial_html=my_html
  initial_js=my_js
  default_tab="js"
%}

<details markdown="1">
<summary>Show solution</summary>

```javascript
const [apple, ananas, ...otherFruits] = fruits ;
console.log(apple); // 🍏
console.log(ananas); // 🍍
console.log(otherFruits); // ["🥝", "🥑", "🍒", "🍓"]
console.log('Hello');
```
</details>

---

**Destructuring assignments**

La doc officielle où tu pourras en apprendre plus sur la décomposition

[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
{:.alert-info}