# Babel nedir ve kullanımı

Babel, EcmaScript6+ ile yazdığımız kodları Örnek: Map(), async, class vb tüm tarayıcıların anlayabilmesi için ES5 e derleyen bir compiler (diğer adıyla: transpiler ) aracıdır.

Babel i Projelerde Kullanma

Babel ı projelerimizde kullanmak için öncelikle paketlerini projemize dahil etmemiz gerekiyor. Bu paketler:

@babel/cli         (Cli kullanabilmemiz icin)

@babel/core         (Babel in core derleyici paketi)

@babel/polyfill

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

Son adim olarak:

Biz projemizin **package.json** dosyasinda bulunan scripts alanina build keyi ile babel komutunu ekleriz. Bu sayede her seferinde uzun uzun babel komutunu calistirmayiz. Onun yerine npm run build dememiz yeterli olur.

Ornek script:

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