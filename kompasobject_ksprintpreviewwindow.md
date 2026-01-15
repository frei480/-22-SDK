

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksPrintPreviewWindow - Открыть окно предварительного просмотра документа перед печатью | Scroll [ [ [ ](kompasobject_ksreaddouble.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksprintkompasdocumentex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksPrintPreviewWindow](ksprintpreviewwindow.md).

Синтаксис Automation:

long ksPrintPreviewWindow (LPDISPATCH docsArr, long inquiry);

Входные параметры:

| docsArr | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) типа CHAR_STR_ARR, |
| --- | --- |
| inquiry | \- признак запроса документов: 1 - если docsArr = NULL или массив пуст, запросить документы у пользователя, 0 - показать документы без запроса. |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |