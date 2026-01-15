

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс ksObject2DNotifyResultIObject2DNotifyResult ](ksobject2dnotifyresult.md) > [ksObject2DNotifyResult - методы ](ksobject2dnotifyresult_methods.md) IsRedoMode - Признак работы команды Redo | Scroll [ [ [ ](ksobject2dnotifyresult_isundomode.md "К следующему разделу")](ksobject2dnotifyresult_methods.md "На уровень выше")](ksobject2dnotifyresult_iscopy.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksobject2dnotifyresult.md)

Синтаксис Automation:

BOOL IsRedoMode();

Синтаксис COM:

BOOL IsRedoMode();

Возвращаемое значение:

| TRUE | \- если работает команда Redo. |
| --- | --- |
  
Примечание:

Свойство требуется проверять в событиях, если необходимо отличать событие, полученное от визуальной работы пользователя, от действий, вызванных командой Повторить (т.е. вернуть отмененное действие).

См. также: [ksObject2DNotifyResult::IsUndoMode](ksobject2dnotifyresult_isundomode.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |