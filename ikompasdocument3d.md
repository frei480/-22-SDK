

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument ](ikompasdocument.md) > [IKompasDocument - методы ](ikompasdocument_methods.md) Интерфейс IKompasDocument3D | Scroll [ [ [ ](ikompasdocument3d_props.md "К следующему разделу")](ikompasdocument_methods.md "На уровень выше")](idrawingdocument_technicaldemand.md "К предыдущему разделу") |
| --- | --- |
  
Базовый класс документов-моделей КОМПАС (скрытый).

Иерархия:

[IKompasAPIObject](ikompasapiobject.md)

[IKompasDocument](ikompasdocument.md)

[IKompasDocument3D](ikompasdocument3d.md)

[IExternalTessellationManager](iexternaltessellationmanager.md)

[ISelectionManager](iselectionmanager.md)

[IChooseManager](ichoosemanager.md)

[Интерфейс событий...](ksplmobjectnotify.md)

Синтаксис Automation:

IKompasDocument3D document3D (application.GetActiveDocument());

Синтаксис COM:

pApplication->get_ActiveDocument( &document3D );

Примечание:

1\. Данный интерфейс является базовым для интерфейсов документов-моделей КОМПАС API – детали [IPartDocument](ipartdocument.md) и сборки [IAssemblyDocument](iassemblydocument.md).

2\. Интерфейс можно получить у интерфейса приложения [IApplication](iapplication.md) с помощью свойства [IApplication::ActiveDocument](iapplication_activedocument.md) или свойства [IApplication::Documents](iapplication_documents.md).

3\. У данного интерфейса посредством вызова метода [IUnknown::QueryInterface (const GUID far& IID, void** pif)](recomendation.md) можно получить дополнительные интерфейсы:

•[IEmbodimentsManager](iembodimentsmanager.md)

•[IExternalTessellationManager](iexternaltessellationmanager.md)

•[ISelectionManager](iselectionmanager.md)

•[IChooseManager](ichoosemanager.md)

Подразделы:

[IKompasDocument3D - свойства ](ikompasdocument3d_props.md)

[IKompasDocument3D - методы ](ikompasdocument3d_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |