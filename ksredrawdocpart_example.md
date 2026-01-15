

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


| » Нет разделов более высокого уровня « ksReDrawDocPart - пример использования | Scroll |
| --- | --- |
  
reference pView = OpenView ( 0 ); // Системный вид текущего документа

RectParam rect; // Структура параметров прямоугольника

rect.pBot.x = 100; // Инициализация структуры pBot низ - лево

rect.pBot.y = 100; // pTop верх - право

rect.pTop.x = 200;

rect.pTop.y = 200;

ksReDrawDocPart( &rect, pView ); // Будет перерисована область во всех граф. окнах документа

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |