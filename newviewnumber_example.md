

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


| » Нет разделов более высокого уровня « NewViewNumber пример использования | Scroll |
| --- | --- |
  
reference v;

char buf[128];

int number = NewViewNumber();

ViewParam par;

memset (&par, 0, sizeof (ViewParam));

par.x = 10;

par.y = 20;

par.scale = 0.5;

par.ang = 45;

par.color = RGB(10,20,10);

par.state = stACTIVE;

strcpy (par.name, "user view");

//создали вид

v=CreateSheetView(&par, &number);

int numb = GetViewNumber( v);

sprintf (buf,"создали вид numb=%d, number=%d", numb, number);

Message(buf);

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |