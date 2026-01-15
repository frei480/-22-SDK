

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IColouring ](icolouring.md) > [IColouring - методы ](icolouring_methods.md) AddGradation - Добавить переход цвета | Scroll [ [ [ ](icolouring_cleargradations.md "К следующему разделу")](icolouring_methods.md "На уровень выше")](icolouring_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icolouring.md)

Синтаксис Automation:

long AddGradation( long Position,

long Color,

long Transparency,

BOOL Interpolation );

Синтаксис COM:

HRESULT AddGradation( long Position,

long Color,

long Transparency,

BOOL Interpolation,

long * Result );

Входные параметры:

| Position | \- положение перехода относительно начальной точки заливки в процентах, |
| --- | --- |
| Color | \- цвет перехода, |
| Transparency | \- прозрачность перехода, |
| Interpolation | \- значений опции Интерполирование для перехода. |
  
Возвращаемое значение:

|  | \- индекс перехода. |
| --- | --- |
  
Примечание:

Метод позволяет установить параметры переход цвета.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |