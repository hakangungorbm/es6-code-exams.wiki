ES6 öncesi JavaScript’te değişken tanımlamak için ‘var’ keywordü kullanılıyordu. ES6 ile birlikte ‘let ve const’ keywordleri eklendi. Bunlar ‘var’ keywordünün sağlayamadığı şeyleri bize sağlıyorlar.

Scope : Değişkeni tanımladığınız bölgeye göre isimlendirilir ve değişken de o bölgenin ismiyle anılır. (Global scope’ta tanımlanan değişken global değişkendir gibi.)

Global Scope
JavaScript kodunda herhangi bir yerde tanımlanan değişkenlerdir. Bu değişkenlere her yerden erişebilirsiniz.

Local Scope
Sadece tanımlandığı fonksiyon içinde geçerli olan değişkenlerdir. Dışarıdan bu değişkenlere erişemezsiniz. Function scope diye de anılır.

/* JS */
var name = 'global degisken'; 
console.log(name);
// global degisken
function foo() {
   var name = "local degisken";
   console.log(name);
   // local degisken
}
console.log(name);
// global degisken
Block Scope : Block scope ise her türlü { } süslü parantez arasında olan kısma denir. if-for da dahildir yani.

Var
➩ var function scope’tur.

/* JS */
function foo(){
   var pi = 3.14 
   console.log(pi);
   //3.14
}
console.log(pi);
//undefined
⚠️ Function scope olduğu için if-for tanımlanan değişkenlere dışarıdan erişebilirsiniz.

/* JS */
for(var i = 0; i < 10; i++){
   console.log(i);
   // 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
}
console.log(i);
// 10
➩ Değişken değeri sonradan değiştirilebilir.

/* JS */
var pi = 3;
console.log(pi);
// 3
. . . 
pi = 3.14;
console.log(pi);
// 3.14
➩ Değişken tekrar tanımlanabilir.

/* JS */
var pi = 3;
console.log(pi);
// 3
. . . 
var pi = 3.14;
console.log(pi);
// 3.14
🆕 Const
const ‘constant’ kelimesinden gelir ve ‘sabit’ anlamındadır.

➩ Değişkenin değerini sonradan değiştiremezsiniz. Yani değişkenin değeri sabittir.

/* JS */
const pi= 3;
console.log(pi); 
// 3
pi= 3.14;
console.log(pi); 
//pi'nin değerini sonradan değiştirirseniz bu hatayı alırsınız.
⚠️ Uncaught TypeError: Assignment to constant variable.
➩ const sadece bir kez tanımlanabilir.

/* JS */
const pi = 3;
console.log(pi);
// 3
. . . 
. . .
const pi = 3.1415926535897932384626433;
console.log(pi);
//⚠️Uncaught SyntaxError: Identifier 'pi' has already been declared
➩ const block scope’tur. Yani sadece tanımlandığı { } süslü parantez içerisinden erişilebilir.

/* JS */
{
   const name = 'büşra';
   console.log(name);
   // büşra
}
console.log(name);
// undefined
🆕 Let
➩ Değişkenin değeri sonradan değiştirilebilir.

/* JS */
let pi = 3;
console.log(pi);
// 3
. . . 
. . .
pi = 3.14;
console.log(pi);
// 3.14 
➩ let sadece bir kez tanımlanabilir.

/* JS */
let pi = 3;
console.log(pi);
// 3
. . . 
. . .
let pi = 3.1415926535897932384626433;
console.log(pi);
//⚠️Uncaught SyntaxError: Identifier 'pi' has already been declared
➩ let block scope’tur.

/* JS */
for(let i = 0; i < 10; i++){
   console.log(i);
   // 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
}
console.log(i);
// undefined

## Javascript unary plus (+) operator

Javascript ve diğer programlama dillerinde artı (+) ya da plus (+) operatörü,  toplama işlemi için kullanılmaktadır. Ancak (+) operatörünün Javascript dilinde geliştiricilere avantaj sağlayan bir özelliği daha bulunmaktadır. (+) operatörü, önünde bulunduğu operand eğer sayı değilse, onu sayıya dönüştürmeye çalışır. Operatörün kullanımı şu şekildedir:

`+ degisken`

Yani sadece değişkenin önüne bir (+) işareti eklenir.

Dönüştürülebilen Türler
(+) operatörü aşağıdaki türleri sayıya dönüştürebilir:

* string (sayı olarak)
* null
* boolean
* integer (pozitif veya negatif)
* float (pozitif veya negatif)
* 0x formatındaki onaltılık sayılar.
* scientific (exponent)  bilimsel üslü sayılar.
* Dönüştürülemeyen Türler

(+) operatörü, sayıya dönüştüremediği değerleri NaN olarak verir.

* undefined
* string (yazılar)

**Örnek**

`console.log(+”09″);  // Output: 9`

`console.log(+null);  // Output: 0`

`console.log(+”7″);   // Output: 7`

`console.log(+”-7″);  // Output: -7`

`console.log(+”-3.14″);  // Output: -3.14`

`console.log(+”3.14″);  // Output: 3.14`

`console.log(+false);   // Output: 1`

`console.log(+false);  // Output: 0`

`console.log(+”0xFF”);  // Output: 255`

`console.log(+”123e-5″);  // Output: 0.00123`

`console.log(+”xxx”);   // Output: NaN`

`console.log(+”undefined”);   // Output: NaN`