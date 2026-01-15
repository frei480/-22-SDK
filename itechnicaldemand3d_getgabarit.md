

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Оформление ](bc2273863.md) > [Технические требования ](bc2278438.md) > [Интерфейс ITechnicalDemand3D ](itechnicaldemand3d.md) > [ITechnicalDemand3D - методы ](itechnicaldemand3d_methods.md) GetGabarit - Габарит | Scroll [ [ [ ](itechnicaldemand3d_iscreated.md "К следующему разделу")](itechnicaldemand3d_methods.md "На уровень выше")](itechnicaldemand3d_delete.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](itechnicaldemand3d.md)

Синтаксис Automation:

BOOL GetGabarit( long * Left, long * Top, long * Right, long * Bottom );

Синтаксис COM :

HRESULT GetGabarit( long * Left, long * Top, long * Right, long * Bottom, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Выходные параметры:

| Left, Top, Right, Bottom | \- габариты технических требований в экранных координатах. |
| --- | --- |
  
Версия Компас v21

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |