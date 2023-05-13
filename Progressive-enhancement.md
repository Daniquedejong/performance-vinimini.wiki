# Progressief Enhancement
## Navbar

Tijdens het bouwen van de ``` nav ``` wilden we op mobile first een hamburgermenu navbar bouwen. Dit doe je met ``` javascript ```, daarna dachten we aan de mensen die oude devices gebruiken en dat sommigen geen ``` javascript ``` hebben.

Eerst heeft Badr het hamburgermenu gebouwd met javascript. Hoe hij dat heeft gedaan kan je terug vinden in de [bouwfase](https://github.com/iBadr49/performance-vinimini/wiki/3.-Bouwen), daarna heeft hij een ``` noscript ``` code geschreven en daar heeft hij een andere style gemaakt voor de ``` nav ``` wanneer ``` javascript ``` disabeld is. Dit heeft hij mij allemaal goed uitgelegd en ik kon hier goed van leren!

- Zie hieronder
```css
    <!-- Navbar when Javascript is disabeld -->
    <noscript>
      <style>
        .toggle {
          display: none;
        }
        .no-js-nav {
          display: flex;
          align-items: center;
          padding: 1rem;
          background-color: #f7f7f7;
          border-bottom: 1px solid #ddd;
        }

        .no-js-nav ul {
          list-style: none;
          margin: 0;
          padding: 0;
          display: flex;
          align-items: center;
          overflow-y: scroll;
        }

        .no-js-nav li {
          padding: 0 1rem;
        }

        .no-js-nav a {
          text-decoration: none;
          color: #333;
          font-size: 1.5rem;
          font-weight: bold;
        }
      </style>
```
```html
      <nav class="no-js-nav">
        <ul>
          <li><a href="#">Voor Mini</a></li>
          <li><a href="/producten">Producten</a></li>
          <li><a href="#">Over ons</a></li>
          <li><a href="#">Contact</a></li>
        </ul>
      </nav>
    </noscript> 
```

Verder heb ik aan performance gewerkt. Wat ik hieraan heb gedaan kan je lezen in de [living styleguide](https://github.com/Daniquedejong/performance-vinimini/wiki/Living-styleguide) pagina.