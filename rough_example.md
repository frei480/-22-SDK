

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


| » Нет разделов более высокого уровня « Rough - Пример использования | Scroll |
| --- | --- |
  
void Rough_Example (void)

{

reference p;

RoughParam roughPar;

memset (&roughPar, 0, sizeof (RoughParam));

//заполним параметры шероховатости

roughPar.rPar.type=0; // без обработки

roughPar.rPar.around=0;

roughPar.rPar.x = 50; roughPar.rPar.y = 50; // опорная точка

roughPar.rPar.ang = 90; // угол наклона оси знака

roughPar.rPar.cText0=1; // строк над знаком

roughPar.rPar.cText1=0; // строк над полкой

roughPar.rPar.cText2=0; // строк под полкой

roughPar.rPar.cText3=0; // строк под полкой

// массив неопределенной длины строк текста

roughPar.rPar.pText =CreateArray (CHAR_STR_ARR ,0);

AddArrayItem (roughPar.rPar.pText, -1, 6,3, 4);

//параметры выносной полки

roughPar.shPar.psh = 0; // полки нет

roughPar.shPar.ang = 130; // угол наклона ножки

roughPar.shPar.length= 20; // длина ножки

p = Rough (&roughPar); // шероховатость

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |