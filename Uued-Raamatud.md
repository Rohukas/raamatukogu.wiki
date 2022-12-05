Lehel "Uued Raamatud" näeb uusi raamatuid ning saab neid lemmikuteks teha. Lemmikute valik salvestub `localStorage`'isse JSON failina.

Raamatute tabeli loob JavaScript'i fail `uuedraamatud.js`. Selle tõttu on raamatute lisamine kasutaja jaoks väga lihtne: tuleb ainult lisada pealkiri, autor, poster ja ühe võrra suurem _id_.  

Näiteks
```
{
  id: 8,
  title: "The Maze Runner",
  author: "James Dashner",
  image: "images/covers/maze-runner.jpg",
},
```
mis näeb välja kui

![image](https://user-images.githubusercontent.com/23283668/205644259-d37ca586-3be3-4d6d-a6a5-c4bbe9fb3d1c.png)
