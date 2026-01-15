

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс ICutUnitMarking ](icutunitmarking.md) > [ICutUnitMarking - свойства ](icutunitmarking_props.md) TextUp - Текст вверху | Scroll [ [ [ ](icutunitmarking_methods.md "К следующему разделу")](icutunitmarking_props.md "На уровень выше")](icutunitmarking_textdown.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icutunitmarking.md)

Тип данных: указатель на интерфейс [IText](itext.md)

Синтаксис Automation:

| TextUp = iObject.TextUp | Получить свойство([* ](1.md)) |
| --- | --- |
| TextUp = iObject.GetTextUp() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_TextUp(&TextUp) | Получить свойство |
| --- | --- |
  
Описание.

Свойство Текст вверху можно использовать для поиска обозначения узла в сечении в коллекции [ICutUnitMarkings](icutunitmarkings.md). Для поиска в функции [IDrawingObjects::Item](idrawingobjects_item.md) или [ICutUnitMarkings::CutUnitMarking](icutunitmarkings_cutunitmarking.md) нужно передать строковое значение текста.

Пример:

сutUnitMarking = iCutUnitMarkings.CutUnitMarking("A1");

где "A1" - Текст вверху

Примечание.

Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |