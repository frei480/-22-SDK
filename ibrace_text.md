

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IBrace ](ibrace.md) > [IBrace - свойства ](ibrace_props.md) Text - Текст фигурной скобки | Scroll [ [ [ ](ibrace_x1.md "К следующему разделу")](ibrace_props.md "На уровень выше")](ibrace_style.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibrace.md)

Тип данных: указатель на интерфейс текста [IText](itext.md)

Синтаксис Automation:

| Text = iObject.Text | Получить свойство([* ](1.md)) |
| --- | --- |
| Text = iObject.GetText() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Text( &Text ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Текст можно использовать для поиска фигурной скобки в коллекции [IBraces](ibraces.md). Для поиска в функции [IDrawingObjects::Item](idrawingobjects_item.md) или [IBraces::Brace](ibraces_brace.md) нужно передать строковое значение текста.

Пример:

Brace = iBraces.Brace("Text");

где "Text" - текст на фигурной скобке;

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |