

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вспомогательные объекты, 3D-кривые и элементы тела ](bc1711351.md) > [3D-кривые и элементы тела ](bc2014000.md) > [Интерфейс IModelObjects ](imodelobjects.md) > [IModelObjects - свойства ](imodelobjects_props.md) > [Интерфейс IArc3D ](iarc3d.md) > [IArc3D - методы ](iarc3d_methods.md) SetPoint - Установить координаты точки дуги 3D | Scroll [ [ [ ](iaxis3d.md "К следующему разделу")](iarc3d_methods.md "На уровень выше")](iarc3d_getpoint.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iarc3d.md)

Синтаксис Automation:

BOOL SetPoint( ksArc3DParameterEnum Index, double X, double Y, double Z );

Синтаксис COM:

HRESULT SetPoint( ksArc3DParameterEnum Index, double X, double Y, double Z, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры

| Index | \- индекс вершины из перечисления [ksArc3DParameterEnum](ksarc3dparameterenum.md), |
| --- | --- |
| X, Y, Z | \- координаты точки. |
  
Метод позволяет также задавать углы и радиус, которые будут построены путем проецирования точки на дугу.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |