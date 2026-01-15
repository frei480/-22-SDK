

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [Положение объекта (Интерфейсы ksPlacement, IPlacement) ](ksplacement.md) > [IPlacement - методы ](ksplacement_methods.md) SetAxes - Установить оси X и Y | Scroll [ [ [ ](ksplacement_setaxis.md "К следующему разделу")](ksplacement_methods.md "На уровень выше")](ksplacement_rotate.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](placement_example1.md)

[Интерфейс...](ksplacement.md)

Синтаксис Automation:

VARIANT_BOOL SetAxes (double Xx,

double Xy,

double Xz,

double Yx,

double Yy,

double Yz );

Синтаксис COM:

BOOL SetAxes (double Xx,

double Xy,

double Xz,

double Yx,

double Yy,

double Yz)

Входные параметры:

| Xx, Xy, Xz | \- координаты точки на оси X, |
| --- | --- |
| Yx, Yy, Yz | \- координаты точки на оси Y. |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |