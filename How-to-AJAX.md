# Scenarium
1. cześć tu Maciej, jestem mentorem w Codecool i opowiem Wam dziś o AJAXie, czyli o tym jak pobierać dane z serwera w tle, nie odświeżając strony
2. Czym jest AJAX, skąd ta nazwa, jak działa mechanizm
3. Kiedy używać, na co uważać
4. Obsługa błędów


---

# AJAX moje życie

**AJAX** jest zbiorczą nazwą mechanizmu komunikowania się z serwerem aplikacji za pomocą Javascriptu, bez konieczności przeładowania całej strony [wikipedia](https://pl.wikipedia.org/wiki/AJAX)

## Przykładowy przebieg komunikacji
1. Strona ładuje tabelę z danymi
2. Po kliknięciu przycisku "pokaż więcej" do serwera zostaje przesłane żądanie GET zwracające kolejne rekordy w formacie JSON
3. Po otrzymaniu odpowiedzi z rekordami z serwera (zazwyczaj w formacie JSON lub XML) rekordy są dodawane do istniejącej tabeli 


## GET

````javascript
var request = new XMLHttpRequest();
request.open('GET', '/my/url', true);

request.onload = function() {
  if (request.status >= 200 && request.status < 400) {
    // Success!
    var resp = request.responseText;
  } else {
    // We reached our target server, but it returned an error

  }
};

request.onerror = function() {
  console.log('ALWAYS WRITE ERROR HANDLING!');
};

request.send();
````


## POST
````javascript
var request = new XMLHttpRequest();
request.open('POST', '/my/url', true);
request.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded; charset=UTF-8');
request.send(data);
````

## JSON
Dane przesyłane i odbierane można zapisać ([serializować](/#)) na kilka sposobów, np. urlencode, JSON.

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
Jeśli łączysz się z hostem innym niż obecny lub używasz innego portu, np. próbujesz ze strony google.com dostać się na onet.pl to przeglądarka zablokuje takie połączenie ze względów bezpieczeństwa. Aby przeglądarka umożliwiła połączenie, serwer docelowy musi zwrócić odpowiednie nagłówki CORS, zazwyczaj jest to:

````
Access-Control-Allow-Origin: https://amazing.site
````

### Alternatywy

* Fetch
* Websockets
* Promises

### Fetch API
````javascript
fetch('http://example.com/movies.json')
  .then(function(response) {
    return response.json();
  })
  .then(function(myJson) {
    console.log(JSON.stringify(myJson));
  });
`````
It is worth noting that fetch does not send cookies by default, so if you rely on cookie-based authentication / session control, you must provide extra options to the fetch request.
i.e. 
````javascript
https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/withCredentials
````


### Przykłady kodu znajdziesz
w gistach, jsbin, codepen, albo otwórz konsolę i wklej to
