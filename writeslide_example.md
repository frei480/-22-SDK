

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


| » Нет разделов более высокого уровня « WriteSlide - пример использования | Scroll |
| --- | --- |
  
#ifndef __OWL_WINDOW_H

#include <owl\window.h>

#endif

void WriteSlide_Example ( void ) {

char name[128];

double x, y;

int slideID;

// ввод имени файла для записи слайда

if ( SaveFile(*.rc, name ) ){

if ( Cursor( Укажите точку привязки слайда,&x,&y,NULL,NULL ) ) {

if ( ReadInt( Введите идентификатор слайда, 100, 0, 32000, &slideID ) ) {

if ( !WriteSlide ( name, slideID, x, y ) )

Error( Группа селектирования пуста );

ClearGroup( 0 );

}

}

}

}; /* DrawBitmap_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |