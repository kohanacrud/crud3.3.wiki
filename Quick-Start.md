
>    class Controller_Test extends Controller {

>       public function action_index() {
>          $this->response->body(self::asd()->render());
>       }

>       public static  function asd () {
>          $crud = new Cruds;
>          $crud->load_table('table');
>       }
>    }
