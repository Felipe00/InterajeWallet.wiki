## ** Pré-requisitos: **
1. Suporta apenas Java para Android.
2. Usa Android Studio >= 1.5.1.
3. JDK version >= 7.
4. Suporta todas as versões do android a partir da API LEVEL 9 (Android 2.3 Gingerbread & above).

## ** Instalação e Configuração **
Passo 1: Adicione a seguinte dependência para o arquivo `build.gradle` a nível  projeto.

     buildscript {
          repositories {
              jcenter()
          }

          dependencies {
            classpath "io.realm:realm-gradle-plugin:1.1.0"
          }
      }

Passo 2: Aplique o plugin realm-android no topo do arquivo `build.gradle` a nível da aplicação (app).

     apply plugin: 'realm-android'


Passo 3: Crie um arquivo que herde de `Application` para fazer a configuração inicial do Realm. 

     public class MyApplication extends Application {
          @Override
          public void onCreate() {
               super.onCreate();
              // Dessa forma o Realm irá criar um arquivo localizado em Context.getFilesDir() com o nome "default.realm"
              RealmConfiguration config = new RealmConfiguration.Builder(this).build();
              Realm.setDefaultConfiguration(config);
          }
     }

## ** Utilizando! **

Considere o objeto abaixo para todos os exemplos

     public class Dog extends RealmObject {
          @PrimaryKey
          private Long id;
          private String name;
     }

### ** Recuperando dados do banco **

     // Criando a instância padrão
     Realm realm = Realm.getDefaultInstance();

     // Recuperando muitos resultados
     RealmResults<Dog> dogs = realm.where(Dog.class).findAll();

     // Recuperando apenas um resultado
     Dog dog = realm.where(Dog.class).equalTo("id", id).findFirst();
     
### ** Gravando dados do banco **

     // Preencho o objeto com valores
     Dog myDog = new Dog()
     myDog.setId(1L);
     myDog.setName("Hulkzão");
     
     // Criando a instância padrão
     Realm realm = Realm.getDefaultInstance();

     // Inicia a comunicação com o banco
     realm.beginTransaction();

     // Copia para a instância os valores que serão gravados
     realm.copyToRealm(myDog);

     // Grava de fato os valores passados para instância
     realm.commitTransaction();

