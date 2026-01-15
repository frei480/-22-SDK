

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IColouring ](icolouring.md) > [IColouring - методы ](icolouring_methods.md) GetGradations - Получить параметры переходов цвета | Scroll [ [ [ ](icolouring_setgradation.md "К следующему разделу")](icolouring_methods.md "На уровень выше")](icolouring_getgradation.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icolouring.md)

Синтаксис Automation:

BOOL GetGradations( VARIANT * Positions,

VARIANT * Colors,

VARIANT * Transparences,

VARIANT * Interpolations );

Синтаксис COM:

HRESULT GetGradations( VARIANT * Positions,

VARIANT * Colors,

VARIANT * Transparences,

VARIANT * Interpolations,

BOOL * Result );

Выходные параметры:

| Positions | \- массив SAFEARRAY | VT_I4 положений переходов относительно начальной точки заливки в процентах, |
| --- | --- |
| Colors | \- массив SAFEARRAY | VT_I4 цветов переходов, |
| Transparences | \- массив SAFEARRAY | VT_I4 прозрачностей переходов, |
| Interpolations | \- массив SAFEARRAY | VT_BOOL значений опции Интерполирование для переходов. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получить параметры переходов цветов.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |