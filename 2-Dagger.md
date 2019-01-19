**What**? 
: 외부에서 객체를 생성하여 주입한다. 

`Dependency Injection `
`SOLID 중 D 의존성 역전 관계에 뿌리를 두고 있다. `
`class Fruit - > class Apple`
`Apple이 Fruit class 를 상속받아야 하는 경우에 `
`Fruit  class 안에  new Furit() 이라는 객체를 생성하지 않고. `
`외부 Container에서 Fruit라는 객체를 생성하여 Injection 하는 것을 뜻한다. `

**Why? **
:  클래스와의 의존관계를 줄인다. 

**How? **

* Setting 
`        build.gradle (Module : app )
implementation "com.google.dagger:dagger:2.17"
implementation 'com.google.dagger:dagger-android:2.17'
implementation 'com.google.dagger:dagger-android-support:2.17’ 
// if you use the support libraries
kapt 'com.google.dagger:dagger-android-processor:2.17'
kapt 'com.google.dagger:dagger-compiler:2.17' 
`

```{.kotlin}
build.gradle (Module : app )
implementation "com.google.dagger:dagger:2.17"
implementation 'com.google.dagger:dagger-android:2.17'
implementation 'com.google.dagger:dagger-android-support:2.17’
// if you use the support libraries
kapt 'com.google.dagger:dagger-android-processor:2.17'
kapt 'com.google.dagger:dagger-compiler:2.17' 
}
```

**Dagger의 annotation  **
1. Moudule  & Provide: 정의한 객체나 함수를 선언한다. 
2. Inject  : 선언한 객체를 주입시킨다. 
3. Component :  선택된 Module이 DI를 사용할 수 있게 한다. 

***

@Module
 : 삽입 할 수 있는 객체를 제공한다. 

@Module
abstract class ActivityBindModule {
    @ActivityScoped
    @ContributesAndroidInjector(modules = [MainModule::class])
    abstract fun mainActivity()  : MainActivity
}
    @ContributesAndroidInjector 는 binding 해주는 애. 
    MainModule.class 에 가보면 내가 Fragment로 선언한 class들이 정의되어 있다. 
 > @Scope : 객체가 생성되서 메모리를 가질 수 있는 범위. 
@Scope
@Retention(AnnotationRetention.RUNTIME)
annotation class ActivityScoped
@Component
@Singleton
@Component(
    modules = [AndroidSupportInjectionModule::class,
    ApplicationModule::class,
    ActivityBindModule::class,
    GoogleCalendarDataModule::class
    ]
)
interface ApplicationComponent : AndroidInjector<BaseApplication>{
    @Component.Builder
    interface Builder{
        @BindsInstance
        fun application(application : Application) : Builder
        fun bind() : ApplicationComponent
    }

}
    
*  ApplicationComponent를 빌드시키면 prefix로 Dagger(Interface)이름이 만들어지는데 BaseApplication은 Dagger(interface)의 이름으로 bind() 해주면 된다. 

@Provides 
: 생성된 객체에 메소드를 정의한다.
 이 메소드에서 리턴된 객체는 di에 이용될 수 있다. 
@Inject  
: 생성된 객체를 사용한다. 
@Inject
lateinit var googleAccountCredential: GoogleAccountCredential

구글 인증을 위해 필요한 객체를 외부에서 만들고 
이를 주입 시켜주기 위하여 
Inject라는 annotationd을 이용한다. 
