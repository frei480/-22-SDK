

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс ICutUnitMarkings ](icutunitmarkings.md) > [ICutUnitMarkings - свойства ](icutunitmarkings_props.md) CutUnitMarking - Обозначение узла в сечении, заданное по индексу, ссылке или тексту | Scroll [ [ [ ](icutunitmarkings_methods.md "К следующему разделу")](icutunitmarkings_props.md "На уровень выше")](icutunitmarkings_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icutunitmarkings.md)

Тип данных: указатель на интерфейс [ICutUnitMarking](icutunitmarking.md)

Синтаксис Automation:

| CutUnitMarking = iObject.CutUnitMarking(index) | Получить свойство([* ](1.md)) |
| --- | --- |
| CutUnitMarking = iObject.GetCutUnitMarking(index) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_CutUnitMarking(index, &CutUnitMarking) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (Variant) | \- Индекс обозначения узла в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс объекта, \- reference объекта \- строковое значение текста сверху [ICutUnitMarking::TextUp](icutunitmarking_textup.md). |
| --- | --- |
  
Пример:

mark = iMarks.Mark("A1");

где "А1" - текст сверху

Примечание:

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |