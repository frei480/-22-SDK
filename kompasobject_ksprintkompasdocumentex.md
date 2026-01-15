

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksPrintKompasDocumentEx - Печать КОМПАС-документа | Scroll [ [ [ ](kompasobject_ksprintpreviewwindow.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksprintkompasdocument.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksPrintKompasDocumentEx](ksprintkompasdocumentex.md).

Синтаксис Automation:

long ksPrintKompasDocument (BSTR fileName,

BSTR toFile,

double scale,

BOOL fKompasPrinter);

Входные параметры:

| fileName | \- полное имя файла печатаемого документа, |
| --- | --- |
| toFile | \- имя файла, в который требуется выводить документ (*.prn и т.д.), или NULL, если нужно вывести сразу на принтер, |
| scale | \- масштаб вывода, |
| fKompasPrint | \- TRUE используем принтер Компас, \- FALSE - умолчательный принтер Windows. |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Развитие метода [KompasObject::ksPrintKompasDocument](kompasobject_ksprintkompasdocument.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |