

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Таблица ](bb3106514.md) > [Интерфейс ICellFormat ](icellformat.md) > [ICellFormat - свойства ](icellformat_props.md) ReadOnly - Запретить изменение текста в ячейке | Scroll [ [ [ ](icellformat_rightedge.md "К следующему разделу")](icellformat_props.md "На уровень выше")](icellformat_oneline.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icellformat.md)

Тип данных: BOOL

Синтаксис Automation:

| ReadOnly = Object.ReadOnly | Получить свойство([* ](1.md)) |
| --- | --- |
| Object.ReadOnly = ReadOnly | Установить свойство ([* ](1.md)) |
| ReadOnly = Object.GetReadOnly( ) | Получить свойство ([**](2.md)) |
| Object.SetReadOnly( ReadOnly ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_ReadOnly( &ReadOnly ) | Получить свойство |
| --- | --- |
| Object.put_ReadOnly( ReadOnly ) | Установить свойство |
  
Примечание:

1\. Свойство позволяет устанавливать и получать признак запрета на изменение текста в ячейке.

2\. Для того, чтобы сузить текст в ячейке таблицы необходимо:

•снять признак запрета на редактирование ячейки и изменить текст,

•вызвать метод [IDrawingObject::Update,](idrawingobject_update.md)

•установить признак запрета на редактирование ячейки,

•вызвать метод [IDrawingObject::Update](idrawingobject_update.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |