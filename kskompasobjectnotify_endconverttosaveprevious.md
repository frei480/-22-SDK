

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksKompasObjectNotify/IKompasObjectNotify ](kskompasobjectnotify.md) > [ksKompasObjectNotify - события ](kskompasobjectnotify_events.md) EndConvertToSavePrevious - Завершение конвертации документа перед записью в предыдущую верcию | Scroll [ [ [ ](kskompasobjectnotify_isneedconverttosaveprevious.md "К следующему разделу")](kskompasobjectnotify_events.md "На уровень выше")](kskompasobjectnotify_changetheme.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kskompasobjectnotify.md)

Синтаксис Automation:

BOOL EndConvertToSavePrevious( LPDISPATCH pDoc, long docType, long saveVersion, LPDISPATCH saveToPreviusParam );

Синтаксис COM:

BOOL EndConvertToSavePrevious( long pDoc, long docType, long saveVersion, LPUNKNOWN saveToPreviusParam );

Возвращаемое значение:

|  | \- Не используется. |
| --- | --- |
  
Входные параметры

| pDoc | \- документ, |
| --- | --- |
| docType | \- тип документа, |
| saveVersion | \- версия сохранения документа из перечисления [ksSaveDocumentVersionEnum](kssavedocumentversionenum.md), |
| saveToPreviusParam | \- параметры конвертации при сохранении в предыдущую версию [ISaveToPreviusParam](isavetopreviusparam.md)\ksSaveToPreviusParam. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |