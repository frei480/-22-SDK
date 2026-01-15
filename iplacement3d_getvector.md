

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [Вспомогательные объекты ](bc1712124.md) > [Интерфейс IPlacement3D ](iplacement3d.md) > [IPlacement3D - методы ](iplacement3d_methods.md) GetVector - Получить вектор для указанной оси | Scroll [ [ [ ](iplacement3d_getpoint3d.md "К следующему разделу")](iplacement3d_methods.md "На уровень выше")](iplacement3d_getorigin.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iplacement3d.md)

Синтаксис Automation:

BOOL GetVector( ksObj3dTypeEnum Axis, double * X, double * Y, double * Z );

Синтаксис COM:

HRESULT GetVector( ksObj3dTypeEnum Axis, double * X, double * Y, double * Z, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае удачного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры

| Axis | \- ось. |
| --- | --- |
  
Выходные параметры

| X | \- координата точки по X, |
| --- | --- |
| Y | \- координата точки по Y, |
| Z | \- координата точки по Z. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |