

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Коллекция документов ](ap2013730.md) > [Интерфейс IDocuments ](idocuments.md) > [IDocuments - методы ](idocuments_methods.md) Add - Создать новый документ и добавить егов коллекцию | Scroll [ [ [ ](idocuments_addcustomdocument.md "К следующему разделу")](idocuments_methods.md "На уровень выше")](idocuments_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idocuments.md)

Синтаксис Automation:

LPDISPATCH Add (long Type, BOOL Visible);

Синтаксис COM:

HRESULT Add([in] DocumentTypeEnum Type, [in, defaultvalue(TRUE)] VARIANT_BOOL Visible, [out, retval] IKompasDocument** Result);

Входные параметры:

| Type | \- тип документа из перечисления [DocumentTypeEnum](documenttypeenum.md), |
| --- | --- |
| Visible | \- видимость документа: TRUE создавать документ в видимом режиме, FALSE в слепом. |
  
Возвращаемое значение:

| указатель на интерфейс [IKompasDocument](ikompasdocument.md) |  |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |