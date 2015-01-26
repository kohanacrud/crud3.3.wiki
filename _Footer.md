>     class Controller_Test extends Controller {

>     public function action_index() {
>         $this->response->body(self::asd()->render());
>     }


>     public static  function asd () {
>         $crud = new Cruds;
>         $crud->load_table('table');
>     }
>     }

Для начала роботы требуется базовые настройки. Это создание объекта класса и определение таблицы в нашем случае table. Создание объекта класса должно находится в статическом методе, название произвольное. И непосредственно вывод self::asd()->render(). См. Пример выше. В файле модуля init.php прописываем роут:

> Route::set('test', Kohana::$config->load('crudconfig.base_url'))
>     ->defaults(array(
>     'controller' => 'test',
>     'action'     => 'index',
> ));

В нашем случае это контроллер test. Требуется заменить только имя контроллера и экшена.
В файле config/crudconfig.php нужно определить URL по которому будет доступен crud.