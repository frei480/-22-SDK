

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров формата и компоновки чертежа ](ce1717197.md) > [Оформление (Интерфейс ksSheetOptions) ](kssheetoptions.md) > [ksSheetOptions - свойства ](kssheetoptions_props.md) sheetType - Тип листа | Scroll [ [ [ ](kssheetoptions_shttype.md "К следующему разделу")](kssheetoptions_props.md "На уровень выше")](kssheetoptions_layoutname.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kssheetoptions.md)

Тип данных:BOOL.

Синтаксис Automation:

| sheetType = iSheetOptions.sheetType | Получить свойство ([* ](1.md)) |
| --- | --- |
| iSheetOptions.sheetType = sheetType | Установить свойство ([* ](1.md)) |
| sheetType = iSheetOptions.GetSheetType() | Получить свойство ([**](2.md)) |
| iSheetOptions.SetSheetType (sheetType) | Установить свойство ([**](2.md)) |
  
Значения свойства:

| TRUE | \- пользовательский формат, |
| --- | --- |
| FALSE | \- стандартный лист. |
  
Примечание:

Свойство необходимо учитывать при вызове метода [GetSheetParam](kssheetoptions_getsheetparam.md). Значение свойства должно соответствовать значению входного параметра type. Осталась для совместимости со старыми библиотеками.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |