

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров формата и компоновки чертежа ](ce1717197.md) > [Оформление (Интерфейс ksSheetPar) ](kssheetpar.md) > [ksSheetPar - методы ](kssheetpar_methods.md) GetSheetParam - Получить указатель на интерфейс параметров листа документа ksStandartSheet или ksSheetSize | Scroll [ [ [ ](kssheetpar_init.md "К следующему разделу")](kssheetpar_methods.md "На уровень выше")](kssheetpar_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kssheetpar.md)

Синтаксис Automation:

LPDISPATCH GetSheetParam();

Возвращаемое значение:

|  | \- указатель на интерфейс параметров листа документа [ksStandartSheet](ksstandartsheet.md) (для стандартного листа) или [ksSheetSize](kssheetsize.md) (для нестандартного листа). |
| --- | --- |
  
Примечание:

Тип возвращаемого интерфейса определяется значением параметра type из параметров документа [ksDocumentParam](ksdocumentparam.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |