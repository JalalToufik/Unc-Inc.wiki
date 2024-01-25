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
## Login form

* Hier ga ik de Login pagina uitwerken, ik ben begonnen met het opzetten van een simple layout.

<img width="378" alt="Scherm­afbeelding 2024-01-25 om 05 49 42" src="https://github.com/JalalToufik/Unc-Inc/assets/112856590/d6904deb-de73-4d8b-93c8-b53eca4e8aa3">


* Het is de bedoeling dat de user kan inloggen met username "uncinc" en password "letmein". Hiervoor heb ik een [tutorial](https://contactmentor.com/login-form-react-js-code/) gevolgd aangezien ik dit nooit eerder heb gedaan.

1. Verklaar React-States voor foutmeldingen en voor wat is ingediend.

```
const [errorMessages, setErrorMessages] = useState({});
const [isSubmitted, setIsSubmitted] = useState(false);
```






