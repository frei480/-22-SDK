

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Общие функции ](common_docum_fncts.md) ksGetDocumentTypeByNameW - Получить тип документа (Unicode) | Scroll [ [ [ ](ksgetdocumentsaveversion.md "К следующему разделу")](common_docum_fncts.md "На уровень выше")](ksgetdocumenttypebyname.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::GetDocumentTypeByName](kompasobject_ksgetdocumenttypebyname.md).

Синтаксис:

int LIB_FUNC ksGetDocumentTypeByNameW (LPWSTR fileName);

Входные параметры:

| fileName | \- полное имя файла документа. |
| --- | --- |
  
Возвращаемое значение:

| int | \- [тип документа](doctype.md), |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. Документ при вызове этой функции не создается.

2\. Независимо от используемого оформления возвращается:

– для чертежа - lt_DocSheetStandart,

– для спецификации - lt_DocSpc,

– для текстового документа - lt_DocTxtStandart.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |