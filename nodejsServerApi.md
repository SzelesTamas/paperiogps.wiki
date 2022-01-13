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