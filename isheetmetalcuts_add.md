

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalCuts ](isheetmetalcuts.md) > [ISheetMetalCuts - методы ](isheetmetalcuts_methods.md) Add - Создать объект "вырез" | Scroll [ [ [ ](isheetmetalholes.md "К следующему разделу")](isheetmetalcuts_methods.md "На уровень выше")](isheetmetalcuts_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetalcuts.md)

Синтаксис Automation:

LPDISPATH Add();

Синтаксис COM:

HRESULT Add( ISheetMetalCut** Result);

Возвращаемое значение:

| Указатель на интерфейс отверстия [ISheetMetalCut](isheetmetalcut.md) | \- в случае удачного завершения. |
| --- | --- |
  
Примечания:

1\. Метод позволяет создать новый объект "вырез".

2\. После получения нового объекта нужно задать его параметры и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |