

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IBraces ](ibraces.md) > [IBraces - свойства ](ibraces_props.md) Brace - Фигурная скобка, заданная по индексу, ссылке или имени и номеру | Scroll [ [ [ ](ibraces_methods.md "К следующему разделу")](ibraces_props.md "На уровень выше")](ibraces_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ibraces.md)

Тип данных: указатель на интерфейс фигурной скобки [IBrace](ibrace.md)

Синтаксис Automation:

| Brace = iObject.Brace( index ) | Получить свойство([* ](1.md)) |
| --- | --- |
| Brace = iObject.GetBrace( index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Brace( index, &Brace ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (Variant) | Индекс. |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. В качестве индекса могут использоваться следующие типы:

•индекс объекта в коллекции,

•ссылка на объект (reference),

•строковое значение текста [IBrace::Text](ibrace_text.md).

Пример:

Brace = iBraces.Brace("Text");

где "Brace" - текст на фигурной скобке.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |