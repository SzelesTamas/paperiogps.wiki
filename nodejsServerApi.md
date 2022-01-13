# nodejsServerApi
> ket fontos file van a main.js es a /node_modules/boundary_fill.js

## main.js
* websocketszervert hoz letre a 8080-as porton
* kapcsolodik az adatbazishoz, ennek adatai allithatok a const con = mysql.createConnection blokkban
* folyamatosan szamontartja a klienseket es berakja oket az arenaba
* minden uzenet JSON formatumban kell erkezzen es kimenjen es kell legyen **type** eleme
* wss.on("connection", kezdetu sor blokkjaban lehet hozzaadni a sok if utan uj tipust, ha kell

***

## boundary_fill.js
> ez egy modul, ami a jatekhoz szukseges classokat tarolja

### **MapPoint**
> egy adott koordinatat tarol el
#### Mezok
* latitude(int) - szelessegi koordinata
* longitude(int) - hosszusagi koordinata
#### Fuggvenyek
* constructor(latitude, longitude)
  * csak belerekja a megfelelo valtozokba

### Point
> az arena matrixan beluli koordinatak
#### Mezok
* x(int) - latitudeal egy tengelyen levo koordinata
* y(int) - longitudeal egy tengelyen levo koordinata
#### Fuggvenyek
* constructor(x, y)
  * csak belerakja a megfelelo valtozokba

### Field
> az arena egy mezoje, tudjuk rola, hogy eppen kie es csak huzott csikkal foglalta-e el
#### Mezok
* owner(string) - az adott tulajdonos id-ja, az uresnel "none" ertek
* isTail(bool) - megmondja, hogy csak huzott csik-e ez a mezo
#### Fuggvenyek
* constructor(owner, isTail)
  * csak belerakja a megfelelo valtozokba

### Player
> egy adott jatekos
#### Mezok
* name(string) - neve
* id(string) - az adatbazisban a usernamehez tartozo id
* ws(WebSocketConnection) - a websocket kapcsolat az ehhez a userhez tartozo klienshez
* gridPosition(Point) - aktualis helye az arena matrixaban x es y bol
* arena(Arena) - az arena, amelyikben van
* activTail(Array<Point>) - Point objektumok tömbje, ebben van eltarolva a jatekos altal huzott csik
* color(string?) - milyen szinnel huzza a csikot
#### Fuggvenyek
* constructor(name, id, ws, arena, color, x=-1, y=-1)
  * name(string) - neve
  * id(string) - az adatbazisban a usernamehez tartozo id
  * ws(WebSocketConnection) - a websocket kapcsolat az ehhez a userhez tartozo klienshez
  * gridPosition(Point) - aktualis helye az arena matrixaban x es y bol
  * arena(Arena) - az arena, amelyikben van
  * activTail(Array<Point>) - Point objektumok tömbje, ebben van eltarolva a jatekos altal huzott csik
  * color(string?) - milyen szinnel huzza a csikot
* isOutOfArenaGrid(gridCoords) - return Promise<bool>
  > megmondja, hogy egy adott pont kivul esik-e az arena matrixan
  * gridCoords(Point) - vizsgalando hely
* addToTail(gridCoords) - return void
  > hozzaadja a jatekos csikjahoz a helyet
  * gridCoords(Point) - hozzaadando hely
* updatePosition(newLocation) - return void
  > valos koordinatak alapjan frissiti a jatekos helyzetet az arena matrixaban
  * newLocation(MapPoint) - uj koordinatai a jatekosnak
* removeSelf()
  > torli a jatekos osszes helyet, amit birtokolt

### Arena
> egy adott terulethez tartozo arena
#### Mezok
* players(Map<Player>) - playerid kulcs es player value alapjan map, ebben el van tarolva az osszes aktiv jatekos
* name(string) - az arena neve
* fields(Field[][]) - adott teruletek adatai (mashol az arena matrixakent van irva)
* upperLeftCorner(MapPoint) - az arena bal felso sarkanak a koordinataja
* lowerRightCorner(MapPoint) - az arena jobb also sarkanak a koordinataja
* sizeOnMap(MapPoint) - az arena merete koordinatakban
* gridSize(Object) - x es y merete az arena matrixanak
* gridUnitSize(float) - egy egyseg mennyit er koordinataban
#### Fuggvenyek
* constructor(name, upperLeftCorner, lowerRightCorner, latitudeGridUnitCount)
  > bal felso es jobb also koordinatak alapjan kiszamolja mekkora matrixot tudunk csinalni es meg is csinalja
  * name(string) - arena neve
  * upperLeftCorner(MapPoint) - bal felso sarok koordinataja
  * lowerRightCorner(MapPoint) - jobb also sarok koordinataja
  * latitudeGridUnitCount(int) - szelessegi tengelyen a mezok szama
* convertToArenaGrid(pointOnMap) - return Promise<Point>
  > egy adott koordinatanak megmondja az arena matrixan beluli koordinatajat, vagy azt hogy kivul van(-1, -1)
  * pointOnMap(MapPoint) - atvaltando koordinata
* sendDataToPlayers() - return void
  > elkuldi az osszes mezo adatat az osszes aktiv jatekosnak
* addPlayer(name, id, ws, color, x=-1, y=-1) - return void
  > uj jatekost ad hozza a megadott adatokkal
  * name(string) - jatekos neve
  * id(string) - jatekos id-ja
  * ws(WebSocketConnection) - websocketconnection a jatekoshoz
  * color - jatekos szine
* removePlayer(id) - return void
  > eltavolitja az adott id-val rendelkezo jatekos, meghivja a jatekos removeSelf fuggvenyet
* updatePosition(playerID, newLocation) - return void
  > meghivja a megadott jatekos updatePosition fuggvenyet
  * playerID(string) - jatekos id-ja
  * newLocation(MapPoint) - uj koordinatak
* isOnGrid(gridCoords) - return Promise<bool>
  > megallapitja, hogy egy adott koordinata a matrixon belul van-e
  * gridCoords(Point) - ellenorizendo hely
* setAsTail(gridCoords, player) - return void
  > beallit egy adott helyet a jatekoshoz tartozo csikhoz, ha kell elvag aktiv csikot
  * gridCoords(Point) - hozzaadando hely
  * player(Player) - jatekos
* setAsOwner(gridCoords, player) - return void
  > beallit egy adott helyet a jatekoshoz tartozo terulethez, ha kell elvag aktiv csikot
  * gridCoords(Point) - hozzaadando hely
  * player(Player) - jatekos
* setAsEmpty(gridCoords) - return void
  > uresre allit egy helyet (owner:"none", isTail:false)
  * gridCoords(Point) - kiuritendo hely
* ownerOf(gridCoords) - return Promise<string/int>
  > adott hely tulajdonosat, vagy hogy kivul van a matrixon(-1)
