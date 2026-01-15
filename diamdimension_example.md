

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


| » Нет разделов более высокого уровня « DiamDimension - Пример использования | Scroll |
| --- | --- |
  
void DiamDimension_Example (void)

K DiamDimension

{

reference p;

RDimParam linPar;

memset (&linPar, 0, sizeof (RDimParam));

Circle(50,50,70,1);

//параметры текста

linPar.tPar.bitFlag = _AUTONOMINAL; // автоматическая простановка текста

linPar.tPar.pText = 0;

linPar.tPar.sign = 0; // знак диаметра ставится автоматически

//параметры привязки диаметрального размера

linPar.sPar.xc = 50; linPar.sPar.yc = 50; // координаты центра

linPar.sPar.rad = 70;

//параметры отрисовки диаметрального размера

linPar.dPar.textPos = 75; // положение текста

inPar.dPar.pt1 = 1; // тип стрелки -изнутри

linPar.dPar.pt2 = 1; // тип стрелки -изнутри

//параметры выносной полки

linPar.dPar.shelfDir = 1; // полка направлена вправо

linPar.dPar.ang = -30; // угол наклона размерной линии

p = DiamDimension(&linPar); // диаметральный размер

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |