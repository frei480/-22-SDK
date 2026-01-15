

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument ](ikompasdocument.md) > [IKompasDocument - методы ](ikompasdocument_methods.md) Интерфейс IKompasDocument2D | Scroll [ [ [ ](ikompasdocument2d_props.md "К следующему разделу")](ikompasdocument_methods.md "На уровень выше")](ikompasdocument_userdatastoragesmng.md "К предыдущему разделу") |
| --- | --- |
  
Базовый класс графических документов КОМПАС.

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasDocument](ikompasdocument.md)

[IKompasDocument2D](ikompasdocument2d.md)

[IKompasDocument2D1](ikompasdocument2d1.md)

[IPropertyKeeper](ipropertykeeper.md)

Примечание:

1\. Данный интерфейс является базовым для интерфейсов графических документов КОМПАС API - чертежа и фрагмента.

2\. Интерфейс можно получить из коллекции документов [IDocuments](idocuments.md).

3\. Интерфейс может быть получен с помощью метода IUnknown QueryInterface от

•интерфейса документа [IKompasDocument](ikompasdocument.md),

•интерфейса чертежа [IDrawingDocument](idrawingdocument.md),

•интерфейса фрагмента [IFragmentDocument](ifragmentdocument.md).

4\. С помощью метода [IUnknown::QueryInterface](recomendation.md) у интерфейса можно получить дополнительные интерфейсы:

•[IKompasDocument2D1](ikompasdocument2d1.md),

•[IPropertyKeeper](ipropertykeeper.md).

Подразделы:

[IKompasDocument2D - свойства ](ikompasdocument2d_props.md)

[IKompasDocument2D - методы ](ikompasdocument2d_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |