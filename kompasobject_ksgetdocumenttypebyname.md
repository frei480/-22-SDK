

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksGetDocumentTypeByName - Получить тип документа DocType | Scroll [ [ [ ](kompasobject_ksgetselectedembodimentmarking.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksgetdocumenttypebynameex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Получить тип документа [DocType](doctype.md)

Аналог данного метода при использовании API экспортных функций - [ksGetDocumentTypeByName](ksgetdocumenttypebyname.md).

Синтаксис Automation:

long ksGetDocumentTypeByName (BSTR fileName);

Входной параметр:

| (BSTR) fileName | \- полное имя файла документа. |
| --- | --- |
  
Возвращаемое значение:

| тип документа DocType "ldefin2d.h" | \- при успешном завершении, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Документ при вызове этой функции не создается.

2\. Независимо от используемого оформления возвращается:

| для чертежа | lt_DocSheetStandart |
| --- | --- |
| для спецификации | lt_DocSpc |
| для текстового документа | lt_DocTxtStandart |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |