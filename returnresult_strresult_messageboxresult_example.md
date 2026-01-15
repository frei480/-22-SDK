

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| » Нет разделов более высокого уровня « ReturnResult, StrResult, MessageBoxResult - пример использования | Scroll |
| --- | --- |
  
void ReturnResult _Example ( void ) {

char s[80];

LineSeg ( 0, 0, 0, 0, 1 ); /* совпадающие узлы отрезка */

if ( ReturnResult ( ) ) {

/* выдать сообщение в специальном окне */

MessageBoxResult( );

};

Circle ( 10, 10, 0, 1 ); /* нулевой радиус окружности */

if ( ReturnResult ( ) ) {

StrResult( s, 80 );

Error( s );

}:

}; /* ReturnResult */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |