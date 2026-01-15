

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс ILayerGroup ](ilayergroup.md) > [ILayerGroup - методы ](ilayergroup_methods.md) Delete - Удалить группу слоев | Scroll [ [ [ ](ilayergroup_getlayerstates.md "К следующему разделу")](ilayergroup_methods.md "На уровень выше")](ilayergroup_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayergroup.md)

Синтаксис Automation:

BOOL Delete();

Синтаксис COM:

HRESULT Delete ([out, retval] VARIANT_BOOL * pVal);

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

При удалении группы слоев слои, входящие в нее, из документа не удаляются. Для удаления слоя используется метод [IDrawingObject::Delete](idrawingobject_delete.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |