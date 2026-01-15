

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Запрос к сиcтеме (Интерфейсы ksRequestInfo3D, IRequestInfo) ](ksrequestinfo3d.md) > [Положение объекта (Интерфейсы ksPlacement, IPlacement) ](ksplacement.md) > [IPlacement - методы ](ksplacement_methods.md) GetOrigin - Получить координаты начала локальной системы координат | Scroll [ [ [ ](ksplacement_getvector.md "К следующему разделу")](ksplacement_methods.md "На уровень выше")](ksplacement_getmatrix.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksplacement.md)

Синтаксис Automation:

BOOL GetOrigin (double* x,

double* y,

double* z);

Синтаксис COM:

BOOL GetOrigin (double *x,

double *y,

double *z);

Выходные параметры:

| x, y, z | \- координаты начала локальной системы координат в глобальной системе координат. |
| --- | --- |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Примечание:

Направление осей локальной системы координат можно получить при помощи метода [GetAxis](ksplacement_getaxis.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |