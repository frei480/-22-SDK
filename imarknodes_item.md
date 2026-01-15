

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения для строительства ](bb2362006.md) > [Интерфейс IMarkNodes ](imarknodes.md) > [IMarkNodes - свойства ](imarknodes_props.md) Item - Узел, заданный по индексу или тексту марки | Scroll [ [ [ ](imarknodes_methods.md "К следующему разделу")](imarknodes_props.md "На уровень выше")](imarknodes_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imarknodes.md)

Тип данных: указатель на интерфейс узла [IMarkNode](imarknode.md)

Синтаксис Automation:

| Item = iObject.Item(Index) | Получить свойство([* ](1.md)) |
| --- | --- |
| Item = iObject.GetItem(Index) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Item = iObject->get_Item(Index) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index (Variant) | \- Индекс узла в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс узла, \- VT_BSTR - имя узла. |
| --- | --- |
  
Описание:

Индекс равный 0 позволяет получить указатель на узел, являющийся маркой оси.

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