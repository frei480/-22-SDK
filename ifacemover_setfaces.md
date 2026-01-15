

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Операции, массивы, эскизы, точки ](bc2278808.md) > [Операции ](bc2279073.md) > [Интерфейс IFaceMover ](ifacemover.md) > [IFaceMover - методы ](ifacemover_methods.md) SetFaces - Установить массив граней в виде SAFEARRAY DISPATCH - VT_ARRAY | VT_DISPATCH | Scroll [ [ [ ](icoupling.md "К следующему разделу")](ifacemover_methods.md "На уровень выше")](ifacemover_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifacemover.md)

Синтаксис Automation:

BOOL SetFaces( VARIANT Faces, BOOL TangentFaces );

Синтаксис COM :

HRESULT SetFaces( VARIANT Faces, BOOL TangentFaces, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Входные параметры:

| Faces | \- список SafeArray граней, |
| --- | --- |
| TangentFaces | \- добавлять касательные грани. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |