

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс ILayerGroups ](ilayergroups.md) > [ILayerGroups - методы ](ilayergroups_methods.md) Add - Создать группу | Scroll [ [ [ ](ilayergroups_attach.md "К следующему разделу")](ilayergroups_methods.md "На уровень выше")](ilayergroups_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayergroups.md)

Синтаксис Automation:

LPDISPATCH Add( [in] LPDISPATCH owner, [in] VARIANT_BOOL dinamic );

Синтаксис Automation:

HRESULT Add( [in] IView* owner, [in] VARIANT_BOOL dinamic, [out, retval] ILayerGroup** Result );

Входные параметры:

| owner | \- вид - владелец группы, |
| --- | --- |
| dinamic | \- признак динамической группы. |
  
Возвращаемое значение:

| [Указатель на интерфейс группы слоев ILayerGroup](ilayergroup.md) |  |
| --- | --- |
  
Примечание:

Группа добавляется в коллекцию.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |