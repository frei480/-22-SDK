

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


| » Нет разделов более высокого уровня « BrandLeader - пример использования | Scroll |
| --- | --- |
  
void BrandLeader_Example (void) {

reference p;

BrandLeaderParam leaderPar;

memset(&leaderPar, 0, sizeof(BrandLeaderParam));

leaderPar.cText0 = 1; // число строк в знаке

leaderPar.cText1 = 1; // число строк над ножкой

leaderPar.cText2 = 1; // число строк под ножкой

leaderPar.x=50; leaderPar.y=50; // начало полки

leaderPar.arrowType = 1; // тип стрелки

leaderPar.dirX=-1; // полка влево

leaderPar.pText = CreateArray(CHAR_STR_ARR,0);

AddArrayItem(leaderPar.pText, -1, п.11, 5);

AddArrayItem(leaderPar.pText, -1, Ну, 3);

AddArrayItem(leaderPar.pText, -1, Ту, 3);

leaderPar.pPolyline =CreateArray(POLYLINE_ARR,0);

reference pPoly = CreateArray(POINT_ARR , 0);

MathPointParam mPar;

mPar.x = 10; mPar.y = 10;

AddArrayItem(pPoly , -1, &mPar, sizeof(mPar));

AddArrayItem(leaderPar.pPolyline , -1, &pPoly, sizeof(pPoly));

mPar.x = 30; mPar.y = 10;

ClearArray(pPoly);

AddArrayItem(pPoly , -1, &mPar, sizeof(mPar));

AddArrayItem(leaderPar.pPolyline , -1, &pPoly, sizeof(pPoly));

p = BrandLeader(&leaderPar);

}; /* BrandLeader_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |