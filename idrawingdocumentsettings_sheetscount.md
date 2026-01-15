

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа с настройками ](adjstment.md) > [Интерфейс IDrawingDocumentSettings ](idrawingdocumentsettings.md) > [IDrawingDocumentSettings - свойства ](idrawingdocumentsettings_props.md) SheetsCount - Количество листов | Scroll [ [ [ ](idrawingdocumentsettings_sheetfirstnumber.md "К следующему разделу")](idrawingdocumentsettings_props.md "На уровень выше")](idrawingdocumentsettings_sheetautonumber.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](idrawingdocumentsettings.md)

Тип данных: long

Тип данных: BOOL

Синтаксис Automation:

| SheetsCount = Object.SheetsCount | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.SheetsCount = SheetsCount | Установить свойство ([* ](1.md)) |
| SheetsCount = Object.GetSheetsCount() | Получить свойство ([**](2.md)) |
| Object.SetSheetsCount( SheetsCount ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_SheetsCount( &SheetsCount ) | Получить свойство, |
| --- | --- |
| Object.put_SheetsCount( SheetsCount ) | Установить свойство. |
  
Примечание:

Свойство, позволяющее задать произвольное число, которое будет занесено в графу Количество листов основной надписи каждого листа текущего документа.

Таким образом можно сформировать документ, являющийся частью другого документа.

Свойство используется если отключена автоматическая нумерация листов ([IDrawingDocumentSettings::SheetAutoCount](idrawingdocumentsettings_sheetautocount.md)).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |