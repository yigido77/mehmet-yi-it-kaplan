# mehmet-yi-it-kaplan
BGP201 ÖDEV
// Soru 1: Jenerik Dizi Birleştirme
// İki farklı tipte diziyi alıp tek bir dizide birleştirecek şekilde implemente edin. [cite: 7]
// Çıktı: https://pastecode.io/s/vx9sjmfx [cite: 8]

function mergeArrays<T, U>(arr1: T[], arr2: U[]): (T | U)[] {
    // T ve U, gelen dizilerin tiplerini temsil eder.
    // Dönüş tipi (T | U)[] olarak belirlenir.
    return [...arr1, ...arr2];
}

// Test kodları:
const merged = mergeArrays([1, 2], ["a", "b", "c"]);
console.log(merged); 
console.log(typeof merged[0], typeof merged[2]);
// Soru 2: Tip Koruyucuları (Type Guards)
// useVehicle fonksiyonunu if bloğu içinde tip koruyucusu (in operatörü) kullanacak şekilde implemente edin. [cite: 9]
// Çıktı: https://pastecode.io/s/41ah3fyp [cite: 10]

interface Vehicle {
    speed: number;
}

class Car implements Vehicle {
    speed: number = 100;
    drive() {
        return "Driving a Car";
    }
}

class Truck implements Vehicle {
    speed: number = 80;
    loadCapacity: number = 10;
    haul() {
        return "Hauling cargo";
    }
}

type MyVehicle = Car | Truck;

function useVehicle(vehicle: MyVehicle) {
    // 'in' operatörü ile tip koruyucusu kullanılır.
    if ('loadCapacity' in vehicle) {
        // Bu blokta vehicle tipi Truck'tır
        console.log(${vehicle.haul()} with ${vehicle.loadCapacity} tons.);
    } else {
        // Bu blokta vehicle tipi Car'dır
        console.log(vehicle.drive());
    }
}

// Test kodları:
const car = new Car();
const truck = new Truck();
useVehicle(car);
useVehicle(truck);
// Soru 2: Tip Koruyucuları (Type Guards)
// useVehicle fonksiyonunu if bloğu içinde tip koruyucusu (in operatörü) kullanacak şekilde implemente edin. [cite: 9]
// Çıktı: https://pastecode.io/s/41ah3fyp [cite: 10]

interface Vehicle {
    speed: number;
}

class Car implements Vehicle {
    speed: number = 100;
    drive() {
        return "Driving a Car";
    }
}

class Truck implements Vehicle {
    speed: number = 80;
    loadCapacity: number = 10;
    haul() {
        return "Hauling cargo";
    }
}

type MyVehicle = Car | Truck;

function useVehicle(vehicle: MyVehicle) {
    // 'in' operatörü ile tip koruyucusu kullanılır.
    if ('loadCapacity' in vehicle) {
        // Bu blokta vehicle tipi Truck'tır
        console.log(${vehicle.haul()} with ${vehicle.loadCapacity} tons.);
    } else {
        // Bu blokta vehicle tipi Car'dır
        console.log(vehicle.drive());
    }
}

// Test kodları:
const car = new Car();
const truck = new Truck();
useVehicle(car);
useVehicle(truck);
// Soru 2: Tip Koruyucuları (Type Guards)
// useVehicle fonksiyonunu if bloğu içinde tip koruyucusu (in operatörü) kullanacak şekilde implemente edin. [cite: 9]
// Çıktı: https://pastecode.io/s/41ah3fyp [cite: 10]

interface Vehicle {
    speed: number;
}

class Car implements Vehicle {
    speed: number = 100;
    drive() {
        return "Driving a Car";
    }
}

class Truck implements Vehicle {
    speed: number = 80;
    loadCapacity: number = 10;
    haul() {
        return "Hauling cargo";
    }
}

type MyVehicle = Car | Truck;

function useVehicle(vehicle: MyVehicle) {
    // 'in' operatörü ile tip koruyucusu kullanılır.
    if ('loadCapacity' in vehicle) {
        // Bu blokta vehicle tipi Truck'tır
        console.log(${vehicle.haul()} with ${vehicle.loadCapacity} tons.);
    } else {
        // Bu blokta vehicle tipi Car'dır
        console.log(vehicle.drive());
    }
}

// Test kodları:
const car = new Car();
const truck = new Truck();
useVehicle(car);
useVehicle(truck);
// Soru 5: Fonksiyon Aşırı Yüklemesi (Overloading)
// ID ile çağrıldığında tek bir kullanıcı, isimle çağrıldığında bir kullanıcı dizisi döndüren search fonksiyonunu implemente edin. [cite: 15]
// Çıktı: https://pastecode.io/s/cchk3ho1 [cite: 16]

interface User {
    id: number;
    name: string;
}

const users: User[] = [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" },
    { id: 3, name: "Alice" },
];

// 1. Aşırı yükleme imzası: ID ile arama
function search(id: number): User | undefined;

// 2. Aşırı yükleme imzası: İsim ile arama
function search(name: string): User[];

// Fonksiyon implementasyonu:
function search(query: number | string): User | User[] | undefined {
    if (typeof query === 'number') {
        // ID ile arama yapıldığında tek kullanıcı döndürür.
        return users.find(user => user.id === query);
    } else {
        // İsim ile arama yapıldığında kullanıcı dizisi döndürür.
        return users.filter(user => user.name === query);
    }
}

// Test kodları:
const userById = search(2);
const usersByName = search("Alice");

console.log("By ID:", userById);
console.log("By Name Count:", usersByName.length);
console.log("First by Name:", usersByName[0].name);
// Soru 5: Fonksiyon Aşırı Yüklemesi (Overloading)
// ID ile çağrıldığında tek bir kullanıcı, isimle çağrıldığında bir kullanıcı dizisi döndüren search fonksiyonunu implemente edin. [cite: 15]
// Çıktı: https://pastecode.io/s/cchk3ho1 [cite: 16]

interface User {
    id: number;
    name: string;
}

const users: User[] = [
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" },
    { id: 3, name: "Alice" },
];

// 1. Aşırı yükleme imzası: ID ile arama
function search(id: number): User | undefined;

// 2. Aşırı yükleme imzası: İsim ile arama
function search(name: string): User[];

// Fonksiyon implementasyonu:
function search(query: number | string): User | User[] | undefined {
    if (typeof query === 'number') {
        // ID ile arama yapıldığında tek kullanıcı döndürür.
        return users.find(user => user.id === query);
    } else {
        // İsim ile arama yapıldığında kullanıcı dizisi döndürür.
        return users.filter(user => user.name === query);
    }
}

// Test kodları:
const userById = search(2);
const usersByName = search("Alice");

console.log("By ID:", userById);
console.log("By Name Count:", usersByName.length);
console.log("First by Name:", usersByName[0].name);
// Soru 7: Partial ile Güncelleme Fonksiyonu
// updateUser fonksiyonunu, Partial<User> kullanarak mevcut bir kullanıcıyı güncelleyecek ve Readonly<User> olarak döndürecek şekilde implemente edin. [cite: 20]
// Çıktı: https://pastecode.io/s/gx38e658 [cite: 21]

interface User {
    id: number;
    name: string;
    email: string;
    age: number;
}

// Partial<User>: User tipinin tüm özelliklerini opsiyonel (isteğe bağlı) yapar.
// Readonly<User>: Dönüş tipini salt okunur yapar.
function updateUser(currentUser: User, updates: Partial<User>): Readonly<User> {
    const updatedUser = { ...currentUser, ...updates };

    // Güncellenmiş nesneyi Readonly<User> olarak döndürür.
    return updatedUser as Readonly<User>;
}

// Test kodları:
const initialUser: User = { id: 1, name: "Cem", email: "cem@example.com", age: 30 };
const partialUpdate = { email: "cem.yilmaz@newmail.com", age: 31 };

const finalUser = updateUser(initialUser, partialUpdate);

console.log("Updated Name:", finalUser.name);
console.log("Updated Email:", finalUser.email);
console.log("Updated Age:", finalUser.age);
// finalUser.name = "Yeni İsim"; // Hata vermeli çünkü Readonly
// Soru 8: Rest Parametreleri
// Aldığı tüm sayısal parametreleri toplayan sum fonksiyonunu "rest parameters" kullanarak implemente edin. [cite: 22]
// Çıktı: https://pastecode.io/s/7cwjbf40 [cite: 23]

// ...numbers: number[] rest parametreleri syntax'ıdır.
function sum(...numbers: number[]): number {
    return numbers.reduce((accumulator, currentValue) => accumulator + currentValue, 0);
}

// Test kodları:
const total1 = sum(1, 2, 3);
const total2 = sum(10, 20, 30, 40, 50);
const total3 = sum();

console.log(Sum 1: ${total1});
console.log(Sum 2: ${total2});
console.log(Sum 3: ${total3});
// Soru 9: Soyut Sınıf (Abstract Class)
// getArea adında soyut bir metoda sahip Shape sınıfını ve ondan türeyen Circle sınıfını implemente edin. [cite: 24]
// Çıktı: https://pastecode.io/s/6brsokeo [cite: 26]

// Abstract Sınıflar new ile örneklendirilemezler, sadece miras alınabilirler.
abstract class Shape {
    // Soyut metot: Türeyen sınıflar tarafından uygulanması zorunludur.
    abstract getArea(): number;
}

class Circle extends Shape {
    constructor(public radius: number) {
        super();
    }

    // getArea metodunu implemente ediyoruz. Alan: pi * r^2 [cite: 25]
    getArea(): number {
        return Math.PI * this.radius * this.radius;
    }
}

// Test kodları:
const circle = new Circle(5);
// const shape = new Shape(); // Hata: Soyut sınıflar örneklendirilemez.

console.log(Circle Radius: ${circle.radius});
console.log(Circle Area: ${circle.getArea().toFixed(2)});
// Soru 10: Statik Özellikler ve Metotlar
// MathHelper sınıfına statik PI (3.14159) özelliğini ve statik calculateCircumference metodunu ekleyin. [cite: 27]
// Çevre = 2 * PI * r [cite: 27]
// Çıktı: https://pastecode.io/s/dasgbrz2 [cite: 28]

class MathHelper {
    // Statik özellik: Sınıfın kendisine aittir, nesneye değil.
    public static readonly PI: number = 3.14159; 

    // Statik metot: Sınıfın kendisi üzerinden çağrılır.
    public static calculateCircumference(radius: number): number {
        // Sınıf içindeki statik özelliğe this.PI yerine MathHelper.PI ile erişilir
        return 2 * MathHelper.PI * radius;
    }
}

// Test kodları:
const radius = 10;
const piValue = MathHelper.PI;
const circumference = MathHelper.calculateCircumference(radius);

console.log(PI Value: ${piValue});
console.log(Circumference (r=${radius}): ${circumference.toFixed(2)});
${typeof x});
console.log(Result2 type check: ${typeof y[0]}
// Soru 12: infer ile Fonksiyon Dönüş Tipi
// TypeScript'in ReturnType<T> tipini GetReturnType<T> olarak kendiniz yazın. [cite: 35]
// Çıktı: https://pastecode.io/s/4wmuiupj [cite: 36]

// T bir fonksiyon tipine (..args: any[]) => infer R atanabiliyorsa, infer ile dönüş tipi olan R'yi al, aksi halde any.
type GetReturnType<T> = T extends (...args: any[]) => infer R ? R : any;

// Testler (mevcut koda dokunmadan):
const calculate = (a: number, b: number) => a + b;
const identity = <T>(x: T) => x;

type CalcResult = GetReturnType<typeof calculate>; // Beklenen: number
type IdResult = GetReturnType<typeof identity>;     // Beklenen: unknown (veya T)

const num: CalcResult = 50;
const str: IdResult = "test"; // IdResult unknown olduğu için hata vermez

console.log(CalcResult: ${num});
console.log(IdResult: ${str});
// Soru 13: Mapped Types ve Template Literals
// id: number özelliğini getId: () => number metoduna dönüştürmelidir. [cite: 37]
// Çıktı: https://pastecode.io/s/n0nm1qyf [cite: 38]

interface User {
    id: number;
    name: string;
    isActive: boolean;
}

// Mapped Type: [K in keyof T] ile T'nin tüm anahtarları üzerinde döner.
// as get${Capitalize<K & string>} ile yeni anahtar adı oluşturulur (getProperty).
type CreateGetters<T> = {
    [K in keyof T as get${Capitalize<K & string>}]: () => T[K]
};

// Testler (mevcut koda dokunmadan):
type UserGetters = CreateGetters<User>;

// Beklenen tip:
// {
//   getId: () => number;
//   getName: () => string;
//   getIsActive: () => boolean;
// }

// Tip kontrolü (derleyici hatası almamalı):
let getters: UserGetters;
let idGetter: () => number = getters!.getId;
let nameGetter: () => string = getters!.getName;

console.log("Tip tanımları başarılı."); // Runtime'da bu objeyi kullanmadığımız için sadece tip kontrolü yaparız.
// Soru 14: Rekürsif Tipler (Recursive Types)
// DeepReadonly<T> tipini, iç içe nesneleri de readonly yapacak şekilde tanımlayın. [cite: 39, 40]
// Çıktı: https://pastecode.io/s/hvxwyixj [cite: 41]

type DeepReadonly<T> = {
    readonly [K in keyof T]: T[K] extends (object & infer U) ? DeepReadonly<U> : T[K]
};

// Alternatif (Daha temiz/yaygın):
// type DeepReadonly<T> = {
//     readonly [K in keyof T]: T[K] extends object ? DeepReadonly<T[K]> : T[K]
// };

// Testler (mevcut koda dokunmadan):
interface Inner {
    value: number;
}
interface Outer {
    prop1: string;
    nested: Inner;
    list: number[];
}

type ReadonlyOuter = DeepReadonly<Outer>;

// Tip kontrolü (derleyici hatası almamalı):
let r: ReadonlyOuter = {} as any;
let val = r.prop1;
let nestedVal = r.nested.value;
let listVal = r.list[0];

// r.prop1 = "new"; // Hata vermeli (Readonly)
// r.nested.value = 5; // Hata vermeli (DeepReadonly)

console.log("DeepReadonly tip kontrolü başarılı.");
// Soru 15: Mapped Types ile Filtreleme
// Bir nesne (T) içinden, değeri (v) tipine uyan özellikleri seçmelidir. [cite: 42, 43]
// Çıktı: https://pastecode.io/s/xs3vz9dy [cite: 44]

// K in keyof T ile tüm anahtarlar üzerinde döneriz.
// T[K] extends V ? K : never ile eğer değer tipi V'ye uyuyorsa K'yi (anahtarı), uymuyorsa never (yok say) seçeriz.
// Pick<T, ...> seçilen anahtarları kullanarak yeni bir tip oluşturur.
type PickByValueType<T, V> = Pick<T, {
    [K in keyof T]: T[K] extends V ? K : never
}[keyof T]>;

// Testler (mevcut koda dokunmadan):
interface Data {
    id: number;
    name: string;
    age: number;
    isActive: boolean;
    tags: string[];
}

type OnlyNumbers = PickByValueType<Data, number>;
type OnlyStrings = PickByValueType<Data, string>;

// Beklenen:
// type OnlyNumbers = { id: number; age: number; }
// type OnlyStrings = { name: string; }

let numProps: OnlyNumbers;
let strProps: OnlyStrings;

let id: number = numProps!.id;
let name: string = strProps!.name;
// let age: string = strProps.age; // Hata vermeli

console.log("PickByValueType tip kontrolü başarılı.");
// Soru 16: Nominal Tipleme (Branded Types)
// UserID ve PostID tiplerini tanımlayın. İkisi de string olmalı ama birbirine atanamamalıdır. [cite: 45, 46]
// Çıktı: https://pastecode.io/s/58ktghr0 [cite: 47]

// Brand tipi, string'e görünmez bir '__brand' özelliği ekleyerek nominal tipleme sağlar.
type Brand<T, U> = T & { __brand: U };

// UserID ve PostID'yi Brand tipini kullanarak tanımlıyoruz.
type UserID = Brand<string, 'UserID'>;
type PostID = Brand<string, 'PostID'>;

// Testler (mevcut koda dokunmadan):
const userId: UserID = "user-123" as UserID;
const postId: PostID = "post-456" as PostID;
const genericId: string = "generic-789";

// Atama kontrolü (derleyici hatası almamalı):
let u: UserID = userId;
let p: PostID = postId;

// let u2: UserID = postId; // Hata vermeli: PostID, UserID'ye atanamaz
// let p2: PostID = userId; // Hata vermeli: UserID, PostID'ye atanamaz
let u3: UserID = genericId as UserID; // Cast ile atanabilir

console.log(UserID: ${u}, PostID: ${p});
// Soru 17: Dağıtılmış Koşullu Tipler (Distributive Conditionals)
// FilterUnion<T, U> tipini tanımlayın. Bir Union (T) içinden, U'ya atanabilen tipleri çıkarmalıdır. [cite: 48]
// Çıktı: https://pastecode.io/s/jovpm3um [cite: 49]

// Koşullu tip T bir Union olduğunda dağıtılır (Distributive).
// T extends U ? never : T ifadesi, T'nin U'ya atanabildiği (Union'dan filtrelemek istediğimiz) durumda never'ı (yok say) döndürür.
// Union'da never tipi atlanır.
type FilterUnion<T, U> = T extends U ? never : T;

// Testler (mevcut koda dokunmadan):
type MixedUnion = number | string | boolean | undefined | null;
type FilterOutPrimitives = FilterUnion<MixedUnion, string | number>; // Sadece boolean | undefined | null kalmalı

// Beklenen: boolean | undefined | null
type Expected = boolean | undefined | null;

let filtered: FilterOutPrimitives;
let expected: Expected;

filtered = true;
filtered = undefined;
filtered = null;
// filtered = 5; // Hata vermeli
// filtered = "hello"; // Hata vermeli

console.log("FilterUnion tip kontrolü başarılı.");
// Soru 18: infer ile Fonksiyon Parametresi
// LastParameter<T> tipini tanımlayın. Bir fonksiyonun son parametresinin tipini döndürmelidir. [cite: 50]
// Çıktı: https://pastecode.io/s/zs999065 [cite: 51]

// T extends (...args: [...infer P, infer L]) => any
// ...infer P: Tüm önceki parametreleri bir dizi (P) olarak alır.
// infer L: Son parametreyi (L) alır.
// T bir fonksiyon tipine atanabiliyorsa, son parametrenin tipi olan L'yi döndür.
type LastParameter<T> = T extends (...args: [...infer P, infer L]) => any ? L : never;

// Testler (mevcut koda dokunmadan):
type Func1 = (a: number, b: string) => void;
type Func2 = (a: number) => number;
type Func3 = () => void;

type LastParam1 = LastParameter<Func1>; // Beklenen: string
type LastParam2 = LastParameter<Func2>; // Beklenen: number
type LastParam3 = LastParameter<Func3>; // Beklenen: never (parametresi yok)

let p1: LastParam1 = "last";
let p2: LastParam2 = 99;
let p3: LastParam3; // never olduğu için atama yapılamaz (sadece any ile)

console.log(LastParam1: ${p1}, LastParam2: ${p2});
// Soru 19: infer ile Dizi Elemanı Tipi
// Flatten<T> tipini tanımlayın. T bir dizi ise eleman tipini (T[]->T), değilse T'yi döndürmelidir. [cite: 52]
// Çıktı: https://pastecode.io/s/00r20bmv [cite: 53]

// T extends (infer E)[] ? E : T
// T bir (infer E)[] tipine (yani E tipinde elemanları olan bir diziye) atanabiliyorsa, infer ile eleman tipi E'yi al, aksi halde T'nin kendisini döndür.
type Flatten<T> = T extends (infer E)[] ? E : T;

// Testler (mevcut koda dokunmadan):
type ArrayType = string[];
type PrimitiveType = number;
type MixedArray = Array<string | number>;

type Flat1 = Flatten<ArrayType>;      // Beklenen: string
type Flat2 = Flatten<PrimitiveType>;   // Beklenen: number
type Flat3 = Flatten<MixedArray>;      // Beklenen: string | number

let s: Flat1 = "hello";
let n: Flat2 = 10;
let m: Flat3 = "mix";

console.log(Flat1: ${s}, Flat2: ${n}, Flat3: ${m});
// Soru 20: Template Literal Parsing (Rekürsif)
// ParseRouteParams<T> tipini tanımlayın. /users/:id gibi bir string alıp { id: string } gibi bir nesne tipine dönüştürmelidir. [cite: 54, 55]
// Çıktı: https://pastecode.io/s/q4ktdgpv [cite: 56]

// Route'taki parametreleri ayıklama için rekürsif (özyinelemeli) tip tanımı.
type ParseRouteParams<T> = T extends ${string}/:${infer Param}/${infer Rest}
    ? { [K in Param]: string } & ParseRouteParams</${Rest}> // Parametre varsa onu al ve kalanına tekrar uygula
    : T extends ${string}/:${infer Param}
    ? { [K in Param]: string } // Son parametre varsa onu al
    : {}; // Parametre yoksa boş nesne döndür

// Testler (mevcut koda dokunmadan):
type Route1 = "/users/:userId/posts/:postId";
type Route2 = "/profile/:username";
type Route3 = "/home";

type Params1 = ParseRouteParams<Route1>; // { userId: string, postId: string }
type Params2 = ParseRouteParams<Route2>; // { username: string }
type Params3 = ParseRouteParams<Route3>; // {}

// Tip kontrolü (derleyici hatası almamalı):
let p1: Params1;
let p2: Params2;
let p3: Params3;

let userId: string = p1!.userId;
let postId: string = p1!.postId;
let username: string = p2!.username;
// let missing: string = p1.username; // Hata vermeli

console.log("ParseRouteParams tip kontrolü başarılı.");
