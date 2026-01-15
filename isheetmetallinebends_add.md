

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Листовое тело ](bc2753655.md) > [Интерфейс ISheetMetalContainer ](isheetmetalcontainer.md) > [ISheetMetalContainer - свойства ](isheetmetalcontainer_props.md) > [Интерфейс ISheetMetalLineBends ](isheetmetallinebends.md) > [ISheetMetalLineBends - методы ](isheetmetallinebends_methods.md) Add - Создать объект "сгиб по линии" (добавить сгиб в коллекцию) | Scroll [ [ [ ](isheetmetalbody.md "К следующему разделу")](isheetmetallinebends_methods.md "На уровень выше")](isheetmetallinebends_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isheetmetallinebends.md)

Синтаксис Automation:

LPDISPATH Add();

Синтаксис COM:

HRESULT Add( ISheetMetalBend** Result);

Возвращаемое значение:

| Указатель на линии [ISheetMetalLineBend](isheetmetallinebend.md) | \- в случае удачного завершения. |
| --- | --- |
  
Примечания:

1\. Метод позволяет создать новый интерфейс сгиба по линии.

2\. После получения нового интерфейса нужно задать параметры листового тела и вызвать метод [IModelObject::Update](imodelobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |