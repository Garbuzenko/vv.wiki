<?php

require_once $_SERVER['DOCUMENT_ROOT'] . "/config.php";
require_once $_SERVER['DOCUMENT_ROOT'] . "/lib/db.php";
require_once $_SERVER['DOCUMENT_ROOT'] . "/lib/functions.php";


function transformTime($minutes) {
    if (empty($minutes))
      return null;
      
    if ($minutes < 60)
      return $minutes.' мин.';
      
    
    $result = date('G ч. i', mktime(0,$minutes));
    
    return $result.' мин.';
}

//категории
$cat = db_query("SELECT * FROM vv_category ORDER by sort");

if ($cat == false)
  exit();


$response = '';
$buttons = array();
$category = array();
$categoryAnswer = array();
$categoryName = array();

foreach ($cat as $val) {
    
    $n = mb_strtolower($val['name'],'utf-8');
    
    $categoryName[ $n ] = $val['id'];
    
    $category[ $n ] = $val['id'];
    $categoryAnswer[ $n ] = $val['answer'];
    
    if (!empty($val['name2'])) {
        $n = mb_strtolower($val['name2'],'utf-8');
    
        $category[ $n ] = $val['id'];
        $categoryAnswer[ $n ] = $val['answer'];
    }
    
    if (!empty($val['name3'])) {
        $n = mb_strtolower($val['name3'],'utf-8');
    
        $category[ $n ] = $val['id'];
        $categoryAnswer[ $n ] = $val['answer'];
    }
    
    $buttons[] = array(
        'title'=>$val['name'],
        'hide'=>true
    );
}

$dataRow = file_get_contents('php://input');
header('Content-Type: application/json');

/**
 * Впишите сюда своё активационное имя
 */
$mySkillName = 'Рецепты Вкусвилл';

try{
    if (!empty($dataRow)) {
        //Лог, чтобы проверять запросы. Закомментируйте эту стрчоку, если он вам не нужен
       file_put_contents('alisalog.txt', date('Y-m-d H:i:s') . PHP_EOL . $dataRow . PHP_EOL, FILE_APPEND);

        //Преобразуем запрос пользователя в массив
        $data = json_decode($dataRow, true);
        
        ob_start();
        print_r($data);
        $h = ob_get_clean();
        file_put_contents($_SERVER['DOCUMENT_ROOT'].'/bots/alisa/vkusvil/test.txt',$h);

        //Проверяем наличие всех необходимых полей
        if (!isset($data['request'], /*$data['request']['command'],*/ $data['session'], $data['session']['session_id'], $data['session']['message_id'], $data['session']['user_id'])) {
            /**
             * Нет всех необходимых полей. Не понятно, что вернуть, поэтому возвращаем ничего.
             */
            $result = json_encode(array());
        } else {
            /**
             * Получаем что конкретно спросил пользователь
             */
            $text = $data['request']['command'];

            session_id($data['session']['session_id']); // В Чате спрашивали неодногравтно как использовать сессии в навыке - показываю
            session_start();

            /**
             * Приводим на всякий случай запрос пользователя к нижнему регистру
             */
            $textToCheck = strtolower($text);
            

            if (empty($text) && empty($data['request']['payload'][0])) {
                
                 $answerText = 'Выберите категорию: ';
                 $catText = null;
                 
                 foreach($categoryName as $name=>$val) {
                    if (empty($catText))
                      $catText = $name;
                      
                    else
                      $catText .= ', '.$name;
                 }
                 
                 $answerText .= $catText.'. Можно выбрать голосом или с помощью кнопок в нижней части экрана. Так же вы можете поискать рецепты по названию, например "Окрошка"';
                
                
                 $response = json_encode(array(
                    'version' => '1.0',
                    'session' => array(
                        'session_id' => $data['session']['session_id'],
                        'message_id' => $data['session']['message_id'],
                        'user_id' => $data['session']['user_id']
                    ),
                    'response' => array(
                        'text' => $answerText,
                        // Ставьте плюсик перед гласной, на которую делается ударение. Если вам нужна пауза, добавьте " - ", т.е. дефис с пробелом до и после него.
                        'tts' => $answerText,
                        'buttons' => $buttons
                    )
                ));
            }
            // ------------------------------------------------------------------------------------------------
            else if ($text == 'помощь') {
                $response = json_encode([
                    'version' => '1.0',
                    'session' => [
                        'session_id' => $data['session']['session_id'],
                        'message_id' => $data['session']['message_id'],
                        'user_id' => $data['session']['user_id']
                    ],
                    'response' => [
                        'text' => 'Навык позволяет посмотреть более 500 рецептов, а также заказать продукты из понравившихся рецептов в магазинах Вкусвилл. Для выхода скажите "Алиса хватит"',
                        'tts' => 'Навык позволяет посмотреть более 500 рецептов, а также заказать продукты из понравившихся рецептов в магазинах Вкусвилл. Для выхода скажите "Алиса хватит"',
                        'buttons' => $buttons,

                    ]
                ]);
            }
            // ------------------------------------------------------------------------------------------------
            else if ($text == 'хватит' || $text == 'выход') {
                $response = json_encode([
                    'version' => '1.0',
                    'session' => [
                        'session_id' => $data['session']['session_id'],
                        'message_id' => $data['session']['message_id'],
                        'user_id' => $data['session']['user_id']
                    ],
                    'response' => [
                        'text' => 'Приятного дня',
                        'tts' =>  'Приятного дня',
                        'buttons' => [],
                        'end_session' => true // при возврате true сессия в навыке прерывается,
                                              // но на смартфонах навык не закрывается и следующий запрос пользователя
                                              // идет опять в наш навык, не в алису.
                    ]
                ]);
            }
            // ------------------------------------------------------------------------------------------------
            
            else if (!empty($category[ $text ]) || (!empty($data['request']['payload'][0]) && preg_match('/cat/',$data['request']['payload'][0]) ) ) {
                
                $list = array();
                $showFooter = false;
                
                if (!empty($category[ $text ])) {
                    $answer_text = $categoryAnswer[$text];
                    $cat_id = $category[ $text ];
                    $offset = 0;
                }
                  
                else {
                    $answer_text = 'Следующий рецепт';
                    $off = explode('-',$data['request']['payload'][0]);
                    $cat_id = intval($off[1]);
                    $offset = intval($off[2]);
                }
                
                if ($text == 'блюдо дня') {
                    $soups = db_query("SELECT id,
                     name, 
                     text,
                     time,
                     img_id,
                     price,
                     kilocalories  
                     FROM vv_recipe 
                     WHERE cat_id!=5 
                     ORDER BY RAND() 
                     LIMIT 1");
                }
                
                else if ($text == 'на скорую руку') {
                     $soups = db_query("SELECT id,
                     name, 
                     text,
                     time,
                     img_id,
                     price,
                     kilocalories  
                     FROM vv_recipe 
                     WHERE cat_id!=5 
                     AND time <= 30  
                     LIMIT 5");
                }
                
                else {
                     
                     $count = db_query("SELECT COUNT(id) AS cnt FROM vv_recipe WHERE cat_id=".$cat_id);
                     
                     $soups = db_query("SELECT id,
                     name, 
                     text,
                     time,
                     img_id,
                     price,
                     kilocalories  
                     FROM vv_recipe 
                     WHERE cat_id='".$cat_id."' 
                     ORDER BY id 
                     LIMIT ".$offset.", 5");
                     
                     $offset+=5;
                     
                     if ($count[0]['cnt'] > $offset) {
                        $showFooter = true;
                     }
                     
                     else {
                        $showFooter = false;
                     }
                     
                }
                
                
                
                $footerText = null;
                
                if ($showFooter == true)
                  $footerText = 'Показать ещё';
                
                $footer = array(
                     'text' => $footerText,
                     'button' =>  array( 'text' =>'показать ещё', 'payload'=>array( 'cat-'.$category[ $text ].'-'.$offset))
                );
                
                
                $list = array();
                $i = 1;
                
                foreach ($soups as $val) {
                    
                    $t = transformTime($val['time']);
                    
                    $list[] = array(
                          'image_id' => $val['img_id'],
                          'title' => $val['name'],
                          'description' => $t.' | '.$val['price'].' руб. | '.$val['kilocalories'].' kcal',
                          'button' => array(
                            'text' => 'Рецепт №' . $val['id']
                          )
                    ); 
                    
                    $i++;
                }
                
                $response = json_encode(array(
                    'version' => '1.0',
                    'session' => array(
                        'session_id' => $data['session']['session_id'],
                        'message_id' => $data['session']['message_id'],
                        'user_id' => $data['session']['user_id']
                    ),
                
                    'response' => array(
                        'text' => $answer_text,
                        'tts' => $answer_text,
                        "card" => array( 'type' => 'ItemsList',
                                         'header' => array('text' => $text),
                                         'items' => $list,
                                         'footer' => $footer

                        ),
                        'buttons' => $buttons,
                        'end_session' => false
                    )
                ));
            }
              else if (preg_match('/рецепт/', $text )) {
                
                $a = explode(' ',$text);
                $recipe_id = intval($a[1]);
                
                $recipe = db_query("SELECT name, text, img_id, link, url  
                FROM vv_recipe 
                WHERE id=".$recipe_id." 
                LIMIT 1");
                
                $recipe[0]['text'] = str_replace("\r\n",' ',$recipe[0]['text']);
                
                if (strlen($recipe[0]['text']) > 1024)
                  $recipe[0]['text'] = mb_substr($recipe[0]['text'],0,1020).'...';
                
                $footerText = null;
                $url = null;
                
                if (!empty($recipe[0]['link'])) {
                    $footerText = 'Добавить продукты в корзину';
                    $url = $recipe[0]['link'];
                    
                    $buttons[ 0 ] = array(
                      'title' => 'Список продуктов',
                      'url' => $url,
                      'hide' => true
                    );
                }
                
                $footer = array(
                     'text' => $footerText,
                     'button' =>  array( 'text' =>$footerText, 'url'=> $url),
                     'payload' => array()
                );
                
               $response = json_encode(array(
                    'version' => '1.0',
                    'session' => array(
                        'session_id' => $data['session']['session_id'],
                        'message_id' => $data['session']['message_id'],
                        'user_id' => $data['session']['user_id']
                    ),
                    'response' => array(
                        'text' => $recipe[0]['name'],
                        'tts' => $recipe[0]['name'],
                        'card' => array( 'type'   => 'BigImage',
                                    'image_id' => $recipe[0]['img_id'],
                                    'title' => $recipe[0]['name'],
                                    'description' => $recipe[0]['text'],
                                    'button' => array('text'=>'Рецепт на сайте Вкусвилл', 'url' => $recipe[0]['url'])
                                  ),
                        'buttons' => $buttons,
                        'end_session' => false
                    )
                ));

              }else {
                
                
              $text = clearData($text);
              $query = db_query("SELECT id,
              name, 
              text,
              time,
              img_id,
              price,
              kilocalories  
              FROM vv_recipe 
              WHERE MATCH (name) AGAINST ('".$text."')
              ORDER BY id 
              LIMIT 5");
              
              if ($query != false) {
                 
                 $list = array();
                 $answer_text = 'Вот что удалось найти';
                
                 foreach ($query as $val) {
                    
                    $t = transformTime($val['time']);
                    
                    $list[] = array(
                          'image_id' => $val['img_id'],
                          'title' => $val['name'],
                          'description' => $t.' | '.$val['price'].' руб. | '.$val['kilocalories'].' kcal',
                          'button' => array(
                            'text' => 'Рецепт №' . $val['id']
                          )
                    ); 
                }
                
                $response = json_encode(array(
                    'version' => '1.0',
                    'session' => array(
                        'session_id' => $data['session']['session_id'],
                        'message_id' => $data['session']['message_id'],
                        'user_id' => $data['session']['user_id']
                    ),
                
                    'response' => array(
                        'text' => $answer_text,
                        'tts' => $answer_text,
                        "card" => array( 'type' => 'ItemsList',
                                         'header' => array('text' => $text),
                                         'items' => $list

                        ),
                        'buttons' => $buttons,
                        'end_session' => false
                    )
                ));
                 
              }
              
              else {
                 $answer_text = 'Не понимаю Вас';
                 $response = json_encode([
                    'version' => '1.0',
                    'session' => [
                        'session_id' => $data['session']['session_id'],
                        'message_id' => $data['session']['message_id'],
                        'user_id' => $data['session']['user_id']
                    ],
                    'response' => [
                        'text' => $answer_text,
                        'tts' => $answer_text,
                        'buttons' => $buttons,
                        'end_session' => false
                    ]
                ]);
              }
            


              }

       }
    } else {
        
        $response = json_encode([
            'version' => '1.0',
            'session' => 'Error',
            'response' => [
                'text' => 'Отсутствуют данные',
                'tts' =>  'Отсутствуют данные'
            ]
        ]);
        
    }

    echo $response;
} catch(\Exception $e){
    echo '["Error occured"]';
}