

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


| » Нет разделов более высокого уровня « CutLine - пример использования | Scroll |
| --- | --- |
  
void CutLine_Example (void) {

reference p;

CutLineParam cutPar;

memset(&cutPar, 0, sizeof(CutLineParam));

cutPar.right =1; // стрелка справа

strcpy (cutPar.str, A); // надпись

cutPar.x1 = 30; // координаты надписи у первого участка

cutPar.y1 = 65;

cutPar.x2 = 95; // координаты надписи у второго участка

cutPar.y2 = 15;

cutPar.pMathPoint = CreateArray(POINT_ARR, 0);

MathPointParam par;

par.x=50; par.y=50; // первая точка

AddArrayItem(cutPar.pMathPoint, -1, &par, sizeof(par));

par.x=50; par.y=30; // вторая точка

AddArrayItem(cutPar.pMathPoint, -1, &par, sizeof(par));

p = CutLine(&cutPar);

}; /* CutLine_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |