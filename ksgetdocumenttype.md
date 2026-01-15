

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


| [API экспортных функций](export_function.md) > [Функции работы с документами ](docum_fncts_common.md) > [Общие функции ](common_docum_fncts.md) ksGetDocumentType - Получить тип документа | Scroll [ [ [ ](ksdrawkompasdocumentbyreference.md "К следующему разделу")](common_docum_fncts.md "На уровень выше")](setdocoptions.md "К предыдущему разделу") |
| --- | --- |
  
[Аналог данной функции при использовании Automation - метод ](ksdocument2d_ksgetdocumenttype.md)[ksDocument2D::ksGetDocumentType](ksdocument2d_ksgetdocumenttype.md).

Синтаксис:

int ksGetDocumentType (reference doc);

Входные параметры:

| doc | \- указатель на документ. |
| --- | --- |
  
Возвращаемое значение:

| [тип документа](doctype.md) | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если указатель doc = 0, возвращается тип активного документа.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |