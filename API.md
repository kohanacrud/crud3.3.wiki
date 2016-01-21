>      $crud->set_field_type('content_short', array('file', 'uploads', 'pre_', 'views', 'img'),'', '');
       Примеры
>      //$crud->set_field_type('name_en', 'select',  array('y' => 'Да', 'n' => 'Нет'));
>      //$crud->set_field_type('name_en', array('file', 'uploads', 'pre_', 'views', 'img'),'', 'multiple');
>      //$crud->set_field_type('status', 'checkbox', array('y' => 'Да', 'n' => 'Нет', 'ner' => 'Незнаю'));
>      // $crud->set_field_type('status', 'select', array('' => 'Вибрать', 'y' => 'Да', 'n' => 'Нет', 'ner' => 'Незнаю'),'multiple');
>      //$crud->set_field_type('name', 'select', array('y' => 'Да', 'n' => 'Нет'), '', '', array('category', 'name','id', array('id','>','2')));

*  Первый параметр - название поля
*  Второй параметр - тип поля принимает принимает строковою (text,chekbox,radio,textarea,) или масив для поля передачи файла
*  array первый параметр - тип поля,
*  второй - директория сохранения файла,
*  третий - префикс для названия файла,
*  четвертый - принимает флаг vievs для вывода картинок в таблице
*  пятый - может принимать два параметра img - для загрузки картинок others - для других файлов
*  третий параметр - принимает значение поля по дефолту может принимать масив для чекбоксов и радио array('y' => 'Да', 'n' => 'Нет', 'ner' => 'Незнаю')
*  четвертый параметр  - multiple поля множественного выбора
*  пятый - массив атрибутов поля
*   шестой - для полей select, radio, checkbox (в этом случае третий параметр игнорируется)принимает масив например array('category', '{name} №-{id}','id') 1. название таблицы 2. шаблон вывода в поле select 3. имя поля которое попадет в value. 4. Массив, фильтр для выборки из таблицы определенных значений в 3 параметре массива можно вставить array('id','>','IDKEY') тогда значения будет взято из id редактируемой строки.


***

>      $crud->set_one_to_many('relation_copy', 'name', 'bussines_text', 'parent_id');
один ко многим: запись в таблицу relation_copy
1. имя таблицы 
2. поле с какого будет сниматься информация. 
3. поле куда нужно записать 
4. id записи один ко многим

***

>      $crud->show_name_column(array('idRT' => 'Nace', 'title' => 'Title', 'author' => 'Author'));
* переименование полей таблицы вывода

***

      $crud->show_columns('id', 'title', 'author');
Определить поля которые будут отображаться в таблице.

***


>     $crud->callback_befor_delete('call_del');

>     public static function call_del ($key = null) {
>         //return $key['idRT'] +1;
>         //return false;
>      }

Хук перед удалением $key получаем массив значений удаляемой строки, для отмены удаления возвращаем false. Так же можно вернуть id строки которую требуется удалить напр. return 23;

***

>      $crud->callback_after_delete('call_after_del');

>      public static function call_after_del ($key_array = null) {
>          
>      }

>      call_after_del - имя статического метода который запускает хук, задается произвольно.

>      public static function call_after_del ($key_array = null) {

>          //die(print_r($key_array));

>      }

Хук после удаления $key_array получаем массив удаленной строки.

***

>     $crud->callback_before_edit('call_bef_edit');

>     public static function call_bef_edit ($new_array = null, $old_array = null) {
>         return $new_array;
>         //return false;
>     }

Хук перед редактированием записи в метод call_bef_edit получает два массива $new_array - новые значения полей $old_array - старые значения полей. Для изменения возвращаем новый массив. Для отмены редактирования возвращаем false.  

***

>     $crud->callback_before_insert('cal_bef_inser');

>     public static function  cal_bef_inser ($key_array = null) {
>         return $key_array;
>         //return false;
>     }

Хук перед записью в таблицу принимает $key_array - массив значений полей. Для изменения возвращаем новый массив. Для отмены записи возвращаем false.

***

>     $crud->callback_after_insert('cal_insert_inser');

>     public static function cal_insert_inser ($key_array = null) {
>        
>     }

Хук после записи в таблицу принимает $key_array - массив значений полей.

***

     $crud->disable_search();
Отключить поле поиска по всей таблице.

***

    $crud->add_field('name', 'status');
Поля которые будут отображаться при добавлении.

***

    $crud->edit_fields('name', 'status');
Поля которые будут отображаться при редактировании.

***

    $crud->disable_editor('name', 'title');
Отключить текстовые редакторы для выбранных полей.

***

    $crud->enable_delete_group();
Добавить checkbox для группового удаления.

***

    $crud->set_lang('ru');
Определить язык.

***

    $crud->remove_delete();
Убрать возможность удаления.

***

    $crud->remove_add ();
Убрать возможность добавления.

***

    $crud->remove_edit();
Убрать возможность редактирования.

***

    $crud->set_where('id','=', 24);
Применить условия выборки для таблицы 1. имя поля таблицы. 2. оператор сравнения. 3. значение
По строковому значению заключить в двойные скобки "'_string_'"

***

    $crud->add_action('addAction', 'NewButtonAction', 'ban/actionAdd', 'glyphicon glyphicon-tower');
    public static function addAction ($key_array = null) {
        
    }
Добавление экшена 1. имя статического метода 2. Имя кнопки 3. URL(необязательный параметр) 4. класс Bootstrap отображение иконки.

    $crud->enable_export()
Функции экспорта таблицы.

***

    $crud->select_multiselect('name');
изменить вид множественного поля select

***

    $crud->show_views('glyphicon-search');
Вывести кнопку просмотра записи принимает необязательный параметр string класс иконки Bootstrap 3

***

    $crud->icon_edit('glyphicon-pencil');
Переопределяет иконку кнопки редактировать принимает параметр string класс иконки Bootstrap 3

***

    $crud->icon_delete('glyphicon-remove-circle');
Переопределяет иконку кнопки удалить, принимает параметр string класс иконки Bootstrap 3

***

    $crud->validation('name', array('required' => true, 'minlength' => 4, 'maxlength' => 8),
    array('required' => 'Это поле обязательно для заполнения',
    'minlength' => 'Логин должен быть минимум 4 символа',
    'maxlength' => 'Максимальное число символов - 8'));

Валидация полей принимает 1. имя поля 2. массив определяются критерии валидации. 3. Сообщения на не пройденую валидацию по каждому параметру.

Перечень параметров которыми может оперировать метод:
>         required — поле обязательное для заполнения (true или false)
>         remote — указывается файл для проверки поля (например: check.php)
>         email — проверяет корректность e-mail адреса (true или false)
>         url — проверяет корректность url адреса (true или false)
>         date — проверка корректности даты (true или false)
>         dateISO — проверка корректности даты ISO (true или false)
>         number — проверка на число (true или false)
>         digits — только цифры (true или false)
>         creditcard — корректность номера кредитной карты (true или false)
>         equalTo — равное чему-то (например другому полю equalTo:»#pswd»)
>         accept — проверка на правильное расширение (accept: «xls|csv»)
>         maxlength — максимальное кол-во символов (число)
>         minlength — минимальное кол-во символов (число)
>         rangelength — кол-во символов от скольки и до скольки (rangelength: [2, 6])
>         range — число должно быть в диапазоне от и до (range: [13, 23])
>         max — максимальное значение числа (22)
>         min — минимальное значение числа (11)

***

метод  $crud->join позволяет обеденить таблицы связаные межлу собой по сути связь один к одному
 * первый параметр поле основной таблицы к которой конектятся все остальные
 * второй имя таблицы которая подключается
 * третий параметр поле подключаемой таблицы с id одношением к первой
 * четвертый параметр это Primary Key этой таблицы
 * все параметры обязательны
 *
 * $crud->join('news_title_news_id', 'souz_news_index', 'news_id', 'news_id');