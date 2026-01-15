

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров формата и компоновки чертежа ](ce1717197.md) > [Оформление (Интерфейс ksSheetOptions) ](kssheetoptions.md) > [ksSheetOptions - методы ](kssheetoptions_methods.md) GetSheetParam - Получить указатель на интерфейс параметров листа документа | Scroll [ [ [ ](kssheetoptions_init.md "К следующему разделу")](kssheetoptions_methods.md "На уровень выше")](kssheetoptions_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kssheetoptions.md)

Синтаксис Automation:

LPDISPATCH GetSheetParam (BOOL type);

Входной параметр:

| type | \- признак формата листа: FALSE - стандартный лист, TRUE - пользовательский формат. |
| --- | --- |
  
Возвращаемое значение:

|  | \- указатель на интерфейс параметров листа [ksStandartSheet](ksstandartsheet.md) или [ksSheetSize](kssheetsize.md). |
| --- | --- |
  
Примечание:

При вызове метода необходимо учитывать свойство [sheetType](kssheetoptions_sheettype.md). Его значение должно соответствовать значению входного параметра type. Осталась для совместимости со старыми библиотеками.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |