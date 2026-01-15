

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IRaster ](iraster.md) > [IRaster - методы ](iraster_methods.md) GetPlacement - Получить местоположение растрового объекта | Scroll [ [ [ ](iraster_setplacement.md "К следующему разделу")](iraster_methods.md "На уровень выше")](iraster_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iraster.md)

Синтаксис Automation:

BOOL GetPlacement( double * X,

double * Y,

double * Angle,

BOOL * MirrorSymmetry );

Синтаксис COM:

HRESULT GetPlacement( double * X,

double * Y,

double * Angle,

BOOL * MirrorSymmetry,

BOOL * Result );

Входные параметры:

| X, Y | \- координаты точки привязки, |
| --- | --- |
| Angle | \- угол поворота объекта, |
| MirrorSymmetry | \- признак зеркальной симметрии объекта. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

1\. Метод позволяет получить точку привязки и угол поворота растрового объекта.

2\. После применения к растровому объекту операции Симметрия его признак зеркальной симметрии автоматически инвертируется.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |