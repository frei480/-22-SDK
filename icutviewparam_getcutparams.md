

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Параметры ](bb2370796.md) > [Интерфейс ICutViewParam ](icutviewparam.md) > [ICutViewParam - методы ](icutviewparam_methods.md) GetCutParams - Получить параметры разреза | Scroll [ [ [ ](icutviewparam_getcutplaneposition.md "К следующему разделу")](icutviewparam_methods.md "На уровень выше")](icutviewparam_deleteallcuts.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icutviewparam.md)

Синтаксис Automation:

LPDISPATCH SetCutParams( long Index,

BSTR * Name,

long * Number,

BOOL * ModelCut )

Синтаксис COM:

HRESULT SetCutParams( long Index,

BSTR * Name,

long * Number,

BOOL * ModelCut,

IDrawingObject ** Contour );

Входные параметры:

| Index | \- индекс разреза. |
| --- | --- |
  
Выходные параметры:

| Name | \- имя разреза, |
| --- | --- |
| Number | \- номер разреза, |
| ModelCut | \- признак разреза, TRUE - разрез, FALSE - сечение. |
  
Возвращаемое значение:

|  | \- Указатель на контур, ограничивающий разрез. |
| --- | --- |
  
Примечание:

Метод позволяет установить параметры разреза.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |