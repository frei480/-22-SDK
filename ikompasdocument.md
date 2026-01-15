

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) Интерфейс IKompasDocument | Scroll [ [ [ ](ikompasdocument_props.md "К следующему разделу")](ba1711015.md "На уровень выше")](ba1711015.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс событий документа, работа с файлом...](ksdocumentfilenotify.md)

Базовый класс документов КОМПАС.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasDocument](ikompasdocument.md)

[IKompasDocument1](ikompasdocument1.md)

Примечание:

1\. Данный интерфейс является базовым для всех интерфейсов документов КОМПАС API.

2\. Данный интерфейс может быть получен следующими способами:

•от интерфейса приложения [IApplication](iapplication.md) с помощью свойства [IApplication::ActiveDocument](iapplication_activedocument.md),

•от интерфейса коллекции документов [IDocuments](idocuments.md) с помощью свойства [IDocuments::Item](idocuments_item.md) и методов [IDocuments::Add](idocuments_add.md), [IDocuments::Open](idocuments_open.md),

•от интерфейса элемента библиотеки документов [IInsert](iinsert.md) с помощью метода [IInsert::Edit](iinsert_edit.md).

3\. С помощью метода [IUnknown::QueryInterface](recomendation.md) у интерфейса можно получить дополнительный интерфейс [IKompasDocument1](ikompasdocument1.md)и [IProductDataManager](iproductdatamanager.md).

Подразделы:

[IKompasDocument - свойства ](ikompasdocument_props.md)

[IKompasDocument - методы ](ikompasdocument_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |