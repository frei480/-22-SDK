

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


| » Нет разделов более высокого уровня « ksCopyObj - пример использования | Scroll |
| --- | --- |
  
ViewParam par;

int number = 5;

par.x = 20;

par.y = 60;

par.scale = 1;

par.ang = 0;

par.color = RGB(10,20,10);

par.state = stACTIVE;

strcpy(par.name, "user view");

//создали вид

reference v = CreateSheetView(&par, &number);

//создали слой

Layer(5);

LineSeg(20, 10, 20, 30, 1);

LineSeg(20, 30, 40, 30, 1);

LineSeg(40, 30, 40, 10, 1);

LineSeg(40, 10, 20, 10, 1);

//копируем вид (для вида точки задаются в листовых координатах)

reference p = ksCopyObj(l1, 20, 60, 40, 80, 1, 0 );

LightObj (p, 1);

Message("Подсветили скопированный вид");

LightObj (p, 0);

//сдвинули скопированный вид

MoveObj(p, 50, 0);

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |