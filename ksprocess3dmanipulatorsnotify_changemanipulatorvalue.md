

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс IProcess3DManipulatorsNotify\ksProcess3DManipulatorsNotify ](ksprocess3dmanipulatorsnotify.md) > [ksProcess3DManipulatorsNotify - методы ](ksprocess3dmanipulatorsnotify_methods.md) ChangeManipulatorValue - Завершение редактирования значения в редакторе манипулятора | Scroll [ [ [ ](ksplmobjectnotify.md "К следующему разделу")](ksprocess3dmanipulatorsnotify_methods.md "На уровень выше")](ksprocess3dmanipulatorsnotify_destroymanipulatoredit.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksprocess3dmanipulatorsnotify.md)

Синтаксис Automation:

BOOL ChangeManipulatorValue (long ManipulatorId, ksManipulatorPrimitiveEnum PrimitiveType, double newValue );

Синтаксис COM:

BOOL ChangeManipulatorValue (long ManipulatorId, ksManipulatorPrimitiveEnum PrimitiveType, double newValue );

Возвращаемое значение:

| TRUE | \- если библиотека обработала событие, |
| --- | --- |
| FALSE | \- библиотека не обработала событие, требуется использовать встроенную обработку событий манипулятора. |
  
Входные параметры:

| ManipulatorId | \- идентификатор манипулятора, |
| --- | --- |
| PrimitiveType | \- примитив манипулятора из перечисления [ksManipulatorPrimitiveEnum](ksmanipulatorprimitiveenum.md), |
| newValue | \- новое значение. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |