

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument3D1 ](ikompasdocument3d1.md) > [IKompasDocument3D1 - методы ](ikompasdocument3d1_methods.md) SetHiddenObjects - Скрыть/показать объект или объекты | Scroll [ [ [ ](ba1952824.md "К следующему разделу")](ikompasdocument3d1_methods.md "На уровень выше")](ikompasdocument3d1_pickmodelobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument3d1.md)

Синтаксис Automation:

BOOL SetHiddenObjects( VARIANT Objects, BOOL Visible );

Синтаксис COM:

HRESULT SetHiddenObjects( VARIANT Objects, BOOL Visible, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Objects | \- объект (VT_DISPATCH) или список объектов VT_ARRAY | VT_DISPATCH, |
| --- | --- |
| Visible | \- TRUE - Отобразить объект, \- FALSE - Скрыть объект. |
  
Версия: Компас v20

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |