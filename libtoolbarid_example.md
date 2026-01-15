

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


| » Нет разделов более высокого уровня « Пример использования функции LibToolBarId | Scroll |
| --- | --- |
  
//-----------------------------------------------------------------------------

// Получить идентификаторы панелей

// barType == 0 - компактная панель 1 - простая панель

// index - индекс панели

// ---

extern "C" int WINAPI __export LibToolBarId( int barType, int index ){

if ( !barType )

{

// Компактная панель "Крепежные элементы"

return !index ? COMPACT_BAR_CONSTR : -1;

}

#ifndef __LIGHT_VERSION__

else

{

switch( index )

{

case 0: return BAR_CONSTRUCT; // Панель "Конструктивные элементы"

case 1: return BAR_PROFILE; // Панель "Профили"

}

}

#endif

return -1;

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |