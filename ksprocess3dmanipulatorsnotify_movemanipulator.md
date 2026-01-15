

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс IProcess3DManipulatorsNotify\ksProcess3DManipulatorsNotify ](ksprocess3dmanipulatorsnotify.md) > [ksProcess3DManipulatorsNotify - методы ](ksprocess3dmanipulatorsnotify_methods.md) MoveManipulator - Перемещение манипулятора | Scroll [ [ [ ](ksprocess3dmanipulatorsnotify_clickmanipulatorprimitive.md "К следующему разделу")](ksprocess3dmanipulatorsnotify_methods.md "На уровень выше")](ksprocess3dmanipulatorsnotify_rotatemanipulator.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksprocess3dmanipulatorsnotify.md)

Синтаксис Automation:

BOOL MoveManipulator( long ManipulatorId, double VX, double VY, double VZ, double Delta, BOOL FromEdit );

Синтаксис COM:

HRESULT MoveManipulator( long ManipulatorId, double VX, double VY, double VZ, double Delta, BOOL FromEdit, BOOL * Result );

Возвращаемое значение:

| TRUE | \- если библиотека обработала событие, |
| --- | --- |
| FALSE | \- библиотека не обработала событие, требуется использовать встроенную обработку событий манипулятора (при этом положение фантома процесса не изменится). |
  
Входные параметры:

| ManipulatorId | \- идентификатор манипулятора, |
| --- | --- |
| VX | \- первая компонента вектора движения, |
| VY | \- вторая компонента вектора движения, |
| VZ | \- третья компонента вектора движения, |
| Delta | \- значение сдвига по вектору движения, |
| FromEdit | \- признак поворота с помощью редактора. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |