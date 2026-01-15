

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


| » Нет разделов более высокого уровня « SetMacroParam - пример использования | Scroll |
| --- | --- |
  
// пример построения прямоугольника с последующим его редактированием

void DrawRect ()

{

struct

{

double a;

double b;

}

r;

if (EditMacroMode())

//режим редактирования

GetMacroParam (m, &r, sizeof (r));

else

//cоздание нового макроэлемента

{

r.a = 20;

r.b = 10;

}

ReadDouble ("задайте ширину",r.a,0,100, &r.a);

ReadDouble ("задайте высоту",r.b,0,100, &r.b);

Macro(); /* определение макроэлемента */

// Прямоугольник

LineSeg(0, 0, r.a, 0, 0);

LineSeg(r.a, 0, r.a, r.b, 0);

LineSeg(r.a, r.b, 0, r.b, 0);

LineSeg(0, r.b, 0, 0, 0);

reference m = EndObj();

//записать параметры в макроэлемент

SetMacroParam (m, &r, sizeof(r), NULL, NULL, -1);

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |