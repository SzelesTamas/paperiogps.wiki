# nodejsServerApi
> ket fontos file van a main.js es a /node_modules/boundary_fill.js
## main.js
* websocketszervert hoz letre a 8080-as porton
* kapcsolodik az adatbazishoz, ennek adatai allithatok a const con = mysql.createConnection blokkban
* folyamatosan szamontartja a klienseket es berakja oket az arenaba
* minden uzenet JSON formatumban kell erkezzen es kimenjen es kell legyen **type** eleme
* wss.on("connection", kezdetu sor blokkjaban lehet hozzaadni a sok if utan uj tipust, ha kell
## boundary_fill.js
> ez egy modul, ami a jatekhoz szukseges classokat tarolja
### **MapPoint**
> egy adott koordinatat tarol el
#### Mezok
* latitude - szelessegi koordinata