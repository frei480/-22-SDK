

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


| » Нет разделов более высокого уровня « IsGeomObject - Пример использования | Scroll |
| --- | --- |
  
reference itAllObj = CreateIterator( ALL_OBJ, //тип поиска объекта

0 ); //указатель на объект (для движения по группе и внутри макро)

if ( itAllObj ) {

reference obj;

if ( ExistObj( obj = MoveIterator( itAllObj, 'F' )) ){

do {

// проверим геометрический объект или нет

if ( IsGeomObject(obj) )

Message( "геометрический объект" );

// проверим кому принадлежит объект

if ( IsObjFromAssociativeView(obj) )

Message( "Объект из ассоциативного вида" );

// подсветим все объекты имеющие видимые и невидимые участки

if ( IsVisibleOrHiddenArraysInObject(obj) )

LightObj( obj, 1 );

} while( ExistObj ( obj = MoveIterator( itAllObj, 'N' )) );

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |