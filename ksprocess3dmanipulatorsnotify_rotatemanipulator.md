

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


| [API интерфейсов. Версия 7](applicate.md) > [Интерфейсы событий ](sobutiy.md) > [Интерфейс IProcess3DManipulatorsNotify\ksProcess3DManipulatorsNotify ](ksprocess3dmanipulatorsnotify.md) > [ksProcess3DManipulatorsNotify - методы ](ksprocess3dmanipulatorsnotify_methods.md) RotateManipulator - Вращение манипулятора относительно оси на угол | Scroll [ [ [ ](ksprocess3dmanipulatorsnotify_movemanipulator.md "К следующему разделу")](ksprocess3dmanipulatorsnotify_methods.md "На уровень выше")](ksprocess3dmanipulatorsnotify_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksprocess3dmanipulatorsnotify.md)

Синтаксис Automation :

BOOL RotateManipulator( long ManipulatorId, double X0, double Y0, double Z0, double AxisZX, double AxisZXY, double AxisZZ, double Angle, BOOL FromEdit );

Синтаксис COM:

HRESULT RotateManipulator( long ManipulatorId, double X0, double Y0, double Z0, double AxisZX, double AxisZXY, double AxisZZ, double Angle, BOOL FromEdit, BOOL * Result );

Возвращаемое значение:

| TRUE | \- если библиотека обработала событие, |
| --- | --- |
| FALSE | \- библиотека не обработала событие, требуется использовать встроенную обработку событий манипулятора (при этом положение фантома процесса не изменится). |
  
Входные параметры:

| ManipulatorId | \- идентификатор манипулятора, |
| --- | --- |
| X0 | \- первая координата точки, |
| Y0 | \- вторая координата точки, |
| Z0 | \- третья координата точки, |
| AxisZX | \- ось X, |
| AxisZXY | \- ось Y, |
| AxisZZ | \- ось Z, |
| Angle | \- угол поворота. |
| FromEdit | \- признак поворота с помощью редактора. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |