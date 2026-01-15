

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Обозначения и размеры ](obozn_razm.md) > [Размеры ](bb2356896.md) > [Интерфейс IRadialDimension ](iradialdimension.md) > [IRadialDimension - методы ](iradialdimension_methods.md) GetBranchParam - Получить параметры ответвления для объекта | Scroll [ [ [ ](iradialdimension_setbranchparam.md "К следующему разделу")](iradialdimension_methods.md "На уровень выше")](iradialdimension_deletebranch.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iradialdimension.md)

Синтаксис Automation:

BOOL GetBranchParam( long Index,

double * Xc,

double * Yc,

double * Angle1,

double * Angle2,

BOOL * Direction );

Синтаксис COM:

HRESULT GetBranchParam( long Index,

double * Xc,

double * Yc,

double * Angle1,

double * Angle2,

BOOL * Direction,

BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

Index - номер ответвления.

Выходные параметры:

| Xc,Yc | \- координаты центра дуги, |
| --- | --- |
| Angle1 | \- 1-й угол дуги, |
| Angle2 | \- 2-й угол дуги, |
| Direction | \- направление дуги. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |