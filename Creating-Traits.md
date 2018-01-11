*** Need To Know ** 

* Traits are what various controls and modules would have as an exisiting characteristics and also url
* Traits uses various request method :
   POST - Add or Save or Create
   GET - Read
   PUT - Update
   DELETE - remove or delete
  e.g Blog uses traits manager/category/review/files giving to urls such as
  Add ("url": "http://localhost/php-angularJS/api/Accounts",
```
#!php


```

   "method": "POST",)
  Remove ("url": "http://localhost/php-angularJS/api/Accounts/id/2",
   "method": "DELETE",)
  Read all ("url": "http://localhost/php-angularJS/api/Accounts",
   "method": "GET",) ETC

*** Creating Traits ***
e.g 

```
#!php

include('TGeneral.php');

Trait Test
{
    use General;
    static $testMap = array('testname', 'description', 'sub', 'featuredimage');
    final static function test_init($table)
    {
        $key = explode('/', $_REQUEST['controller']); // Needded for knowing what request parameters were passed
        unset($key[0]);  
        unset($key[1]);
        $count = count($key);
        General::$map = Test::$testMap;  // Seting general map to trait map for mapping input varibales to nesscary/required ones only
        DBManager::$table = strtolower($table);  // Set Database table to be used
        DBManager::connect();     /// Connects to database
        switch($_SERVER['REQUEST_METHOD'])  // Process request by request method used
        {
            case "DELETE":
            {
                parse_str(file_get_contents("php://input"), $GLOBALS['DELETE']);  // gets all user input from server
                if(empty($GLOBALS['DELETE']))
                {
                    General::$response = 'Bad request missing data';
                }
                DBManager::$key = 'categoryname';
                DBManager::$data[DBManager::$key] = str_replace("-", " ", $GLOBALS['DELETE'][DBManager::$key]);
                General::$response = (General::$response !== 'Bad request missing data') 
                                    ? jsonResponse(200, DBManager::Delete())
                                    : jsonResponse(400, General::$response);
                break;
            }
            case "POST":
            {
                DBManager::$data = mapping($_POST, General::$map);  // Maps the input array to required values and keys only
                DBManager::$key[0] = 'categoryname';
                General::$response = jsonResponse(200, DBManager::Save());  // if table not created change DBManager::Save() to DBManager::Add()
                break;
            }
            case "PUT":
            {
                parse_str(file_get_contents("php://input"), $GLOBALS['PUT']);  // gets all user input from server
                if(empty($GLOBALS['PUT']))
                {
                    General::$response = 'Bad request missing data';
                }
                DBManager::$key[0] = 'id';
                DBManager::$data[DBManager::$key[0]] = str_replace("-", " ", $GLOBALS['PUT'][DBManager::$key[0]]);
                $GLOBALS['PUT'] = @ mapping($GLOBALS['PUT'], General::$map);
                General::$response = (General::$response !== 'Bad request missing data') 
                                    ? jsonResponse(200, DBManager::Update())
                                    : jsonResponse(400, General::$response);
                break;
            }
            case "GET":
            {
                DBManager::$key = null;
                if($count % 2 == 0)
                {
                    foreach($key as $index => $values)
                    {
                        if($index % 2 === 0)
                        {
                            DBManager::$data[@ $key[$index-1]] = str_replace("-", " ", $values);
                        }elseif($index % 2 !== 0){
                            DBManager::$key[] = str_replace("-", " ", $values);
                        }
                    }
                }
                elseif($count % 2 != 0 && $count < 4 && $count > 1)
                {
                    DBManager::$key[0] = 0;
                    DBManager::$key[1] = 1;
                    DBManager::$data[0] = $key[2];
                    DBManager::$data[1] = str_replace("-", " ", $key[3]);
                    DBManager::$cat = str_replace("-", " ", $key[1]);
                }
                self::$response = (self::$response !== 'Bad request') 
                                    ? jsonResponse(200, DBManager::Read())
                                    : self::$response;
                break;
            }
        }
        DBManager::disconnect();
        return General::$response;
    }
}

```