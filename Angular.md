Angular nedir?
client applications oluşturmak için kullanılan bir framework tur.
Html, CSS ve Javascript/Typescript kullanılır.
Neden Angular kullanırız?
applications giderek complex bir hal almaya başlar. Javascript ve JQuery kodları maintain edilmesi zorlaşır.
Temiz bir yapıda kodları yazmamızı sağlar. Bu sayede kod yazması daha kolay ve uygulamayı maintain etmesi daha rahat olur.
Tekrar kullanabileceğimiz kod bloklarına sahip olmamızı sağlar.
Daha test edilebilir uygulamalar yazmamızı sağlar.
Kurulum
NodeJs yükle (nodejs.org). 
node --version (nodejs version kontrolü yap)
npm install -g @angular/cli (Angular CLI(Command Line İnterface) yükle) - buradaki -g sadece ilgili klasörde değil her yerden erişim sağlamak için.
ng --version (Angular Cli version kontrolü yap)
Yeni proje oluşturma
ng new hello-world (yeni proje oluşturur)
code.visualstudio.com editor yükle ve projeyi bununla aç.
code . (command promptta yazıldığı zaman visualstudiocode açılır)
ng serve (yüklemiş olduğun projeyi localhostta çalıştırır)
Angular Structure
e2e (end to end test veya automated testler burada yapılır.)
node_modules. (3. party kütüphaneleri içerir. projede bunları kullanırız)
src (gerçek source code)
app (komponentler veya modüller  burada yer alır)
assets (static assets, image file, icon, vs burada yer alır)
environments (production ve development ortam değişkenleri yer alır)
favicon.ico (browserda yer alan ikondur.)
index.html (dinamik olarak buraya içerikler yüklenir.)
main.ts (uygulamanın ilk çalıştığı yerdir.
polyfills.ts (Angular ile Browser arasındaki ilişkisel durumu tutar.)
styles.css (Global css dosyasıdır. burada yazılan her yeri etkiler)
test.ts (test ortamına ait değikenleri tutar)
karma.config.js (testleri çalıştırmaya yarar)
Angular.json (standart angular konfigürasyonlarını içerir)
editor.config (editor de yazılan kodlara ait standart configürasyonları içerir)
gitignore (db ayarları gibi git e atılmaması gereken configürasyonları içerir)
package.json (her node proje burada yer alır. kütüphane bağımlılıklarını gösterir. 3. parti uygulama bağımlılık konfigürasyonları içerir. bu sayede node_modules klasörü altındaki yığınla dosyayı versiyon olarak kontrol etmek zorunda kalmayız),
tsconfig.json (typescript compiler ile ilgili ayarları içerir. target alanı es5 typescript compiler kodu çalıştırarak js te dönüştürür. bu sayede browser anlayabilir.)
tslint.json (typescript kodu için static analiz aracı, typescript kodu okunabilirlik ,sürdürülebilirlik ve fonksiyonalite açılarından kontrol eder.
WebPack
otomatik compiler aracıdır. angularda bir dosyayı kaydettiğin zaman otomatik olarak çalışır. 
typescript ve stylesheet dosyaları alıp bundle dosyası içerisinde optimizasyon için sıkıştırır.
polyfills.bundle.js (tüm scriptleri içerir. anguların ihtiyaç duyduğu js versiyonunu ve browser’ın desteklediği js versiyonunu kontrol eder.)
main.bundle.js (tüm kaynak dosyaları içerir.)
styles.bundle.js (tüm stylesheet dosyalarını içerir)
vendor.bundle.js (tüm 3. parti kütüphanelerini içerir)
Hot Module Replacement (HRM) her ne zaman kaynak dosya kaydedilse. webpack otomatik olarak browser refresh eder.
DOM (Document Object Model) vs HTML
DOM memory de tutulan object modelidir. Html ise DOM mu text olarak gösteren bir markup dilidir.
Browser html dökümanını parse ettiği zaman memory de ağaç yapısında object oluşturur. bu obje yapısını vanilla javascript ile oluşturabiliriz. gerçekten html ihtiyaç yoktur. fakat html kullanmak çok kolaydır.
html içerisindeki örneğin <img src=”” /> her bir attribute karşılığı Dom elementinde yer alır {img:src}
bazen html attribute sahip olmasına rağmen dom o attribute sahip olmayabilir. Örneğin  <td colspan = “2”> </td>
bazende DOM da olmasına rağmen html de olmayan attribute olabilir. Örneğin <h1 textContent =”title”> </h1>
Essentials
Typescript 
hatalar compile zamanı yakalanır
strong typing içerir. bu sayede daha takip edilebilen kod yazılır.
Object oriented yapıyı destekler
intellisense içerir.
browser anlaması için compile sonrası typescript js çevrilir.
EcmaScript 5 (tüm browserlar tarafından desteklenmektedir)
tsc main.ts (typescript yeniden compile eder)
Variables
let keyword scope içerisinde geçerlidir sadece. Ecmascript 6 ile gelmiştir. Js dönüştürülürken var olarak dönüşür. scope dışında kullanımlarda compile da hata almasına rağmen, browserda hata almadan çalışır. let initialize edilmemiş değişken içerisinde hem string hem int eklenebilir ve compile hatası almaz.
var keyword js den dolayı scope dışında da geçerlidir. variable string den inte çevrimde compile hatası almazken let keyword compile hatası alır.
let a: number
let b: boolean
let any[] = [1,true,’a’, false];
enum Color {Red, Green, Blue}
let endsWith = (<string>message).endsWith(‘c’);
let endsWith Alternatif = (message as string).endsWith(‘c’);
Functions
let log = function(message){ console.log(message);}
let log = (message) => {console.log(message); }
let log = ()=> console.log();
İnterface
interface Point { x: number, y:number}
let drawPoint  = (point: Point) => console.log(point.x + point.y);
Class 
interface Point { x: number; y:number; draw: () => void; }
let drawPoint  = (point: Point) => console.log(point.x + point.y);
console.log(drawPoint.draw());
Property
get X(){ return this.X}
set X(value) { if(value<0) throw(); this.x = value}
Modules
export class Point { x:number; y: number}
import and export 
ngContent
tekrar kullanılabilen paneller yapılabilmektedir.
<div class=”panel panel-default”> <div class=”panel-heading”><ng-content select =”.heading”></ng-content></div> <div class=”panel-body”> <ng-content class=”.body”></ng-content> </div>
<bootstrap-panel> <div class=”heading”>Heading</div> <div class=”body”> <h2> abkjlj</h2> </div> </bootstrap-panel>
ngContainer
ngContent den farkı source code inspect yapınca orada ngContent bilgisi yer almıyor ve daha temiz.
<div class=”panel panel-default”> <div class=”panel-heading”>Heading</div> <div class=”panel-body”> Body</div>
<bootstrap-panel> <ng-container class=”heading”>Heading</ng-container > <ng-container class=”body”> <h2> abkjlj</h2> </ng-container> </bootstrap-panel>
ngTemplate
<ng-template [ngIf]=”courses.length > 0”> <div> list of courses </div> </ng-template>  
<ng-template [ngIf]=”!(courses.length > 0)”> <div> no courses </div> </ng-template>  
Components
ng g c course (terminal kısa yolu. tüm konfigürasyon otomatik yapılır)
import { Component } from ‘@angular/core’;
@Component({ selector: ‘app’, template:’’})
export class CourseComponent{}
register to app.module.ts → @NgModule({ declarations: [CourseComponent]})
Services
ng g s CoursesService (terminal kısa yolu.)
@Injectable() → decorator dır eğer bu servis constructor içerisinde başka bir servise bağımlılığı varsa internal olarak servisi kullanır.
Directives
*ngFor =”let x of array”
*ngIf = “isActive”
Hidden Property
ngIf den farklı olarak source code yer alır fakat görünmez. hidden domda her zaman yer kaplarken ngIf yer kaplamaz. small objeler için veya değişmeyen ve sürekli toggle yapılan objeler için kullanılması iyidir.
<div [hidden] =”courses.length ==0”> course </div>
ngSwitchCase
ngClass
<span class=”glyphicon” [class.glyhicon-star]=”isSelected” [class.glyhicon-star-empty]=”!isSelected” (click)=”onClick()”></span>
<span class=”glyphicon”  [ngClass]=”{ ‘glyhicon-star’: isselected’, ‘glyhicon-star-empty’ : !isSelected}” (click)=”onClick()”></span> → bunu kullanmak daha temiz üsttekine göre
ngStyle
<button [style.backgroundColor] = “canSave ? ‘blue’ : ‘gray’” [style.color]= “canSave ? ‘black’: ‘white’” [style.fontWeight]= “canSave ? ‘bold’:’normal’” > Save </button>
<button [ngStyle]=”{ ‘backgroundColor’:  canSave ? ‘blue’ : ‘gray, ‘color’: canSave ? ‘black’: ‘white’ }”> Save </button>
Custom Directives
ng g d input-format → kullanıcı textbox üzerinden gittiği zaman formatlamak istiyorsa custom directive kullanılır.
HostListener, dom elementi olarak oradan gelen değerleri tutmaktadır.
@Input(‘format’) format;   @HostListener(‘blur’) onFocus(){ let value = this.el.nativeElement.value; this.el.nativeElement.value = value.toLowerCase()}  constructor(private el: ElementRef){} → ElementRef dom objesine erişmeye yarar
<input type=”text” appInputFormat [format]=”’uppercase’”>
Decorator Functions
@Input(‘course’) course : string; → template içerisinden gelen değerleri alır
@Output(‘course’) course : string; → kullanılan template içerisine değer döndürür.
Dependency Injection
constructor(private courses: CoursesService){}
register to app.module.ts → @NgModule({providers: [CoursesService]})
Template-driven forms (Directives)
BootstrapForm


<form>
   <div class=”form-group”>
        <label for =”firstName”></label>l
        <input ngModel name=”firstName” #firstName=”ngModel” (change)=”changeLog(firstName)” id=”firstName” type=”text” class=”form-control”/>
   </div>
  <button class =”btn btn-primary”>Submit</button>
</form>
FormGroup → FormControl 
value
touched
untouched
dirty
pristine
valid
errors
Reactive Forms (Code) vs Template driven forms
Reactive Forms
validasyon kontrolleri varsa kullanılır
karmaşık formlar
unit test edilebilir.
Template-driven Forms
basit formlar 
basit validasyonlar
oluşturması kolay
daha az kod bloğu
Reactive forms
Consuming Http Services
Getting Data

constructor(private http: Http){}

ngOnInit(){
   http.get(‘http://jsonplaceholder.typicode.com/posts’)
  .subscribe(response => {
   this.posts = response.json();
}, (error: Response) => {
  alert(‘An unexpected error occured’); //toast notification add and log error
});
}
Post Data


createPost(input: HTMLInputElement){ }

ngOnInit(){
 let post = { title: input.value};
  input.value = ‘’;

  this.http.post(‘http://jsonplaceholder.typicode.com/posts’, JSON.stringify(post)).subscribe(response => {
  post[‘id’] = response.json().id;
  this.posts.splice(0,0,post);
  console.log(response.json());
}, (error: Response) => {
  if(error.status === 400)
        this.form.setErrors(error.json());
  else 
        alert(‘An unexpected error occured’);
}
Update Data
Eğer sadece bir kaç tane property update edilecekse ve api servisi destekliyorsa patch methodunu kullan yoksa put methodunu kullan. put tüm objeyi gönderirken patch sadece birkaç property gönderebilir.
updatePost(post){
   this.http.patch(this.url +’/’+ post.id, JSON.stringify({    isRead: true }));

    this.http.put(this.url +’/’+ post.id, JSON.stringify(post))
    .subscribe(response => {
          console.log(response.json());
   });
}
Delete Data


deletePost(post){
    this.http.delete(this.url +’/’+ post.id)
    .subscribe(response => {
          let index = this.posts.indexOf(post);
          this.posts.splice(index,1);
          console.log(response.json());
   }, (error: Response) => {
  if(error.status === 404)
        alert(‘this post has already been deleted’);
  else 
        throw error; //global errorhandler working here
);
}
Catch error in Service


import ‘rxjs/add/operator/catch’;
import ‘rxjs/add/observable/throw;
import {Observable } from ‘rxjs/Observable’;

deletePost(id){
  return this.http.delete(this.url + ‘/’ + id).catch((error:Response)=> {
  if(error.status === 404)
     return Observable.throw(new NotFoundError());

  return Observable.throw(new AppError(error.json()));
});
}

export class AppError{
constructor(public originalError?: any){}
}

export class NotFoundError extends AppError{}

export class BadInput extends AppError{}
Global Error Handler


//register this in providers array in app.module as below
{provide: ErrorHandler, useClass: AppErrorHandler}

export class AppErrorHandler implements ErrorHandler{

  handleError(error){
      alert(‘An unexpected error occured’);
      console.log(error);
  }
}


Routing and navigating
RouterModule
RouterModule.forRoot([
  {path:’’, component: HomeComponent},
  {path: ‘followers’, component: FollowersComponent},
  {path: ‘profile/:username’, component: ProfileComponent},
  {path: ‘profile/:username/:id’, component: ProfileComponent},
  {path: ‘**’, component: NotFoundComponent}
])
RouterOutlet
app.component.html sayfasında aşağıdaki kod eklenir.
<router-outlet></router-outlet>
RouterLink
javascript ve css dosyaları yüklenmez sadece image gibi target dosyalar yüklenir. refresh almaz performans sağlar.
<a routerLink=”/followers”>Followers</a>

router parameter alıyorsa aşağıdaki şekilde property binding yap.
<a [routerLink]=”[‘followers’, follower.id]”> follower</a>

multiple router parameter varsa
<a [routerLink]=”[‘followers’, follower.id, follower.login]”> follower</a>

bootstrapta tıklanan tab aktifliğini sağlamak için routerLinkActive property kullan.
<li routerLinkActive=”active current”><a routerLink=”/followers”>Followers</a>

Get RouterLink parameters
Aynı sayfa içerisinde kalarak routing yapılıyorsa kullanılır
constructor(private route:ActivatedRoute){}

ngOnInit(){
   this.route.paramMap.subscribe(params => {
   console.log(params);
    let id = +params.get(‘userId’);
})
}

Farklı sayfalara gidip tekrar aynı sayfaya dönülüyorsa snaphot kullanılır

constructor(private route:ActivatedRoute){}

ngOnInit(){
   this.route.snapshot.paramMap.get(‘id’);
}
QueryParams
Sending 
<a routerLink=”/followers” [queryParams]=”{page:1, order:’newest’ }” >Followers</a>

Receiving
constructor(private route: ActivatedRoute){}

ngOnInit(){
   this.route.queryParamMap.subscribe();
   this.route.snapshot.queryParamMap.get(‘page’);
}


Bindings Event handling and Data Binding
property binding
<img src=”{{ imageUrl }}” />
<img [src] =”imageUrl”/>  → bunu kullan daha temiz ve kısa
Attribute binding
bazen dom ve html attributeları eşleşmeyebilir. örneğin html içerisindeki  tabloya ait td elementinin colspan attribute dom ile eşleşmemektedir bu durumda angular şu şekilde kullanılır. <td [attr.colspan]=”colSpan> </td>
Class binding
<button class=”btn btn-primary” [class.Active]=”isActive”>button</button> → buradaki isActive typescript class içerisindeki bool bir değişken. isActive değişkeni true ise html button class içerisine Active class ını ekler false ise eklemez.
Style Binding
<button [style.backgroundColor]=”isActive ? ‘blue’ : ‘white’  ” >Save</button>
Event Binding
<button (click)=”onSave($event)” >Save</button> → $event parametresi tüm DOM elementlerini göstermektedir.
Event bubling : eğer iç içe eventler varsa mesala button bir div elementinin içindeyse önce içerde olan button eventi çalışır sonra div içerisindeki event çalışır.
Event bubling engllemek için. durmasını istediğimiz event içerisinde $event.stopPropagation(); yazılmalı. 
<input (keyup.enter)=”onKeyUp($event)” />
Template Variable
<input (keyup.enter)=”onKeyUp($event)” 
export class içerisindeki fonksiyon ise onKeyUp($event){console.log($event.target.value)}
<input #email (keyup.enter)=”onKeyUp(email.value)”>
onKeyUp(email){console.log(email)}
burada # olan template variable kullan.
Two Way Binding	
property binding den farkı data akışı component den view değil sadece hem component to view hemde view to component olmasıdır.
<input [value]=”email” (keyup.enter)= ”email=$event.target.value; onKeyUp()”
email = “fethi@gmail.com”; ”onKeyUp(){console.log(this.email)}
<input [(ngModel)] =”email” (keyup.enter)=”onKeyUp()” /> → Dom object ngModel property sine sahip değildir. Angular bu objeyi Dom içerisine ekler.örneğin ngFor directive de Dom manipule etmek için kullanılır. two binding için ngModel kullan daha temiz. ngModule kullanabilmek için app.module.ts içerisinde imports array kısmına FormsModule ekle. 
Pipes
Uppercase → {{course.title | uppercase | lowercase }}
Lowercase
Decimal → {{course.rating | number:’1.2-2’ }}
Currency → {{course.price | currency:’USD’:true:’3.2-2’ }}
Date → {{ course.date | date: ‘shortDate’ }}
Percent

Bootstrap
getbootstrap.com 
npm install bootstrap --save   → bootstrap download et, ardında node_modules dosyasına dosyaları at. save komutu ise bootstrapı package.json içerisinde dependency olarak at demek.
styles.css dosyası içerisinde @import “~bootstrap/dist/css/bootstrap.css“ ekle
Authentication and Authorization
Deployment
Github
github da shopping adında yeni bir repository oluştur.
console git remote add origin https://github.com/mfmese/shopping-cart.git yaz
eğer origin varsa 
console git remote rm origin yaz ve sil
sonra yeniden bir üstteki ekleme yap
console git push -u origin master yaz ve github gönder.
package.json dosyasına aşağıdaki kodu ekle
"deploy:gh":"ng build --prod --base-href='https://mfmese.github.io/shopping/' && ngh --dir dist/oshop --no-silent"
console npm run deploy:gh yaz ve enterla
github da https://mfmese.github.io/shopping/ yazarak proje çalışıyor mu kontrol et.
Firebase
firebase.google.com login ol ve yeni proje yarat
console  aşağıdaki şekilde ekle
npm install firebase angularfire2 --save
firebase de Add Firebase to your web app butonuna tıkla ve oradaki configurasyona ait sadece propertyleri kopyala
projeden environment.ts dosyasını aç ve oraya aşağıdaki şekilde ekle


export const environment = {
 production: false,
 firebase: {
   apiKey: "AIzaSyBmWA4Inr5tL5UEJl-wLKhvI0r8XDdfQGA",
   authDomain: "shopping-2d96e.firebaseapp.com",
   databaseURL: "https://shopping-2d96e.firebaseio.com",
   projectId: "shopping-2d96e",
   storageBucket: "shopping-2d96e.appspot.com",
   messagingSenderId: "691810723206"
 }
};


app.modules.ts dosyasına imports array içerisine aşağıdakileri ekle 
AngularFireModule.initializeApp(environment.firebase) 
AngularFireDatabaseModule
database erişimi için aşağıdakilerini yapın
firebase ekranından rules tabına gir ve read true yap. yayınla


{
  "rules": {
    ".read": true,
    ".write": "auth != null",
    "categories":{
      ".read":true
    },
    "products":{
      ".read":true
    },
    "shopping-carts":{
      ".read":true,
      ".write":true
    }
  }
}




Advanced
Animations
Angular Material
Redux
Unit Testing
İntegration Testing
Others	
onRemove(course)
let index = this.courses.indexOf(course); this.course.splice(index,1);
onAdd(course)
this.course.push(course);
Trackby
çok fazla data olduğu zaman ngFor ile yüklerken büyük yük getirir. bu yükü azaltmak için kullanılır.
<li *ngFor=”let course of course; trackBy: trackCourse”> {{course.name}} </li>
trackCourse(index, course){ course ? course.id : undefined; }
Observable
DOM da saklanıyorlar. Aynı mail gönderimi gibi, notification geldiği zaman ilgili kişilere gider.  kullanımı observableObject.subscribe(item=> {}) 
asenkron datanın collection haline observable denir.
http servislerinde sadece bir tane obje observable içerisindedir. data stream içerisine gelir ve her nereden subscribe edilirse orada notify edilir.
Multiple Observables Merge


import {Observable } from ‘rxjs/Observable’
import ‘rxjs/add/observable/combineLatest’;

ngOnInit(){
  Observable.combineLatest([
   this.route.paramMap,
   this.route.queryParamMap
   ])
   .subscribe(combined => {
      combined[0].get(‘id’);
      combined[1].get(‘page’);
   });  
}


SwitchMap


import ‘rxjs/add/observable/map;
import ‘rxjs/add/observable/switchmap;

ngOnInit(){
  Observable.combineLatest([
   this.route.paramMap,
   this.route.queryParamMap
   ])
   .switchMap(combined => {
      combined[0].get(‘id’);
      combined[1].get(‘page’);

      return this.service.getAll();
   })
   .subscribe(follwers => this.followers = follwers);
}
LifeCycle Hooks
Angular first create components then renders it. Creates and renders its children then destroys a component.
OnInit
OnChanges
DoCheck
AfterContentInit
Optimistic / Pesimistic Update
modern applications optimistic update kullanıyorlar. Çünkü daha performanslı. Optimistic update de, Önce frontend array doldurulur, sonra backend doldurulur. backend update olmamışsa frontend array rollback yapılır.
Observable / Promises
Async operations larda kullanılıyorlar.
Diğer JS frameworklerinde Promises kullanılırken Angular Observable kullanıyor.
Observables are lazy fakat Promises are eager
Observables lazy olduğu için backend servisi çağırırken subscribe yazmassak servis çağrılmaz.
map operator Promise den Observable çeviriyor
toPromise operator Observable dan Promise çeviriyor.
promise subscribe methoda sahip değildir. then methodu kullanılır result elde etmek için aynı zamanda catch methodu kullanılır hata için.
retry(3) operator servis fail olursa 3 defa çağırır.
Reactive Programming : rxjs extention kütüphanesi reactive style ile yazmayı sağlar.
her ne zaman subscribe yapılırsa o zaman rxjs operatorleri etkilenmektedir. örneğin map, retry, switchmatp vs..
Aşağıdaki durumlardan uzak dur
Her zaman observable promise çevirmek
observable tercih etmek
reactive programlamayı sağlar
bir çok kullanışlı operator sağlarlar



