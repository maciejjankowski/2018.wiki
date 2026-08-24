## Jak korzystać z tego rozdziału
* **D** [Firefox Debugger](https://developer.mozilla.org/pl/docs/Narzędzia/Debugger) - (unverified - page not reachable)  · [#firefox](Index-by-Tag#firefox) [#debugging](Index-by-Tag#debugging)
   * przeklej kawałek kodu i sprawdź jak działa
   * pobaw się, poeksperymentuj

---

# AJAX moje życie

* **B** [AJAX](https://pl.wikipedia.org/wiki/AJAX) - Wikipedia overview of Asynchronous JavaScript and XML, a foundational web technique.  · [#ajax](Index-by-Tag#ajax) [#javascript](Index-by-Tag#javascript) [#web-tech](Index-by-Tag#web-tech)

## Przykładowy przebieg komunikacji
1. Strona ładuje tabelę z danymi
2. Po kliknięciu przycisku "pokaż więcej" do serwera zostaje przesłane żądanie GET zwracające kolejne rekordy w formacie JSON
3. Po otrzymaniu odpowiedzi z rekordami z serwera (zazwyczaj w formacie JSON lub XML) rekordy są dodawane do istniejącej tabeli 

## Podstawowe użycie

### GET

````javascript
var request = new XMLHttpRequest();
request.open('GET', '/my/url', true);

request.onload = function _ajaxOnLoadCallback() {
  if (request.status >= 200 && request.status < 400) {
    // Success!
    var resp = request.responseText;
	console.log("received text", resp)
  } else {
    // We reached our target server, but it returned an error
  }
};

request.onerror = function _ajaxOnErrorCallback() {
  console.log('ALWAYS WRITE ERROR HANDLING!');
};

request.send();
````


### POST
````javascript
var request = new XMLHttpRequest();
request.open('POST', '/my/url', true);
request.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded; charset=UTF-8');
request.send(data);
````

### Co z tym JSONem
W HTTP dane przesyłane i odbierane są zwykłym tekstem, więc jeśli mamy jakąś bardziej skomplikowaną strukturę danych (np. słownik) to musimy ją jakoś zamienić ([zserializować](https://developer.mozilla.org/en-US/docs/Glossary/Serialization)) na zwykły tekst. Można to zrobić na kilka sposobów, np. urlencode, JSON.

JSON:
````
{ "dupa" : "ja sia", "gruba" : "kasia" }
````

URLEncode:
````
dupa=ja%20sia&gruba=kasia
````

Kodowanie / dekodowanie odbywa się za pomocą metod:

````javascript
const obiekt_do_zakodowania = { "dupa" : "ja sia", "gruba" : "kasia" };
const tekst_zakodowany = JSON.stringify()
````

Jeśli popatrzysz na inspektora to zobaczysz jaka jest między nimi różnica.

Co istotne, to ustawić odpowiednie nagłówki dla określonego typu, bo na tej podstawie serwer wie jak obsłużyć te dane, które otrzymuje.

````
Content-Type:
Accept-content-type: 
````


## UWAGI
Jeśli łączysz się z hostem innym niż obecny lub używasz innego portu, np. próbujesz ze strony google.com dostać się na onet.pl to przeglądarka zablokuje takie połączenie ze względów bezpieczeństwa. Aby przeglądarka umożliwiła połączenie, serwer docelowy musi zwrócić odpowiednie nagłówki [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS), zazwyczaj jest to:

````
Access-Control-Allow-Origin: https://amazing.site
````

### Alternatywy

* Fetch
* Websockets
* Promises

### Fetch API
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) jest nowocześniejszym podejściem do AJAXa, które zwraca [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) (warto poczytać [dlaczego używanie promise jest lepsze](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises#Chaining) od callbacków).

````javascript
fetch('http://example.com/movies.json')
  .then(function(response) {
    return response.json();
  })
  .then(function(myJson) {
    console.log(JSON.stringify(myJson));
  });
`````

W przypadku wysyłania zapytań pod inne domeny niż ta na której znajduje się skrypt należy liczyć się z tym, że mogą nam zginąć ciastka, więc jeśli używamy ich do trzymania sesji, to musimy dodać specjalne nagłówki do zapytania, szczegóły w MDN:

* [dla fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch#Supplying_request_options)
* **B** [XMLHttpRequest: withCredentials Property](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/withCredentials) - MDN reference for XMLHttpRequest.withCredentials, controlling cross-origin credential handling.  · [#xhr](Index-by-Tag#xhr) [#cors](Index-by-Tag#cors) [#http](Index-by-Tag#http)

Jak widać fetch posiada całkiem pokaźną listę opcji. Warto je sprawdzić:
````javascript
postData(`http://example.com/answer`, {answer: 42})
  .then(data => console.log(JSON.stringify(data))) // JSON-string from `response.json()` call
  .catch(error => console.error(error));

function postData(url = ``, data = {}) {
  // Default options are marked with *
    return fetch(url, {
        method: "POST", // *GET, POST, PUT, DELETE, etc.
        mode: "cors", // no-cors, cors, *same-origin
        cache: "no-cache", // *default, no-cache, reload, force-cache, only-if-cached
        credentials: "same-origin", // include, same-origin, *omit
        headers: {
            "Content-Type": "application/json; charset=utf-8",
            // "Content-Type": "application/x-www-form-urlencoded",
        },
        redirect: "follow", // manual, *follow, error
        referrer: "no-referrer", // no-referrer, *client
        body: JSON.stringify(data), // body data type must match "Content-Type" header
    })
    .then(response => response.json()); // parses response to JSON
}
````

### Otwórz konsolę i pobaw się kodem powyżej

### BONUS: Jak to połączyć z tabelą danych?

Załóżmy, że na backendzie, z poziomu Pythona czy innego node.js generujesz sobie tabelę i chcesz podpiąć do każdego wiersza przycisk wykonujący jakąś akcję AJAXem... Najczęstszą zagwozdką jest jak odpalić funkcję w backenedzie. Np. tak:
````html
<tr>
  <td>{{wiersz.id}}</td>
  <td>{{wiersz.nazwa}}</td>
  <td>{{wiersz.opis}}</td>
  <td><button onclick="ajaxDelete( {{wiersz.id}} )">x</button></td>
</tr>
````

A jeśli podpinasz handlery używając `addEventListener` to możesz użyć dataset, by podpiąć id do klikanego przycisku, a potem odczytać to id w obsłudze zdarzenia.
````html
<tr>
  <td>{{wiersz.id}}</td>
  <td>{{wiersz.nazwa}}</td>
  <td>{{wiersz.opis}}</td>
  <td><button data-id="{{wiersz.id}}" class="row-delete-button">x</button></td>
</tr>
````

````javascript
const deleteButtons = document.querySelectorAll(".row-delete-button");
for (let button of deleteButtons){
  button.addEventListener("click", handleDeleteClick);
}

function handleDeleteClick(e){
  console.log("about to delete:", e.target.dataset.id);
  ajax.delete(`http://url.to/${e.target.dataset.id}`)
}
````

## Also filed here

* **B** [Serialization](https://developer.mozilla.org/en-US/docs/Glossary/Serialization) - MDN definition of serialization: converting objects and data for network transfer or storage.  · [#serialization](Index-by-Tag#serialization) [#data-format](Index-by-Tag#data-format)
* **B** [Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) - MDN guide to using JavaScript's Fetch API for making HTTP requests and handling responses.  · [#fetch-api](Index-by-Tag#fetch-api) [#http](Index-by-Tag#http) [#javascript](Index-by-Tag#javascript)
* **B** [Using Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) - MDN guide explaining promises and how they handle asynchronous operations in JavaScript.  · [#promises](Index-by-Tag#promises) [#async](Index-by-Tag#async) [#javascript](Index-by-Tag#javascript)
* **B** [Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) - HTTP mechanism allowing servers to permit cross-origin resource requests from browsers.  · [#cors](Index-by-Tag#cors) [#http](Index-by-Tag#http) [#web-api](Index-by-Tag#web-api)
* **B** [Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools/) - Official guide to debugging and optimizing web applications using Chrome DevTools.  · [#chrome](Index-by-Tag#chrome) [#debugging](Index-by-Tag#debugging) [#devtools](Index-by-Tag#devtools)

<!-- curator-nav -->

---
**Across all years**: [Highlights](https://github.com/maciejjankowski/2026/wiki/Highlights) · [Index-All-Years](Index-All-Years)

**2018**: [Home](Home) · [Best-Of](Best-Of) · [By tag](Index-by-Tag) · [By category](Index-by-Category) · [For Maciek](For-Maciek) · [Dead links](Dead-Links) · [Noise](Noise)

**Other years**: [2019](https://github.com/maciejjankowski/2019/wiki) · [2020](https://github.com/maciejjankowski/2020/wiki) · [2021](https://github.com/maciejjankowski/2021/wiki) · [2022](https://github.com/maciejjankowski/2022/wiki) · [2023](https://github.com/maciejjankowski/2023/wiki) · [2024](https://github.com/maciejjankowski/2024/wiki) · [2025](https://github.com/maciejjankowski/2025/wiki) · [2026](https://github.com/maciejjankowski/2026/wiki)
