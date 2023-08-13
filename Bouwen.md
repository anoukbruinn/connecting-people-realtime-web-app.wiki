Ik heb voor het bouwen eerst een breakdown schets gemaakt. 
<img width="500" alt="Scherm­afbeelding 2023-06-25 om 18 58 18" src="https://github.com/anoukbruinn/connecting-people-realtime-web-app/assets/112856687/cc5abafc-2e82-4a14-8ad8-39da72355c3e">

Deze heb ik daarna uitgewerkt. Niet alleen in ejs en css maar ook een deel js. 

Hieronder heb ik een deel code. 

## ejs

Ik heb hierbij gewerkt met een container, in deze container zit weer een form element waar je de tekst kunt typen. 

```ejs
<a id="open-popup"><i class="fa-brands fa-envira"></i></a>

<div id="chatboxContainer">
  <div class="chatbox">
    <span class="close-popup">&times;</span>
    <h1>Buurtchat</h1>
    <p>Voor al je vragen of gewoon een praatje</p>

    <!-- State messages -->
    <span class="loading">Berichten aan het inladen...</span>
    <span class="empty">Er zijn nog geen berichten hier, typ iets om te kijken of er iemand reageert.</span>
    <!-- <span class="offline">Er gaat iets mis met de verbinding, we proberen de connectie te herstellen...</span> -->

    <ul></ul>

        <form>
          <input type="text" autocomplete="off" class="chatbot-btn" />
          <button><span>Send</span></button>
        </form>
  </div>
</div>

```
## JavaScript 



```js 
// Luister naar een message van een gebruiker
  client.on("message", (message) => {
    // Check de maximum lengte van de historie
    while (history.length > historySize) {
      history.shift();
    }

```