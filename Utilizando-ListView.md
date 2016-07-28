## Estrutura dos arquivos:

     --br.com.interaje.projetoListview
          |--activities
          |     |--MainActivity.java
          |
          |--adapters
          |     |--DogAdapter.java
          |
          |--utils
          |     |--SimulaBancoDeDados.java
          |
     --res (Arquivos xml)
          |--layouts
          |     |--main_activity.xml
          |     |--dog_item_layout.xml

Considere o objeto abaixo para todos os exemplos

     public class Dog {
          private Long id;
          private String name;
          private Integer age;
     }

## Começaremos pelos arquivos xml (layouts):

### O arquivo main_activity.xml
Este arquivo receberá o elemento que corresponde a uma lista, o `ListView`
Colocamos o elemento `<ListView>` dentro do elemento Pai `<RelativeLayout>`.
Nossa lista irá ocupar o tamanho completo da tela, por isso colocamos o valor `match_parent` para `width` e `height`

     <?xml version="1.0" encoding="utf-8"?>
     <RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
          xmlns:tools="http://schemas.android.com/tools"
          android:layout_width="match_parent"
          android:layout_height="match_parent"
          android:paddingBottom="@dimen/activity_vertical_margin"
          android:paddingLeft="@dimen/activity_horizontal_margin"
          android:paddingRight="@dimen/activity_horizontal_margin"
          android:paddingTop="@dimen/activity_vertical_margin"
          tools:context=".activities.MainActivity">

              <ListView
                   android:id="@+id/dog_list"
                   android:layout_width="match_parent"
                   android:layout_height="match_parent" />

      </RelativeLayout>

### O arquivo dog_item_layout.xml
Este arquivo representará o layout de cada linha da lista. Nele, colocaremos informações contidas na Classe Dog, como nome e a idade do cachorro (Dog).

     <?xml version="1.0" encoding="utf-8"?>
     <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
          android:layout_width="match_parent"
          android:layout_height="wrap_content"
          android:orientation="vertical"
          android:padding="16dp">

          <TextView
               android:id="@+id/item_dog_name"
               android:layout_width="wrap_content"
               android:layout_height="wrap_content" />

          <TextView
               android:id="@+id/item_dog_age"
               android:layout_width="wrap_content"
               android:layout_height="wrap_content" />

     </LinearLayout>

## De volta para o Java
Ufa, telas prontas! Agora vamos fazer a parte que une esses arquivos xml e gerencia os dados exibidos!

### A classe DogAdapter.java
Um `Adapter`, serve para `auxiliar`/`automatizar`/`facilitar` o uso de alguns componentes do Android (ListViews, Spinners, etc). Neste tutorial, estamos usando um `ListView` e isso significa que o `Adapter` irá inflar o arquivo `dog_item_layout.xml` várias vezes dentro do elemento `ListView` (que está dentro de main_activity.xml).

O código ficará disponível neste link: [DogAdapter.java](https://gist.github.com/Felipe00/257199afacd617b678fc057108ee0b6c) 

### A classe MainActivity.java
De volta para nossa `Activity`, vamos concluir o nosso código! Vejamos:

     @Override
     protected void onCreate(Bundle savedInstanceState) {
          super.onCreate(savedInstanceState);
          setContentView(R.layout.activity_main);
          
          // Criamos nosso objeto ListView (buscamos sua instância no arquivo de layout).
          ListView dogListview = (ListView) findViewById(R.id.dog_list);

          // Criamos o adapter passando a lista de Dogs e o contexto da activity.
          NewsAdapter adapter = new NewsAdapter(SimulaBancoDeDados.getDogList(), MainActivity.this);

          // Para finalizar, nós colocamos o adapter na ListView por meio do método setAdapter().
          newsListview.setAdapter(adapter);
    
    }

Por hora temos isso, vale lembrar que este tutorial é um complemento para as aulas e não uma apostila definitiva.
Lembrem-se também: "O trabalho duro sempre supera o talento nato." -Naruto.