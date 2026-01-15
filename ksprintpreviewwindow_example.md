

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


| » Нет разделов более высокого уровня « ksPrintPreviewWindow - пример использования | Scroll |
| --- | --- |
  
char buf[128];

//создать динамический массив строк

reference docsArr = CreateArray(CHAR_STR_ARR,0);

//наполним массив

strcpy(buf,"d:\\\0\\\\_222.cdw");

AddArrayItem(docsArr, -1, buf, sizeof(buf));

strcpy(buf,"d:\\\0\\\\_2.cdw");

AddArrayItem(docsArr, -1, buf, sizeof(buf));

//в просмотровом окне должно появиться два документа, которые нужно распечатать

if (! ksPrintPreviewWindow(docsArr, // динамический массив указателей CHAR_STR_ARR

1)) { // 1 - если docsArr = 0 или массив пуст,

// запросить документы у пользователя

// 0 - без запроса

// если неудачное завершение - выдадим результат работы нашей функции

MessageBoxResult();

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |