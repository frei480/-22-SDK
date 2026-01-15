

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMarkNode ](imarknode.md) > [IMarkNode - свойства ](imarknode_props.md) Text - Текст | Scroll [ [ [ ](imarknode_methods.md "К следующему разделу")](imarknode_props.md "На уровень выше")](imarknode_reflength.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imarknode.md)

Тип данных: указатель на интерфейс [IText](itext.md)

Синтаксис Automation:

| Text = iObject.Text | Получить свойство([* ](1.md)) |
| --- | --- |
| Text = iObject.GetText() | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_Text(&Text) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для чтения.

2\. Текст можно использовать для поиска узла марки в коллекции [IMarkNodes](imarknodes.md).

3\. Для поиска в функцию [IMarkNodes::Item](imarknodes_item.md) нужно передать строковое значение текста.

Пример:

node = iMarkNodes.Item("A1");

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |