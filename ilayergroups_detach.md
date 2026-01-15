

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Виды и слои ](view_layers.md) > [Интерфейс ILayerGroups ](ilayergroups.md) > [ILayerGroups - методы ](ilayergroups_methods.md) Detach - Отсоединить группу слоев | Scroll [ [ [ ](ilayerfilterconditions.md "К следующему разделу")](ilayergroups_methods.md "На уровень выше")](ilayergroups_attach.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ilayergroups.md)

Синтаксис Automation:

BOOL Detach (LPDISPATCH pVal);

Синтаксис COM:

HRESULT Detach ([in] ILayerGroup * pVal, [out, retval] VARIANT_BOOL * Result);

Входные параметры:

| pVal | \- Указатель на интерфейс группы слоев [ILayerGroup.](ilayergroup.md) |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успеха, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Интерфейс группы слоев отсоединяется от коллекции, группа при этом из документа не удаляется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |