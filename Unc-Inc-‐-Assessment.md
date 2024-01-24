# 1.Analyse

**Framework - React**

* Dit is mijn eerste keer dat ik ga werken met React. Hiervoor heb ik een korte [tutorial](https://www.youtube.com/watch?v=9D1x7-2FmTA&ab_channel=NetNinja) bekeken hoe dit in z'n werking gaat.

***

# 2.Bouwen

## Installatie

Ik ben begonnen met het installeren van React doormiddel van: `yarn create react-app my-app`. Helaas werkte deze niet aangezien ik en te hoge versie heb van `Node`. 

Hierdoor ben ik toch `NPM` gaan gebruiken en heb ik zo `React` kunnen installeren.

## Router-dom

Na wat onderzoek, ben ik erachter gekomen dat React gebruikt maakt van een bibliotheek die routing in React-webtoepassingen mogelijk maakt, of terwijl `React-Router-Dom`. Dit moet je installeren doormiddel `npm install react-router-dom`.

Hierdoor kon ik mijn eerste route aanmaken, zoals hieronder te zien:

```
  <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />}> </Route>
      </Routes>
    </BrowserRouter>

```







