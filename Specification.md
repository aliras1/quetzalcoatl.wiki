# Requirements
## Functional requirements

### Textual description of requirements
>  A félév során egy open source alkalmazást kell elkészíteni csapatokban. A projekt célja a tanult módszerek alkalmazása a gyakorlatban, egy biztonságkritikus szoftver teljes tervezési, fejlesztési, és tesztelési folyamatának az elvégzése. Egy olyan online áruházat kell készíteni, amiben egyedi formátumú animált képeket lehet böngészni. A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. A teljes rendszer kell, hogy tartalmazzon egy HTTP(S) protokollon elérhető távoli szolgáltatást, valamint az ahhoz tartozó webes vagy mobil klienst.
>
> Felhasznált formátumok:
>  * CAFF fájlformátum
>    * tömörítés nélküli animációformátum
>    * CIFF képek tárolására alkalmas
>    * az animációhoz tartozó metaadatokat tárolja
>    * Példa fájlok a teszteléshez
>  * CIFF fájlformátum
>    * tömörítés nélküli képformátum
>    * pixel informácikat tartalmaz
>    * a képhez tartozó metaadatokat tárolja
>
>  Követelmények:
>   * Funkcionalitás
>     * felhasználóknak kell tudni regisztrálni és belépni
>     * felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
>     * felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
>     * a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni
>   * Szerver oldali funkciókövetelmények
>     * CAFF feldolgozási képesség
>     * teljesítménymegfontolásokból C/C++ nyelven kell implementálni
>     * feladat: a CAFF fájlból egy előnézet generálása a webshopban megjelenítéshez
>   * Kliens oldali követelmények
>     * vagy egy webes vagy iOS vagy Android implementáció

### Use cases
#### Actors
The Quetzalcoatl system has actors of two type:
  * `User`
  * `Admin`
The `admin` is considered to be a `user` too, but it has special rights.

#### The `user` actors  has access to the following use cases
1. The `user`s shall be able to upload images
2. The `user`s shall be able to view images and corresponding comments (see later) uploaded by other users including themselves
3. The `user`s shall be able to search between the uploaded images(regargdless of the uploaders identity)
4. The `user` shall be able to attach a comment (some unformatted text) to any uploaded image
#### Use cases only avaialble for `admin`s
5. The `admin` shall be able to delete any image. The deleted images and the corresponding comments wont be stored anymore in the systems database, and wont be displayed to any `users`.
6. The `admin` shall be able to delete any comments. The deleted comments wont be stored anymore in the systems database, and wont be displayed to any users.
7. The `admin` shall be able to edit comments. The edited comment shall be displayed in their edited form later.
8. The `admin` shall be able to delete `users`. The images uploaded by the `users` shall be displayed after the deletition of the`user`too, but the deleted`user`cannot sign in (see later) anymore
#### Security related use-cases
To provide basic security the following use-cases are included into the system:

 9. `Non-admin` `users` shall be able to `sign up`. Each`user`can `sign up` only once. During `sign up` the`user`provides a `username` and a `password`.
10. All `users` shall be able to sign in. To sign in, the user shall provide their `username` and `password`. In case of `Non-admin` `users`, these credentials are identical to the ones provided by their `sign up`. In case of `admin`s these values shall be defined an other, yet unspecified way. A `user` cannot access any use cases apart of sign-in and sign-up before signing in.

![use-case diagram](https://github.com/aliras1/quetzalcoatl/blob/main/docs/diagrams/UseCase.svg)

_Fig. 1: Use-case diagram_

## Safety requirements/Threat analysis:
 * Confidentality: Biztosítani kell, hogy csak a felhasználó férhessen hozzá a saját adataihoz. Valamint ezeket az adatokat titkosítva kell tárolni. 
 * Integrity: A felhasználók csak a saját maguk által feltöltött fileokat és kommenteket tudják módosítani, illetve törölni. A többi felhasználóéhoz nincs jogosultságuk. 
 * Avaibility: A kliens alkalmazásnak egy adott verziószám felett támogatnia kell az operációs rendszert, amin fut.
 * Authentication: Az alkalmazás használatakor a felhasználónak jelszóval kell igazolnia magát. 
 * Authorization: Jogosultság vizsgálat. Erre akkor van szükség, ha egy filet vagy kommentet szeretne módosítani egy felhasználó. Ekkor ellenőrizni kell, hogy van e hozzá jogosultsága. Az adminisztrátor módosíthatja bármely felhasználó kommentjét, illetve fileját. 
 * Auditing: A különböző felhasználókhoz köthető eseményeket naplózzuk, például bejelentkezéseket, file fel- és letöltéseket.

 ![dataflow diagram of the system](https://github.com/aliras1/quetzalcoatl/blob/main/docs/diagrams/Sec_Dataflow.png )

_Fig. 2: Dataflow diagram_

A dataflow diagrammon (1.ábra) az asseteket és a köztük lévő kapcsolatokat láthatjuk, valamint azokat a pontokat, ahol a rendszer elleni külső támadásra számíthatunk. (A komponens diagrammon az adatbázisok és az őket kezelő komponensek egynek vannak feltüntetve, míg a dataflow diagrammon annak érdekében, hogy jobban látszódjanak a kritikus helyek kettőként vannak.)

### Abuse cases: (Stride) 
#### Megszemélyesítés (Spoofing): 
  * Megpróbálnak más nevében bejelentkezni.
  * Egy felhasználó megpróbál adminisztrátorként bejelentkezni. 
  * Megszemélyesítik a felhasználói adatbázist vagy egy másik komponenst es más jelzést adnak vissza a rendszer felé, mint ami az adatbázisból jönne.
#### Hamisítás (Tampering):
 * Megpróbálják megváltoztatni valaki más személyes adatát vagy más által feltöltött filokat és kommenteket. 
#### Tevékenység letagadása (Repuidation):
 * Egy adminisztrátor olyan adatokat töröl, amit nem kéne.
 * Felhasználó nem megfelelően használja a rendszert, esetleg sértő kommentet hagy, majd ezt megpróbálja letagadni.
#### Szolgáltatás megtagadás (Denial of Service):
 * Megszemélyesítik az authentikációért felelős komponenst és megtagadják valaki számára a hozzáférést a rendszerbe.
#### Információ szivárgás (Information disclosure): 
 * Mások személyes adatait az adatbázishoz hozzáférve kiszivárogtatják. 
 * Két komponens közti adatáramláskor kívülről belehallgatnak, így adatokat kinyerve a rendszerből.
 * Nem megengedett kérést intéznek az adatbázishoz.
#### Jogosultsági szint emelése (Elevation of privilage):
 * Az adatbázishoz hozzáférve megemeli valaki a saját jogosultsági szintjét adminisztrátorira.
 * Valamilyen kódot futását éri el a felhasználói felületen, vagy a rendszeren belül.
### Biztonsági mechanizmusok:
 * Authentikáció: Az alkalmazáshoz való hozzáférést egy jelszó alapú authentikációval biztosítjuk, melyhez a felhasználói adatokat titkosítva egy adatbázisban tároljuk. 
 * Jogosultságok vizsgálata (Authorization): Felhasználói műveletek során egy komponens ellenőrzi, hogy az adott felhasználónak van e jogosultsága a művelet elvégzéséhez. A jogosultság szintjét a felhasználói adatokkal együtt tároljuk.
 * Titkosított kommunkáció: a jelszavak valamely biztonságos protocollon keresztül (pl. TLS) jutnak el a felhasználótól a szerverig
 * Jelszavak titkosított (hashelt) tárolása
 * Amennyiben webes technológiát használó klienst megvalósítása mellet düntünk, felkészülünk a következők kivédésére:
   * Url alapú XSS támadások
   * Tartalom alapú XSS támadások
 * SQL injection elleni védekezési mechanizmusok használata
 * Naplózás: Egy komponens naplózza különböző felhasználói tevékenységeket, annak érdekében, hogy a rendszer felé irányuló támadásokat vagy azokat a felhasználókat, akik nem megengedetten próbálják használni az alkalmazást ki lehessen szűrni.

# Design
The quetzalcoatl system consists of two main parts. It has a mobile client and a backend. The client communicates with the backend via REST calls.

## Components

The backend has multiple software components to handle the use-cases defined previously.
* The `Authentication` component is responsible for authenticating users and handling their session data. It is a security critical component since if it was malfunctioning, malicious users could impersonate others. Thus it has maximum priority to ensure the integrity of this component. In order to let users to register and login, it is in direct connection with the `UserData` component via `ManageUserData` interface. `Authentication` has two REST interfaces:
  * `SignUp` interface allows users to register. If their identity, i.e. name is unique then their credentials will be stored with `ManageUserData`, and it will create a new session for the user. The session is addressed by a token, which is sent to the user in the HTTP response.
  * `SignIn` interface allows users to login. If their credentials are correct according to `ManageUserData`, a new session is created the same way as described above.
* `UserData` serves as a storage component for user related data. It is a security critical component because we do not want to allow the possibility of leaking user passwords in case of an incident. It provides a `ManageUserData` interface which is used by `Authentication`.
* `WebApp` serves all operations that need authentication. It is security critical component because it has the responsibility to escape any incoming data from a `Comment` request. On any incoming request, it checks if the request's `session_token` is valid through a `UserSession` interface which is provided by `Authentication`. Some operations (Edit and Delete) also need to be authorized because only admins are capable of such operations. `WebApp` authorizes these requests via `IAuthorize` which is provided by the `AccessControl` component. After a request has been authenticated and/or authorized `WebApp` can fetch, create and modify the application's content data via a `ManageCaffData` interface which is provided by `CaffData`. If a new animation is to be uploaded, `WebApp` tries to parse it first with `CaffParser`.
* `AccessControl` is a security critical component which is responsible for authorizing user requests. Its integrity has the highest importance class in the system because if it was not working correctly, anyone would be able to perform admin operations.
* `CaffData` is another type of storage component. It is used to store CAFF animations and animation related data like preview pictures and comments.
* `CaffParser` is a native component which parses and verifies CAFF files. It has maximum importance to ensure that this component can have no side effects besides parsing potentially malicious CAFF files.

![UMLSec component diagram of quetzalcoatl](https://raw.githubusercontent.com/aliras1/quetzalcoatl/main/docs/diagrams/Component_Diagram.SVG)

_Fig. 1: UMLSec component diagram_

## Sequences

The above section gave a brief overview on what each of the components do. This section elaborates in detail how the components work together to implement each of the use-cases .

### Sign up

As mentioned before, the clients `SignUp` request is handled by `Authenticator`. It verifies with the help of `UserData` that the provided name was unique by trying to store them. If `UserData` reports no errors, a new session is created, and the client receives the session token. Otherwise the backend returns with an error.

![SignUp sequence](https://raw.githubusercontent.com/aliras1/quetzalcoatl/main/docs/diagrams/Model!Collaboration1!Interaction1!SignUpSeq_1.svg)


_Fig. 4: SignUp sequence_

### Sign in

`SignIn` works in a completely similar way as `SignUp`. The only difference is that `Authenticator` does not try to store the provided credentials again, it just verifies them via `UserData`.

![SignIn sequence](https://raw.githubusercontent.com/aliras1/quetzalcoatl/main/docs/diagrams/Model!Collaboration2!Interaction1!SignInSeq_2.svg)

_Fig. 5: SignIn sequence_

### Search

A `Search` request is handled by `WebApp`. First, it authenticates the request by taking the `session_token` from it and verifying it with the help of `Authenticator`. If the token was valid, `WebApp` fetches the results of the search defined in the request from `CaffData`. Otherwise an error is returned.

![Search sequence](https://raw.githubusercontent.com/aliras1/quetzalcoatl/main/docs/diagrams/Model!Collaboration7!Interaction1!SearchSeq_7.svg)


_Fig. 6: Search sequence_

### Comment

A `Comment` request goes through the same procedure as a `Search` request. The difference is that instead of fetching search results, `WebApp` uses `CaffData` to create a new comment on the given animation. If the animation was not found, an error is returned.

![Comment sequence](https://raw.githubusercontent.com/aliras1/quetzalcoatl/main/docs/diagrams/Model!Collaboration6!Interaction1!CommentSeq_6.svg)

_Fig. 7: Comment sequence_

### Download

A `Download` request is handled the same way as a `Comment` request. If an animation was not found, an error is returned, otherwise the animation itself.

![Download sequence](https://raw.githubusercontent.com/aliras1/quetzalcoatl/main/docs/diagrams/Model!Collaboration8!Interaction1!DownloadSeq_8.svg)

_Fig. 8: Download sequence_

### Upload

`Upload` also needs authentication. If it was successful, the to be uploaded data is parsed and verified by `CaffParser`. If the file was invalid an error is returned right away. If it was a valid CAFF file then `CaffParser` returns the preview images, and `WebApp` stores them along with the animation file in `CaffData`.

![Upload sequence](https://raw.githubusercontent.com/aliras1/quetzalcoatl/main/docs/diagrams/Model!Collaboration5!Interaction1!UploadSeq_5.svg)

_Fig. 9: Upload sequence_

### Edit

After a successful authentication, an `Edit` request is authorized with the help of `AccessControl`. If the current user was unauthorized then an error is sent back to the user. Otherwise the specified comment - if available - is modified.

![Edit sequence](https://raw.githubusercontent.com/aliras1/quetzalcoatl/main/docs/diagrams/Model!Collaboration3!Interaction1!EditSeq_3.svg)

_Fig. 10: Edit sequence_

### Delete

A `Delete` request is handled the same way as an `Edit` request. The difference is that it only has to validate if the referenced comment exists. Otherwise it returns an error.

![Delete sequence](https://raw.githubusercontent.com/aliras1/quetzalcoatl/main/docs/diagrams/Model!Collaboration4!Interaction1!DeleteSeq_4.svg)

_Fig. 11: Delete sequence_

# Tesztelési terv

## Funkcionális tesztelés:
#### 1. Teszteset:
 Regisztráció alapeset
  * **Kiinduló állapot:** Megjelenik a regisztrációs képernyő
  * **Teszt lépései:** Felhasználó megadja a felhasználónevet és a jelszót, kétszer ugyanazt, és nem létezik még ilyen nevű felhasználó.

  * **Várható eredmény:** A regisztráció sikeresen lefut és létrejön a felhasználó.

#### 2. Teszteset:
 Regisztráció különböző jelszavakkal  
  * **Kiinduló állapot:** Megjelenik a regisztrációs képernyő.
  * **Teszt lépései:** Felhasználó megadja a felhasználónevet és a jelszót. A jelszavak nem egyeznek.
  * **Várható eredmény:** A rendszer hibaüzenetet ad vissza.
#### 3. Teszteset:
 Regisztráció már létező felhasználónévvel
  * **Kiinduló állapot:** Megjelenik a regisztrációs képernyő.
  * **Teszt lépései:** Felhasználó megadja a felhasználónevet és a jelszót, kétszer ugyanazt, de a rendszerben már létezik ilyen felhasználónévvel felhasználó.
  * **Várható eredmény:** A rendszer hibaüzenetet ad vissza.
#### 4. Teszteset:
Regisztráció üresen hagyott mezővel
  * **Kiinduló állapot:** Megjelenik a regisztrációs képernyő.
  * **Teszt lépései:** Felhasználó üresen hagy egy mezőt és úgy próbálja befejezni a regisztrációt.
  * **Várható eredmény:** A rendszer hibaüzenetet ad vissza.
#### 5. Teszteset:
Bejelentkezés alapeset
  * **Kiinduló állapot:** Megjelenik a bejelentkező képernyő.
  * **Teszt lépései:** Felhasználó megadja a felhasználónevet és a jelszót is helyesen.
  * **Várható eredmény:** A rendszer bejelentkezteti a felhasználót.
#### 6. Teszteset:
Bejelentkezés nem létező felhasználónévvel
  * **Kiinduló állapot:** Megjelenik a bejelentkező képernyő.
  * **Teszt lépései:** Felhasználó megadja a felhasználónevet és a jelszót is. A felhasználónevet hibásan.
  * **Várható eredmény:** A rendszer hibaüzenetet ad vissza.
#### 7. Teszteset:
Bejelentkezés nem megfelelő jelszóval
  * **Kiinduló állapot:** Megjelenik a bejelentkező képernyő.
  * **Teszt lépései:** Felhasználó megadja a felhasználónevet és a jelszót is. A jelszót hibásan.
  * **Várható eredmény:** A rendszer hibaüzenetet ad vissza.
#### 8. Teszteset:
 Bejelentkezés üres mezőt hagyva
  * **Kiinduló állapot:** Megjelenik a bejelentkező képernyő.
  * **Teszt lépései:** Felhasználó a bejelentkezés során üresen hagy valahány mezőt.
  * **Várható eredmény:** A rendszer hibaüzenetet ad vissza.
#### 9. Teszteset:
CAFF fájl feltöltése alapeset
  * **Kiinduló állapot:** Megjelenik a fájl feltöltő képernyő.
  * **Teszt lépései:** A felhasználó egy megfelelő formátumú fájlt tölt fel, nem üresen hagyott név mezővel.
  * **Várható eredmény:** A rendszer elmenti a feltöltött animációt.
#### 10. Teszteset:
 CAFF fájl feltöltése nem megfelelő formátummal
  * **Kiinduló állapot:** Megjelenik a fájl feltöltő képernyő.
  * **Teszt lépései:** A felhasználó egy nem megfelelő formátumú fájlt tölt fel.

  * **Várható eredmény:** A rendszer hibaüzenetet ad vissza.

#### 11. Teszteset:
 CAFF fájl feltöltésekor üresen hagyja a név mezőt

  * **Kiinduló állapot:** Megjelenik a fájl feltöltő képernyő.

  * **Teszt lépései:** A felhasználó a kép feltöltésekor üresen hagyja a név mezőt.

  * **Várható eredmény:** A rendszer hibaüzenetet ad vissza.

#### 12. Teszteset:
 CAFF fájl letöltés alapeset

  * **Kiinduló állapot:** Megjelenik az animációk listája.

  * **Teszt lépései:** A felhasználó kiválasztja a letölteni kívánt animációt.

  * **Várható eredmény:** Az eszköz letölti a rendszerből a kiválasztott animációt.

#### 13. Teszteset:
 CAFF fájl keresés

  * **Kiinduló állapot:** Megjelenik a kereső képernyő.

  * **Teszt lépései:** A felhasználó beírja a keresni kívánt szót/szórészletet.

  * **Várható eredmény:** A rendszer megjeleníti az összes olyan animációt, amelynek a nevében szerepel a beírt szórészlet.

#### 14. Teszteset:
 CAFF fájlhoz megjegyzés írása alapeset

  * **Kiinduló állapot:** Megjelenik a CAFF fájlhoz tartozó képernyő, ahol megjegyzést lehet hozzáfűzni.

  * **Teszt lépései:** A felhasználó beírja a megjegyzést, a szövegdobozt nem hagyja üresen.

  * **Várható eredmény:** A rendszer elmenti a hozzáfűzött megjegyzést.

#### 15. Teszteset:
 CAFF fájlhoz megjegyzés írása üresen hagyott szövegdobozzal

  * **Kiinduló állapot:** Megjelenik a CAFF fájlhoz tartozó képernyő, ahol megjegyzést lehet hozzáfűzni.

  * **Teszt lépései:** A felhasználó beírja a megjegyzést, a szövegdobozt üresen hagyja.

  * **Várható eredmény:** A rendszer hibaüzenetet dob.

#### 16. Teszteset:
 Az adminisztrátor felhasználó, CAFF fájl nevet módosít

  * **Kiinduló állapot:** Megjelenik az adminisztrátori képernyő a kiválasztott CAFF fájlhoz.

  * **Teszt lépései:** Az adminisztrátor módosítja a CAFF fájl nevét.

  * **Várható eredmény:** A rendszer elmenti a névmódosítást.

#### 17. Teszteset:
 Az adminisztrátor felhasználó, CAFF fájlhoz tartozó megjegyzést módosít

  * **Kiinduló állapot:** Megjelenik az adminisztrátori képernyő a kiválasztott CAFF fájlhoz.

  * **Teszt lépései:** Az adminisztrátor módosítja a CAFF fájlhoz tartozó megjegyzést.

  * **Várható eredmény:** A rendszer elmenti a megjegyzés módosítását.

#### 18. Teszteset:
 Az adminisztrátor felhasználó, CAFF fájlhoz tartozó megjegyzést töröl

  * **Kiinduló állapot:** Megjelenik az adminisztrátori képernyő a kiválasztott CAFF fájlhoz.

  * **Teszt lépései:** Az adminisztrátor módosítja a CAFF fájlhoz tartozó megjegyzést.

  * **Várható eredmény:** A rendszer elmenti a megjegyzés törlését.

#### 19. Teszteset:
 Az adminisztrátor felhasználó, CAFF fájlt töröl adatokkal együtt

  * **Kiinduló állapot:** Megjelenik az adminisztrátori képernyő a kiválasztott CAFF fájlhoz.

  * **Teszt lépései:** Az adminisztrátor kitörli a CAFF fájlt a nevével és megjegyzésekkel együtt.

  * **Várható eredmény:** A rendszer elmenti a törlést.

#### 20. Teszteset:
 A felületen megfelelően megjelenik a kiválasztott animáció az adatokkal együtt

  * **Kiinduló állapot:** Megjelenik az animációk listája.

  * **Teszt lépései:** A felhasználó kiválasztja a megtekinteni kívánt animációt.

  * **Várható eredmény:** A rendszer megfelelően megjeleníti a kiválasztott animációt nevével és hozzászólásokkal együtt.

## Biztonsági tesztelés:
### Coding standard:

A kiválasztott Coding standard a kiegészítő források között található SEI CERT Coding Standard, illetve a [CWE](https://cwe.mitre.org/) szabvány.

### Coding standard betartásához statikus elemző:

A statikus elemzőnek a Visual Studio megfelelő pluginját, illetve a [SonarQube](https://docs.sonarqube.org/latest/analysis/languages/cfamily/) statikus kód ellenőrzőt fogjuk használni, ami [támogatja](https://www.sonarsource.com/c/?fbclid=IwAR0NdCKX2yj6--L8p7a0sQGZWvjit57m48Vl75NDRQVVCtmSpdlV2oBDzzM) mindkét szabványt. 

### Natív CAFF parser dinamikus tesztelése:

A CAFF parser dinamikus teszteléséhez a funkcionális tesztek 20. tesztesetét hajtjuk végre, így leellenőrizve, hogy a megfelelő animáció megjelenik-e a felületen. 
