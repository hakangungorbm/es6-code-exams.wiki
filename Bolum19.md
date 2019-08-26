# Babel Nedir?

Babel, EcmaScript6+ ile yazdığımız kodları Örnek: Map(), async, class vb tüm tarayıcıların anlayabilmesi için ES5 e derleyen bir compiler (diğer adıyla: transpiler ) aracıdır.

Bilgi:

Not: Javascript in EcmaScript serisi ile son gelismelerini https://github.com/tc39/ecma262 adresinden takip edebiliriz.

## Babel i Projelerde Kullanma

Babel ı projelerimizde kullanmak için öncelikle paketlerini projemize dahil etmemiz gerekiyor. Bu paketler:

@babel/cli         (Cli kullanabilmemiz icin)

@babel/core         (Babel in core derleyici paketi)

@babel/polyfill     (ES7 deki async ve await in compile olması için paket )

@babel/preset-env   (presetler tanimlayabilmemiz icin ES3 - ES5 - Typescript gibi)


Bu 4 paketi development dependency olarak indiririz. Çünkü bu paketlere sadece development aşamasında ihtiyacımız olacak. 

**Not:** Birden çok paket ismini yan yana yazarak tek satırda yükleyebiliriz. Aşağıda bunun örneğini görebiliriz.

Bu işlem için şu komutu kullanabiliriz:

`npm install @babel/cli @babel/core @babel/preset-env --save-dev`

--------------------------------------------------------------

**Not: ****@babel/cli paketini** yukledigimiz icin artik komut satirimizda **"babel"** komutunu kullanabiliriz.

**Hatirlatma:** Ember-cli i yukledigimiz zaman komut satirinda "ember serve" gibi bir komut calistirabiliyorduk. Babel inde cli i oldugu icin artik "babel ...." seklinde bir komutu kullanabiliriz.

**Not:** Babel paketlerini projemize yukledigimiz halde komut satirina **"babel"** yazdigimizda hata alabiliriz. Sebebi babel in projemize local olarak eklenmis olmasidir. Ancak babel komutunu calistirdigimizda window bu komutu global de arar. Globalde babel yoktur. O yuzden kendi local babel paketimizi kullanmamiz gerekir.

## Local Paket Olarak Babel'i Kullanmak

Projemizin node_modules dizini altinda bulunan babel dizini altindaki komutlar calistirilir. Bunun icin proje ana dizininde iken komut satirina:

**\.node_modules\.bin\babel ES6+_kodlarinin_dosya_adi -d ES5_kodlarinin_dosya_adi**

yazarak calistirabiliriz.

Ornek:
1) ES6+ ile yazilmis JS kodlarimizin bulundugu dosya adi **"src"** olsun
2) ES5 e compile olan js kodlarinin bulunacagi dosya adi da **"lib"** olsun

O halde calistiracagimiz komut:

`\.node_modules\.bin\babel src -d lib`

seklinde olur. Bu sayede "src" dizinindeki butun ES6+ .js dosyalari ayni isimle "lib" dizinine eklenir.

Not: Babel'in kendi sitesinde bulunan **"Setup" **basligi altinda babeli hangi ortamda kullaniyorsak secer ve o ortamda babel i nasil kullanmamiz gerektigini gorebiliriz. Ornek ben babel i CLI uzerinden kullaniyorum. O yuzden setup sayfasindan CLI i sectim. Orada **"usage"** kisminda babel i nasil kullanmam gerektigini anlatiyor.


Not: Babel'in sitesinde bulunan **"Try it out"** kisminda **"presets"** baslikli bir bolum bulunur. Bu bolumde ES6+ ile yazdigimiz kodlarin ecmascript in hangi versiyonuna compile edecegini seceriz. Yani babel ES6+ ile yazilmis bir kodu hangi tipe cevirecegini soyleriz.

Bizde projelerimizde ayni bu sekilde ES6+ ile yazdigimiz kodlarimizi babel kullanarak compile etmek istersek bunu belirtiriz. preset-env ayarlari gibi tum babel ayarlarımızı, **.babelrc** konfigurasyon dosyasi olusturarak icerisine yazdığımız obje tanımlamalariyla yapıyoruz.

Simdi .babelrc isimli bir dosya olusturup icerisine:

`{`
  `"presets": ["@babel/preset-env"]`
`}`

komutunu yapistiriyorum. Biz presets icin **@babel/preset-env** paketini kullanmasini soyledik. Bu paketi indirmistik daha once.

**Son adim olarak:**

Biz projemizin **package.json** dosyasinda bulunan scripts alanina build keyi ile babel komutunu ekleriz. Bu sayede her seferinde uzun uzun babel komutunu calistirmayiz. Onun yerine npm run build dememiz yeterli olur.

**Ornek script:**

`{`
  `"name": "my-app",`

  `"version": "1.0.0",`

  `"scripts": {`

    `"start": "nodemon --exec babel-node src/server.js",`

    `"build": "babel src -d dist",`

    `"serve": "node dist/server.js"`

  `},`


  `"devDependencies": {`

    `"@babel/cli": "^7.0.0-rc.1",`

    `"@babel/core": "^7.0.0-rc.1",`

    `"@babel/preset-env": "^7.0.0-rc.1",`

  `}`

`}`

Son olarak ES6+ ile kodlarimizi yazdik. Artik babel kullanarak derleyecegiz. Komut satirina:

`npm run build`

yazarak compile edebiliriz. Bu build in karsiligini package.json dosyasina script bolumune ekledik. Unutmayalim.

# WebPack

Webpack modern javascript uygulamalari icin statik modul bundler dır (baglayici). Modulleri birbirine baglar. Webpack js dunyasinda oldukca onemlidir. Webpack oldukca kapsamli bir moduldur. Cok fazla ozelligi vardir. Projelerimizde bircok .js dosyasi olabilir. Bu .js dosyalari birbirlerini surekli kullanabilir. .js dosyalarinin birbirini kullanmasi modul kavramini ortaya cikartiyor.  Cok fazla .js dosyasini ayni anda yuklememiz performans kayiplarina sebep oluyor ve projemiz karmasik bir hale geliyor.

Webpack bu sorunlari cozmek icin ortaya cikmis bir tool dur. Daha once alt alta yazdigimiz js dosyalarini (ilkel yontem) birbirlerine import ederek (modern yontem) kullanabiliriz. Sayfamiz yuklendiginde butun js dosyalari yuklenmez. Sadece ihtiyac aninda yuklenir. Bu islem webpack modulu sayesinde olur. Tum dosyalar duzenli tek bir dosya haline gelir. 

Bazen hangi js dosyasi icerisinden hangi .js dosyasi cagiriliyordu gibi konulari takip etmek zorlasabiliyor. Webpack kendisi bu isi organize ediyor. Bizim yerimize gerek olan js dosyasini gerek olan yerde cagiriyor. Her sayfa yuklendiginde o sayfa icin yuklenecek olan .js dosyasi icin bagimlilik graph i ortaya cikartiyor. O sayfada ihtiyac olan .js dosyasi ve bu dosya icine import edilmis .js dosyalarini graph tan buluyor ve bu sayede sadece kullanilan .js dosyalarini yukluyor.



Webpack i kullanarak projenin sonunda scriptlerimizi, style dosyalarimizi, assets lerimizi ve image lerimizi  bundle edebilir.

Webpack i ve babel i birlikte kullanabiliriz. Babel loader modulu bunu sağlar.

`npm install babel-loader`

komutu ile babel-loader modülünü yükleriz. Bu modül sayesinde web pack kendi içinde babel i kullanır.

## Web Pack Kullanımı

**1. İlk önce package.json dosyası oluştururuz.**
 
`npm init`

**2. Babel in asagidaki paketlerini yukleriz.**

`npm instal@babel/core @babelpolyfill @babel/present-env babel-loader --save-dev`

Webpack **babel-loader** sayesinde babel ile iletisime gececek ve babel i kullanarak bundle ettigi kodlari ES5 e gore compile edecek.

Dikkat: Babel CLI i yuklemedik.

**3. Webpack in cli ini ve kendisini indiririz.**

`npm install webpack-cli webpack --save-dev`

**4. Webpack in configuration dosyasini olustururuz. (webpack.config.js)**

Webpack config dosyalarinin yazimi biraz uzun oldugu icin otomatik biryerden alabiliriz. Sonra kendimize gore uyarlayabiliriz. Ornek bir config dosyasi:

` const path = require('path');`

` const webpack = require('webpack');`

  `module.exports = {`

    `entry: ['@babel/polyfill' , './src/index.js'],`

    `output: {`

      `filename: 'bundle.js',`

      `path: path.resolve(__dirname, 'bundles')`

    `},`

   `mode: "development",`

    `module: {`

      `rules: [`

        `{`
           `test: /\.js$/,`

           `exclude: /(node_modules)/,`

           `use: [`

              `'loader : babel-loader',`

                 `'options: {`

                    `presets: ['@babel/preset-env'],`

                 `},`

          `]`

        `},`
       `{`

        `test: /\.(png|svg|jpg|gif)$/,`

         `use: [`

          `'file-loader'`

        `]`
      `}`
      `]`
    `}`

  `};`

Yukaridaki config dosyasinin icinde bizim icin onemli olan kisimlari tek tek inceleyelim.

`entry: ['@babel/polyfill' , './src/index.js']`

satirinda webpack in **entry** kismina array veriyoruz. Ilk olarak ./src/index.js kisminda **src** altindaki **index.js** dosyasina bakmasini soyleriz. async - await yapisini dikkate almasi gerektiginide yine @babel/polyfill kismi ile belirtiriz.

`output: {`

      `filename: 'bundle.js',`

      `path: path.resolve(__dirname, 'bundles')`

`},`

kodlari ile **bundles **dosyasi icine birlestir ve birlestirilmis dosyanin adi **bundle.js** olsun diyoruz.

**Not:** path icindeki **__dirname** komutu bizim uzerinde calistigimiz projenin yolunu verir. Biz path satiri ile bizim projemizin bulundugu yerin icine **"bundles"** adinda dosya olustur deriz.

`mode: "development"`

satiri ile su anki modumuzun development oldugunu belirtiriz.

**Modules** kismina geldigimizde **babel-loader** karsimiza cikiyor.

`'loader : babel-loader'`

satiri ile **webpack** e sen loader olarak **babel-loader** i kullan diyoruz.

`presets: ['@babel/preset-env']`

satiri ile **webpack **e sen babel compile ini **babel/preset-env** a gore yap diyoruz.

Daha da altta olan .png/.gif ve loader kisimlari da fotograflar icin config ayarlari olmus oluyor. Boyle boyle kurallar ekleyerek css, js, image, assets dosyalari uzerinde yapacagimiz task leri webpack ile otomatiklestirebiliriz.

**Sonrasinda;**

Bu haliyle projemizin ana dizininde console acip **webpack **komutunu girersek babel da oldugu gibi hata aliriz. Sebebi bizim webpack i local olarak kurmus olmamizdir.

Babel da yaptigimiz islemin bir benzerini burada yapar ve local olarak calismasi icin package.json dosyamiza

  `"scripts": {`

    `"build": "webpack --watch",`

  `},`

seklinde build task i ekleriz. Simdi webpack i kullanabiliriz. `--watch` komutu sayesinde dosyalari izleyecek. Js dosyalarinda bir degisiklik oldugunda webpack otomatik olarak tekrar derleyecek.

`npm run webpack`

komutunu calistirdigimizda webpack calisacak ve sirasiyla

1. index.js e bakacak
2. tum .js dosyalarini bundle layacak ve bundles dosyasi altinda bundle.js adiyla yeni bir script olusturacak

Biz projemizi uzak sunucuya yuklerken sadece olusan bundle.js dosyasini yukleriz.

# JS Modul Yapisi ve ES6 Modulleri

Modul aslinda bir .js dosyasi olarak dusunulebilir ve biz bu .js dosyasi icinden belli fonksiyonlarimizi belli objelerimizi baska bir js dosyasinda kullanmak icin export edebiliriz.

## CommonJS Modulleri

Ornegin bizim hakan.js diye bir .js dosyamiz var ve bunun icerisinde tanimladigimiz bir fonksiyonu baska bir .js dosyasinda kullanilabilir kilmak istiyorum.

Bunun icin hakan.js icerisinde `module.exports`  komutunu kullaniriz.


**A) Normalde siradan bir fonksiyonu bir .js dosyasi icinde asagidaki sekilde tanimlariz.**


`// greetings.js`

`sayHelloInEnglish = function() {`
`return "Hello";`
`};`

`sayHelloInSpanish = function() {`
`return "Hola";`
`};`


**B) Bu tanimladigimiz foksiyonu export etmek istiyorsak asagidaki sekilde degistiririz.**


`// greetings.js`

`var exports = module.exports = {};    // degisken tanimladik`

`exports.sayHelloInEnglish = function() {`
`return "HELLO";`
`};`

`exports.sayHelloInSpanish = function() {`
`return "Hola";`
`};`


**C) veya daha yaygin bir yontem olan asagidaki sekliyle kullanabiliriz.**


`module.exports = {`
`sayHelloInEnglish: function() {`
`return "HELLO";`
`},`

`sayHelloInSpanish: function() {`
`return "Hola";`
`}`
`};`

## Export ettigimiz fonksiyon veya objeyi baska bir .js dosyasi icine import etme

Bu islem icin Nodejs in **import** anahtar kelimesini kullaniriz.

Ornegin greetings.js icerisinden export ettigimiz bir veriyi main.js dosyasi icinde import etmek icin


**A) Temel yontem:**


// main.js
`var greetings = require("./greetings.js");`


**B) Alternatif yontem:**


`// main.js`
`var greetings = {`
`sayHelloInEnglish: function() {`
`return "HELLO";`
`},`

`sayHelloInSpanish: function() {`
`return "Hola";`
`}`
`};`

seklinde 2 farkli yontem ile import ederiz. Artik import ettigimiz veri kullanacagimiz .js dosyasinin public bir fonksiyonuymus gibi kullanilabilir.

`// main.js`

`var greetings = require("./greetings.js");`

`// "Hello"`

`greetings.sayHelloInEnglish();`

`// "Hola"`

`greetings.sayHelloInSpanish();`
