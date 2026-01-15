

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Параметры ](bb2370796.md) > [Интерфейс ICutViewParam ](icutviewparam.md) > [ICutViewParam - методы ](icutviewparam_methods.md) GetCutPlanePosition - Получить координаты точки, через которую пройдет секущая плоскость | Scroll [ [ [ ](icutviewparam_setcutparams.md "К следующему разделу")](icutviewparam_methods.md "На уровень выше")](icutviewparam_getcutparams.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icutviewparam.md)

Синтаксис Automation:

BOOL GetCutPlanePosition( long Index,

double * X,

double * Y )

Синтаксис COM:

HRESULT GetCutPlanePosition( long Index,

double * X,

double * Y,

BOOL * Result );

Входные параметры:

| Index | \- индекс разреза. |
| --- | --- |
  
Выходные параметры:

| X, Y | \- координаты точки, через которую пройдет секущая плоскость. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет получить координаты точки, через которую пройдет секущая плоскость.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |