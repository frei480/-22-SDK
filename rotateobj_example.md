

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


| » Нет разделов более высокого уровня « RotateObj - пример использования | Scroll |
| --- | --- |
  
void RotateObj_Example (void)

{

reference gr ;

double x,y,ang;

gr = NewGroup (0); //задание группы объектов

LineSeg (-15, 0, 15, 0, 3); // объекты записываются

LineSeg (0, -15, 0, 15, 3); // в модель текущего вида

Circle (0, 0, 10, 1);

EndGroup(); /* закончить формирование группы */

RequestInfo info;

memset (&info, 0, sizeof(info));

info.promt = " Центр поворота ";

// задание параметров поворота

if ((Cursor(&info,&x,&y, 0)) && (ReadFloat (Угол поворота, 0, 0, 360, ang)))

RotateObj (gr, x, y, ang); // поворот группы gr

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |