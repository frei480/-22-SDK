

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


| » Нет разделов более высокого уровня « MoveObj - пример использования | Scroll |
| --- | --- |
  
void MoveObj_Example (void) {

reference gr ;

double x1,y1,x2,y2;

gr = NewGroup(0); /* задание группы объектов */

LineSeg (-15, 0, 15, 0, 3); /* объекты записываются */

LineSeg ( 0, -15, 0, 15, 3); /* в модель текущего вида */

Circle (0, 0, 10, 1);

EndGroup(); /* закончить формирование группы */

RequestInfo info;

memset(&info, 0, sizeof(info));

info.commands = " Базовая точка "; /* задание вектора сдвига */

if (Cursor(&info,&x1,&y1,0)){

info.commands = " Ее новое положение "; /* задание вектора сдвига */

if (Cursor(&info,&x2,&y2, 0))

MoveObj(gr, x2-x1, y2-y1, 0); /* сдвиг группы gr */

}

}; /* MoveObj_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |