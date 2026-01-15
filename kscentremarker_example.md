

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


| » Нет разделов более высокого уровня « ksCentreMarker - пример использования | Scroll |
| --- | --- |
  
CentreParam cPar; // структура параметров объекта "обозначение центра"

::memset(&cPar, 0, sizeof(cPar));

cPar.x = 50; // точка привязки

cPar.y = 50;

cPar.type = 2; // тип обозначения центра - две оси

cPar.lenXpTail = 40; // длина "хвостиков"

cPar.lenXmTail = 60;

cPar.lenYpTail = 20;

cPar.lenYmTail = 45;

::ksCentreMarker(&cPar); // создать объект "обозначение центра"

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |