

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


| » Нет разделов более высокого уровня « CopyObj - пример использования | Scroll |
| --- | --- |
  
void CopyObj_Example (void)

{

reference gr ;

double x,y,ang; scale;

/* задание группы объектов */

gr = NewGroup(0);

/* объекты записываются в модель текущего вида */

LineSeg (-15, 0, 15, 0, 3);

LineSeg ( 0, -15, 0, 15, 3); /* */

Circle (0, 0, 10, 1);

/* закончить формирование группы */

EndGroup();

RequestInfo info;

memset(&info, 0, sizeof(info));

info.promt = " Новое положение базовой точки ";

/* задание параметров копирования */

if ((Cursor (&info, &x, &y, 0)) &&

(ReadFloat (Угол поворота, 0, 0, 360, ang)) &&

(ReadFloat(Масштаб, 1, 0, 999, scale)))

CopyObj(gr, 0, 0, x, y, ang, scale); /* копирование группы gr */

/* базовая точка совпадает с 0,0 */

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |