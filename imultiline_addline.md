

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IMultiline ](imultiline.md) > [IMultiline - методы ](imultiline_methods.md) AddLine - Добавить линию | Scroll [ [ [ ](imultiline_deleteline.md "К следующему разделу")](imultiline_methods.md "На уровень выше")](imultiline_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imultiline.md)

Синтаксис Automation:

BOOL AddLine( double Offset, long Style );

Синтаксис COM:

HRESULT AddLine( [in]double Offset,

[in]long Style,

[out, retval] VARIANT_BOOL * PVal );

Входные параметры:

| Offset | \- смещение линии относительно базового контура, |
| --- | --- |
| Style | \- стиль линии из перечисления [ksCurveStyleEnum](kscurvestyleenum.md). |
  
Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |