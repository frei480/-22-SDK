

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


| » Нет разделов более высокого уровня « RadDimension, RadBreakDimension - Пример использования | Scroll |
| --- | --- |
  
void RadDimension_Example (void)

{

reference p;

RDimParam linPar;

memset (&linPar, 0, sizeof(RDimParam));

Circle(50,50,70,1);

//параметры текста

linPar.tPar.bitFlag = _AUTONOMINAL;

linPar.tPar.pText = 0

linPar.tPar.sign = 0; // значок радиуса ставится автоматически

//параметры привязки диаметрального размера

linPar.sPar.xc = 50; linPar.sPar.yc = 50; //центр

linPar.sPar.rad = 70;

//параметры отрисовки диаметрального размера

linPar.dPar.textPos = 75; // положение текста

linPar.dPar.pt1 = 2; // тип стрелки снаружи

linPar.dPar.pt2 = 0; // размерная линия рисуется

linPar.dPar.shelfDir = 1; //полка направлена вправо

linPar.dPar.ang = 30; //угол наклона размерной линии

p = RadDimension (&linPar); // радиальный размер

reference p1;

RBreakDimParam linPar;

memset (&linPar, 0, sizeof (RDimParam));

Circle(150,50,70,1);

//параметры текста

linPar.tPar.bitFlag = 0;

linPar.tPar.pText = CreateArray(CHAR_STR_ARR ,0);

AddArrayItem (linPar.tPar.pText, -1, "100", 8);

linPar.tPar.sign = 0;

//параметры привязки

linPar.sPar.xc = 50; linPar.sPar.yc = 50; //центр

linPar.sPar.rad = 70;

//параметры отрисовки

linPar.dPar.pt = 1; // тип стрелки изнутри

linPar.dPar.ang = 30; // угол

linPar.dPar.pb = 20; // длина излома

p = RadBreakDimension(&linPar); // радиальный размер с изломом

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |