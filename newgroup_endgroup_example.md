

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


| » Нет разделов более высокого уровня « NewGroup, EndGroup - Пример использования | Scroll |
| --- | --- |
  
void NewGroup_Example (void) {

reference gr ;

double x,y,m,ang;

Phantom FANTOM;

gr = NewGroup(1); /* задание группы объектов */

LineSeg (-15, 0, 15, 0, 3); /* объекты записываются */

LineSeg ( 0, -15, 0, 15, 3); /* во временный список */

Circle (0, 0, 10, 1);

EndGroup(); /* закончить формирование группы */

/* ввод точки с отображением фантома и копирование группы*/

FANTOM.phType=1;

FANTOM.type1.gr=gr;

FANTOM.type1.xBase=0; FANTOM.type1.yBase=0;

FANTOM.type1.scale=1; FANTOM.type1.ang=0;

RequestInfo info;

memset(&info, 0, sizeof(info));

info.promt = " Точка привязки ";

if (Cursor(&info, &x, &y, &FANTOM))

CopyObj(gr, x, y, m, ang);

if (YesNo(Удалять?))

DeleteObj(gr);

}; /* NewGroup_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |