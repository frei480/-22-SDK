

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


| » Нет разделов более высокого уровня « Table - Пример использования | Scroll |
| --- | --- |
  
void Table_Example (void)

{

reference p;

p = Table ();

LineSeg(50, 50, 90, 50, 1);

LineSeg(50, 40, 90, 40, 1);

LineSeg(50, 30, 90, 30, 1);

LineSeg(50, 50, 50, 30, 1);

LineSeg(70, 50, 70, 30, 1);

LineSeg(90, 50, 90, 30, 1);

Text(52, 48, 0, 5, 1,0, Простой текст); //первая ячейка по точке привязки

ParagraphParam par;

par.x = 72; par.y = 48; //вторая ячейка

par.ang = 0; par.hToleranceat = 0; par.vToleranceat = 0;

par.height = 20; //высота блока форматирования

par.width = 20; //ширина блока форматирования

Paragraph (&par);

int j=2;

TextLine (NEW_LINE, 0, 0, Сложный);

TextLine (NEW_LINE|BOLD_ON, 0, 0, структурированный);

TextLine (NEW_LINE|BOLD_OFF | ITALIC_ON, 0, 0, текст);

EndObj();

EndObj();

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |