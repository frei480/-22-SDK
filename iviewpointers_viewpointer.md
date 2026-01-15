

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Обозначения ](bb3219840.md) > [Коллекции обозначений ](bb3219842.md) > [Интерфейс IViewPointers ](iviewpointers.md) > [IViewPointers - свойства ](iviewpointers_props.md) ViewPointer - Указатель на стрелку взгляда, заданную по индексу | Scroll [ [ [ ](iviewpointers_methods.md "К следующему разделу")](iviewpointers_props.md "На уровень выше")](iviewpointers_props.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iviewpointers.md)

Тип данных: указатель на интерфейс [IViewPointer](iviewpointer.md)

Синтаксис Automation:

| ViewPointer = iObject.ViewPointer( Index ); | Получить свойство([* ](1.md)) |
| --- | --- |
| ViewPointer = iObject.GetViewPointer( Index ); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ViewPointer( Index, &ViewPointer ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | \- Индекс узла в коллекции. Поддерживаются следующие типы: \- VT_I4 - индекс объекта \- VT_BSTR - имя объекта. |
| --- | --- |
  
Примечание:

1\. В качестве индекса может использоваться индекс в коллекции, reference объекта и имя объекта.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |