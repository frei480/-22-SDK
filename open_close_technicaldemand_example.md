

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


| » Нет разделов более высокого уровня « Пример задания технических требований | Scroll |
| --- | --- |
  
void TechnicalDemand_Example (void) {

reference p;

reference pGab = CreateArray(RECT_ARR,0) ;

RectParam par;

par.pTop.x= 230; par.pTop.y = 80;

par.pBot.x= 415; par.pBot.y = 65;

AddArrayItem(pGab,-1, &par, sizeof(RectParam));

par.pTop.x= 45; par.pTop.y = 30;

par.pBot.x= 230; par.pBot.y = 15;

AddArrayItem(pGab,-1, &par, sizeof(RectParam));

// размещение на 2 страницах

reference tDem;

if(OpenTechnicalDemand( pGab)) {

TextLine (NEW_LINE ,0,0 ,1111111);

TextLine (NEW_LINE ,0,0 ,222222);

TextLine (NEW_LINE ,0,0 ,3333333);

TextLine (NEW_LINE ,0,0 ,4444444);

TextLine (NEW_LINE ,0,0 ,5555555);

TextLine (NEW_LINE ,0,0 ,6666666);

tDem =CloseTechnicalDemand();

}

DeleteArray(pGab);

// размещение на 1 странице

if(OpenTechnicalDemand( 0)) {

TextLine (NEW_LINE ,0,0 ,1111111);

TextLine (NEW_LINE ,0,0 ,222222);

TextLine (NEW_LINE ,0,0 ,3333333);

TextLine (NEW_LINE ,0,0 ,4444444);

TextLine (NEW_LINE ,0,0 ,5555555);

TextLine (NEW_LINE ,0,0 ,6666666);

CloseTechnicalDemand();

}

}; /* TechnicalDemand_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |