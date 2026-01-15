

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMarks ](imarks.md) > [IMarks - методы ](imarks_methods.md) Add - Создать марку | Scroll [ [ [ ](icutunitmarkings.md "К следующему разделу")](imarks_methods.md "На уровень выше")](imarks_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imarks.md)

Синтаксис Automation:

LPDISPATH Add( DrawingObjectTypeEnum MarkType );

Синтаксис COM:

HRESULT Add([in] DrawingObjectTypeEnum MarkType,

[out, retval] IMark** Result);

Входные параметры:

| MarkType | \- тип объекта из перечисления [DrawingObjectTypeEnum](objtypes.md). |
| --- | --- |
  
Возможные значения MarkType

| ksDrMarkOnLeader | 52 | [IMarkOnLeader](imarkonleader.md) \- Марка/позиционное обозначение с линией-выноской. |
| --- | --- | --- |
| ksDrMarkOnLine | 53 | [IMarkOnLine](imarkonline.md) \- Марка/позиционное обозначение на линии. |
| ksDrMarkInsideForm | 54 | [IMarkInsideForm](imarkinsideform.md) \- Марка/позиционное обозначение без линии-выноски. |
  
Возвращаемое значение:

| Result | \- указатель на базовый интерфейс для марок [IMark](imark.md). |
| --- | --- |
  
Примечание:

Метод позволяет создать новый интерфейс марки. После получения нового интерфейса нужно задать параметры марки и вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |